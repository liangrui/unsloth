# Unsloth Studio 后端 — 训练引擎

## 目录

1. [训练后端架构](#1-训练后端架构)
2. [训练器封装](#2-训练器封装)
3. [训练工作进程](#3-训练工作进程)
4. [训练恢复](#4-训练恢复)
5. [训练配置体系](#5-训练配置体系)
6. [数据集工具](#6-数据集工具)
7. [模型工具](#7-模型工具)

---

## 1. 训练后端架构

### 1.1 整体设计

训练后端采用**子进程编排**模式，每个训练任务运行在独立的子进程中（通过 `mp.get_context("spawn")` 创建），彻底解决了 transformers 版本切换导致的模块状态污染问题。主进程仅负责子进程生命周期管理和事件转发，不导入任何重量级 ML 模块。

```mermaid
graph TB
    subgraph "主进程 (FastAPI)"
        A[routes/training.py] --> B[TrainingBackend]
        B --> C["_pump_thread<br/>(事件泵线程)"]
        B --> D["_event_queue<br/>(mp.Queue)"]
        B --> E["_stop_queue<br/>(mp.Queue)"]
        C --> F[状态更新 & DB持久化]
        C --> G[Loss曲线绘制]
    end

    subgraph "子进程 (spawn)"
        D <--> H[run_training_process]
        E <--> H
        H --> I[UnslothTrainer]
        I --> J[FastLanguageModel / FastVisionModel]
        I --> K[SFTTrainer]
    end

    B -->|"spawn"| H
    H -->|"event_queue.put()"| D
    C -->|"event_queue.get()"| D
    B -->|"stop_queue.put()"| E
```

### 1.2 TrainingBackend 类

**文件**: `studio/backend/core/training/training.py`

`TrainingBackend` 是训练后端的核心编排类，管理子进程的完整生命周期：

```python
# training.py:118-162
class TrainingBackend:
    FLUSH_THRESHOLD: int = 10  # DB指标缓冲区刷新阈值

    def __init__(self):
        self._proc: Optional[mp.Process] = None       # 子进程句柄
        self._event_queue: Any = None                   # 子进程→主进程事件队列
        self._stop_queue: Any = None                    # 主进程→子进程停止信号
        self._pump_thread: Optional[threading.Thread] = None  # 事件泵线程
        self._lock = threading.Lock()                   # 状态访问锁
        self._progress = TrainingProgress()             # 训练进度
        self._should_stop = False                       # 停止标志
        self._cancel_requested = False                  # 取消标志（不保存）
        # 训练指标历史
        self.loss_history, self.lr_history, self.step_history = [], [], []
        self.grad_norm_history, self.eval_loss_history = [], []
        # DB持久化状态
        self._metric_buffer: list[dict] = []
        self._run_finalized: bool = False
```

#### 关键方法

**`start_training(job_id, **kwargs)`** (第168-335行)：启动训练子进程的完整流程：

1. **前置检查**：确认无正在运行的子进程，等待旧泵线程退出
2. **构建配置字典**：将所有 kwargs 序列化为 config dict，包含模型名、训练类型、数据集、LoRA参数等50+字段
3. **GPU选择**：调用 `prepare_gpu_selection()` 解析 GPU ID，MLX 设备跳过
4. **子进程创建**：使用 `spawn` 上下文创建进程，传入 `event_queue`、`stop_queue` 和 `config`
5. **状态重置**：清空历史指标、重置进度、创建 DB 运行记录
6. **启动事件泵线程**：后台线程持续消费子进程事件

```python
# training.py:277-293 — 子进程创建核心逻辑
with native_path_secret_removed_for_child_start():
    event_queue = _CTX.Queue()
    stop_queue = _CTX.Queue()
    proc = _CTX.Process(
        target = run_without_native_path_secret,
        args = (run_training_process,),
        kwargs = {"event_queue": event_queue, "stop_queue": stop_queue, "config": config},
        daemon = True,
    )
    proc.start()
```

**`stop_training(save=True)`** (第337-352行)：向子进程发送停止信号。`save=True` 保存检查点后停止，`save=False` 直接取消。

**`force_terminate()`** (第354-382行)：强制终止子进程，等待泵线程完成 DB 最终化，清理取消运行的临时检查点。

### 1.3 TrainingProgress 数据类

主进程和子进程各自维护一份 `TrainingProgress`，结构完全相同：

```python
# training.py:97-116
@dataclass
class TrainingProgress:
    epoch: float = 0
    step: int = 0
    total_steps: int = 0
    loss: Optional[float] = None
    learning_rate: Optional[float] = None
    is_training: bool = False
    is_completed: bool = False
    error: Optional[str] = None
    status_message: str = "Ready to train"
    elapsed_seconds: Optional[float] = None
    eta_seconds: Optional[float] = None
    grad_norm: Optional[float] = None
    num_tokens: Optional[int] = None
    eval_loss: Optional[float] = None
    peak_memory_gb: Optional[float] = None
```

### 1.4 事件泵机制

`_pump_loop()` (第489-528行) 是后台线程的核心循环，持续从 `event_queue` 读取事件并更新主进程状态：

```mermaid
flowchart TD
    A[读取 event_queue] --> B{有事件?}
    B -->|是| C[_handle_event 处理事件]
    C --> A
    B -->|否| D{子进程存活?}
    D -->|是| A
    D -->|否| E[排空剩余事件]
    E --> F[标记训练结束]
    F --> G[DB最终化]
```

事件类型及处理逻辑（`_handle_event`, 第530-727行）：

| 事件类型 | 处理逻辑 |
|---------|---------|
| `progress` | 更新 step/loss/lr/grad_norm/eval_loss，缓冲指标到 DB |
| `status` | 更新 status_message |
| `eval_configured` | 标记 eval 已启用 |
| `complete` | 标记训练完成，触发 DB 最终化 |
| `error` | 记录错误信息，触发 DB 最终化 |

**TrainingBackend 与 worker 子进程交互时序：**

```mermaid
sequenceDiagram
    participant 主进程 as TrainingBackend (主进程)
    participant EQ as event_queue
    participant SQ as stop_queue
    participant 子进程 as worker (子进程)

    主进程->>主进程: start_training() 构建 config
    主进程->>EQ: 创建 event_queue
    主进程->>SQ: 创建 stop_queue
    主进程->>子进程: spawn 子进程
    主进程->>主进程: 启动 _pump_thread

    子进程->>子进程: 环境准备 & 模型加载
    子进程->>EQ: put({type: "status", ...})
    主进程->>EQ: get() → 更新状态消息

    子进程->>子进程: 开始训练
    loop 事件泵循环
        子进程->>EQ: put({type: "progress", step/loss/lr})
        主进程->>EQ: get() → 更新进度 & 缓冲DB写入
    end

    主进程->>SQ: put(save=True) 请求停止
    子进程->>SQ: get() → 保存检查点
    子进程->>EQ: put({type: "complete", output_dir})
    主进程->>EQ: get() → _finalize_run_in_db()
    主进程->>主进程: 标记训练完成
```

### 1.5 DB 持久化

训练指标通过缓冲机制批量写入 SQLite 数据库：

- `_flush_metrics_to_db()` (第783-811行)：当缓冲区达到 `FLUSH_THRESHOLD`(10) 时批量插入
- `_finalize_run_in_db()` (第751-781行)：训练结束时刷新剩余指标，写入 sparkline 和最终状态
- `_ensure_db_run_created()` (第729-749行)：确保 DB 运行记录已创建（用于提前展示训练历史）

### 1.6 兼容性垫片

`_TrainerShim` (第456-483行) 提供对旧版 `backend.trainer.*` 访问模式的兼容，将属性访问代理到 `TrainingBackend._progress`。

### 1.7 全局实例

```python
# training.py:970-978
_training_backend = None

def get_training_backend() -> TrainingBackend:
    global _training_backend
    if _training_backend is None:
        _training_backend = TrainingBackend()
    return _training_backend
```

---

## 2. 训练器封装

### 2.1 UnslothTrainer 类

**文件**: `studio/backend/core/training/trainer.py`

`UnslothTrainer` 是运行在子进程内的训练器封装，集成了 Unsloth 的 `FastLanguageModel`、`FastVisionModel` 和 HuggingFace 的 `SFTTrainer`。

```python
# trainer.py:116-158
class UnslothTrainer:
    def __init__(self):
        self.model = None
        self.tokenizer = None
        self.trainer = None          # SFTTrainer 实例
        self.training_progress = TrainingProgress()
        self.progress_callbacks = []
        self.should_stop = False
        self.save_on_stop = True
        self.is_cpt = False          # Continued Pretraining
        self.is_vlm = False          # Vision Language Model
        self.is_audio = False        # Audio model
        self.is_audio_vlm = False    # 多模态模型+音频数据
        self._audio_type = None      # 'csm', 'whisper', 'snac', 'bicodec', 'dac'
```

### 2.2 核心方法

#### `pre_detect_and_load_tokenizer()` (第159-229行)

轻量级检测和 tokenizer 加载，不占用 VRAM：

1. 检测音频类型（`detect_audio_type`，仅读取 config.json）
2. 检测 VLM 类型（`is_vision_model`）
3. 加载轻量 tokenizer（Whisper 使用 `AutoProcessor`，其他使用 `AutoTokenizer`）

```python
# trainer.py:186-201 — 音频/VLM检测逻辑
self._audio_type = detect_audio_type(model_name, hf_token)
if self._audio_type == "audio_vlm":
    self.is_audio = False
    self.is_audio_vlm = is_dataset_audio
    self._audio_type = None
else:
    self.is_audio = self._audio_type is not None
    self.is_audio_vlm = False

vision = is_vision_model(model_name, hf_token=hf_token) if not self.is_audio else False
self.is_vlm = not self.is_audio_vlm and vision and is_dataset_image
```

#### `load_model()` (第507行起)

加载完整模型权重，根据模型类型选择不同的加载器：

- **文本模型**：`FastLanguageModel.from_pretrained()`
- **VLM 模型**：`FastVisionModel.from_pretrained()`
- **音频模型**：各音频类型有独立的加载分支

#### `prepare_model_for_training()` (第2534行起)

根据训练类型准备模型：

- **LoRA/QLoRA**：配置 LoRA 适配器（rank、alpha、dropout、目标模块等）
- **Full Finetuning**：直接准备全量微调
- **CPT**：配置 LoRA + `embed_tokens` 为 `modules_to_save` + `lm_head` 作为 LoRA 目标

#### `_train_worker()` (第2657行起)

实际训练执行入口，构建 `SFTConfig` 并调用 `SFTTrainer.train()`。关键配置项包括：

```python
# trainer.py 中 _train_worker 的核心参数
trainer._train_worker(
    dataset,
    output_dir = output_dir,
    num_epochs = config.get("num_epochs", 3),
    learning_rate = lr_value,
    embedding_learning_rate = embedding_lr_value,  # CPT专用
    batch_size = config.get("batch_size", 2),
    gradient_accumulation_steps = config.get("gradient_accumulation_steps", 4),
    optim = config.get("optim", "adamw_8bit"),
    lr_scheduler_type = config.get("lr_scheduler_type", "linear"),
    resume_from_checkpoint = resume_from_checkpoint,
)
```

### 2.3 进度回调

`_create_progress_callback()` (第249-306行) 创建 `TrainerCallback` 子类，在 `on_log` 事件中计算 elapsed/eta 并调用 `_update_progress()`：

```python
# trainer.py:255-295 — 进度回调核心
class _ProgressCallback(TrainerCallback):
    def on_log(self, args, state, control, logs=None, **kwargs):
        loss_value = logs.get("loss", logs.get("train_loss", None))
        current_step = state.global_step
        # 计算 ETA
        if elapsed_seconds is not None and current_step > 0:
            steps_remaining = total_steps - current_step
            if steps_remaining > 0:
                eta_seconds = (elapsed_seconds / current_step) * steps_remaining
        trainer_ref._update_progress(step=current_step, loss=loss_value, ...)
```

### 2.4 训练完成处理

`_finalize_training()` (第379行起) 统一处理训练结束后的保存逻辑：

- `should_stop=True & save_on_stop=True`：保存检查点 + 模型 + tokenizer
- `should_stop=True & save_on_stop=False`：直接取消，不保存
- 正常完成：保存模型和 tokenizer，修补 adapter_config

---

## 3. 训练工作进程

### 3.1 run_training_process()

**文件**: `studio/backend/core/training/worker.py` (第1752行起)

这是子进程的入口函数，负责在干净的 Python 环境中执行完整的训练流程。

```mermaid
flowchart TD
    A[run_training_process] --> B[设置环境变量]
    B --> C{硬件类型?}
    C -->|MLX| D[_run_mlx_training]
    C -->|CUDA/ROCm| E[激活 transformers 版本]
    E --> F[安装快速路径内核]
    F --> G[设置 fork start method]
    G --> H[导入 UnslothTrainer]
    H --> I{嵌入模型?}
    I -->|是| J[_run_embedding_training]
    I -->|否| K[创建 UnslothTrainer]
    K --> L[pre_detect_and_load_tokenizer]
    L --> M[load_and_format_dataset]
    M --> N[load_model]
    N --> O[prepare_model_for_training]
    O --> P[_train_worker]
    P --> Q{结果?}
    Q -->|成功| R[发送 complete 事件]
    Q -->|OOM| S[发送 OOM 错误提示]
    Q -->|其他错误| T[发送 error 事件]
```

### 3.2 环境准备阶段

子进程启动后依次执行以下准备步骤：

1. **离线检测** (第1765-1791行)：DNS 探测 `huggingface.co`，不可达则设置 `HF_HUB_OFFLINE=1`
2. **transformers 版本激活** (第1848-1860行)：调用 `_activate_transformers_version()`，根据模型名选择正确的 transformers 版本（如 Gemma-4 需要 5.5.0）
3. **快速路径内核安装** (第1896-1923行)：
   - `causal-conv1d`：SSM 模型（NemotronH、Falcon-H1 等）必需
   - `flash-linear-attention` + `tilelang`：FLA 模型加速
   - `mamba-ssm`：Mamba SSM 模型必需
   - `flash-attn`：长上下文（≥32768）训练时安装
4. **fork start method** (第1932-1937行)：Linux 上强制使用 fork，使 `dataset.map()` 可以多进程
5. **Windows 特殊处理**：Triton 可用性检测、ROCm DLL 注册、`_grouped_mm` 内核修补

### 3.3 快速路径钩子机制

`_install_fast_path_hooks()` (第888-1008行) 是一个精巧的延迟安装机制：

```python
# worker.py:914-952 — 钩子包装器
def _make_wrapper(original, install_fn, gate_name, post_available_fn=None):
    state = {"installed": False}
    def wrapper() -> bool:
        if state["installed"]:
            return original()
        ok = original()
        if not ok:
            ok = bool(install_fn(event_queue))  # 首次调用时触发安装
        if ok and not ran_install and post_available_fn:
            post_available_fn(event_queue)       # 已安装但需修复
        state["installed"] = True
        return ok
    return wrapper
```

钩子挂载到 `transformers.utils.import_utils` 的 `is_flash_linear_attention_available` 和 `is_causal_conv1d_available` 函数上，使得模型首次查询可用性时自动触发安装，无需提前猜测模型需求。

**worker.py 完整生命周期：**

```mermaid
flowchart TD
    A["子进程启动<br/>run_training_process()"] --> B["环境准备阶段"]
    B --> B1["离线检测<br/>DNS 探测 huggingface.co"]
    B --> B2["版本激活<br/>_activate_transformers_version()"]
    B --> B3["内核安装<br/>causal-conv1d / flash-attn / mamba-ssm"]
    B --> B4["启动方式<br/>Linux: fork / Windows: 特殊处理"]

    B1 & B2 & B3 & B4 --> C["快速路径钩子<br/>_install_fast_path_hooks()"]
    C --> C1["挂载到 transformers.import_utils"]
    C1 --> C2["延迟安装: 首次查询时触发"]

    C2 --> D{"硬件平台?"}
    D -->|"Apple Silicon (MLX)"| E["MLX 训练路径<br/>_run_mlx_training()"]
    D -->|"CUDA / ROCm"| F{"模型类型?"}

    F -->|"嵌入模型"| G["嵌入训练路径<br/>_run_embedding_training()"]
    F -->|"语言/视觉模型"| H["主训练流程<br/>UnslothTrainer"]

    H --> H1["pre_detect_and_load_tokenizer()"]
    H1 --> H2["load_and_format_dataset()"]
    H2 --> H3["load_model()"]
    H3 --> H4["prepare_model_for_training()"]
    H4 --> H5["_train_worker()"]

    E & G & H5 --> I{"训练结果?"}
    I -->|"成功"| J["发送 complete 事件"]
    I -->|"OOM"| K["发送 OOM 错误提示"]
    I -->|"其他错误"| L["发送 error 事件"]
```

### 3.4 MLX 训练路径

`_run_mlx_training()` (第1218-1750行) 是 Apple Silicon 的独立训练路径，使用 `MLXTrainer` 替代 `SFTTrainer`：

1. 加载 `FastMLXModel`（MLX 格式模型）
2. 应用 LoRA 或全量微调
3. 加载和格式化数据集（复用 GPU 路径的格式化管道）
4. 构建 `MLXTrainingConfig` 和 `MLXTrainer`
5. 配置 `train_on_responses_only`（如需要）
6. 设置 wandb/TensorBoard
7. 注册步进回调，运行训练
8. 保存模型

### 3.5 嵌入模型训练路径

`_run_embedding_training()` (第2760-3185行) 使用完全不同的管道：

- `FastSentenceTransformer` 替代 `FastLanguageModel`
- `SentenceTransformerTrainer` 替代 `SFTTrainer`
- `MultipleNegativesRankingLoss` 作为损失函数
- `BatchSamplers.NO_DUPLICATES` 确保批次内无重复样本

---

## 4. 训练恢复

### 4.1 恢复机制

**文件**: `studio/backend/core/training/resume.py`

训练恢复模块提供断点续训的验证和路径解析功能：

```python
# resume.py:35-49 — 获取恢复检查点路径
def get_resume_checkpoint_path(path_value: str) -> Optional[str]:
    path = resolve_output_dir(path_value)
    if not _is_under_outputs(path) or not path.is_dir():
        return None
    # 直接检查 trainer_state.json
    if (path / "trainer_state.json").is_file():
        return str(path)
    # 查找最新的 checkpoint-N 子目录
    checkpoints = [
        child for child in path.glob("checkpoint-*")
        if child.is_dir() and (child / "trainer_state.json").is_file()
    ]
    if not checkpoints:
        return None
    return str(max(checkpoints, key=_checkpoint_step))
```

### 4.2 安全约束

- `_is_under_outputs()` (第12-19行)：验证路径在 `outputs_root()` 下，防止路径遍历攻击
- `normalize_resume_output_dir()` (第52-56行)：规范化路径并验证安全性
- `can_resume_run()` (第59-75行)：判断运行是否可恢复——状态为 `stopped`、有剩余步数、且存在恢复状态

### 4.3 恢复流程

```mermaid
sequenceDiagram
    participant UI as 前端
    participant Route as routes/training.py
    participant Resume as resume.py
    participant Worker as worker.py

    UI->>Route: 请求恢复训练
    Route->>Resume: get_resume_checkpoint_path(output_dir)
    Resume->>Resume: 查找 trainer_state.json
    Resume-->>Route: 返回检查点路径
    Route->>Worker: start_training(resume_from_checkpoint=path)
    Worker->>Worker: SFTTrainer.train(resume_from_checkpoint=path)
```

### 4.4 取消运行清理

`_cleanup_cancelled_checkpoints()` (training.py 第47-86行) 在训练被取消后清理 HF Trainer 产生的临时检查点目录（`tmp-checkpoint-N/`），但保留已完成的 `checkpoint-N/` 目录：

```python
# training.py:44
_HF_TMP_CHECKPOINT_RE = re.compile(r"^tmp-checkpoint-\d+$")
```

---

## 5. 训练配置体系

### 5.1 配置文件结构

训练配置采用 YAML 格式，按训练类型分为三套默认配置：

#### LoRA 文本训练 (`lora_text.yaml`)

```yaml
model: unsloth/Qwen2.5-0.5B
data:
  dataset: tatsu-lab/alpaca
  format_type: auto
training:
  training_type: lora
  max_seq_length: 2048
  load_in_4bit: true
  num_epochs: 1
  learning_rate: 0.0002      # 2e-4
  batch_size: 2
  gradient_accumulation_steps: 4
  warmup_steps: 5
  gradient_checkpointing: "unsloth"
lora:
  lora_r: 64
  lora_alpha: 16
  lora_dropout: 0.0
  target_modules: "q_proj,k_proj,v_proj,o_proj,gate_proj,up_proj,down_proj"
  use_rslora: false
  use_loftq: false
```

#### 全量微调 (`full_finetune.yaml`)

```yaml
training:
  training_type: full
  load_in_4bit: false         # 全量微调始终使用16位
  learning_rate: 2e-5         # 比LoRA低一个数量级
  batch_size: 1               # 更小的批次
lora:
  target_modules: ""          # 全量微调不需要LoRA目标模块
```

#### 视觉 LoRA (`vision_lora.yaml`)

```yaml
model: unsloth/Qwen2-VL-2B-Instruct-bnb-4bit
training:
  training_type: lora
  batch_size: 1               # VLM使用更小批次
lora:
  lora_r: 64
  vision_all_linear: true     # 视觉模型默认训练所有线性层
```

### 5.2 模型默认配置

**文件**: `studio/backend/assets/configs/model_defaults/default.yaml`

当模型没有专属配置时使用的兜底默认值：

```yaml
training:
  max_seq_length: 2048
  num_epochs: 0               # 0表示使用max_steps
  learning_rate: 2e-4
  batch_size: 2
  gradient_accumulation_steps: 4
  warmup_ratio: 0.1
  max_steps: 30
  save_steps: 30
  train_on_completions: true
  gradient_checkpointing: "unsloth"
  optim: "adamw_8bit"
  lr_scheduler_type: "linear"
lora:
  lora_r: 16
  lora_alpha: 16
  target_modules: [q_proj, k_proj, v_proj, o_proj, gate_proj, up_proj, down_proj]
```

### 5.3 模型专属配置映射

`model_config.py` 中的 `MODEL_NAME_MAPPING` (第87-458行) 将模型名映射到专属 YAML 配置文件，例如：

- `unsloth/Meta-Llama-3.1-8B-Instruct-bnb-4bit` → `unsloth_Meta-Llama-3.1-8B-Instruct-bnb-4bit.yaml`
- `unsloth/Qwen2.5-7B-Instruct` → `unsloth_Qwen2.5-7B.yaml`

`load_model_defaults()` (第2067-2148行) 的查找顺序：
1. 通过 `_REVERSE_MODEL_MAPPING` 精确匹配
2. 本地路径的后1-2个组件匹配
3. 模型名直接转换（`/` → `_`）匹配
4. 兜底使用 `default.yaml`

**配置优先级链（高优先级 → 低优先级）：**

```mermaid
graph LR
    E["用户显式参数<br/>最高优先级"] --> D["最终训练配置"]
    A["模型专属 YAML<br/>unsloth_Qwen2.5-7B.yaml"] -->|"1. 精确匹配"| D
    B["家族默认配置<br/>MODEL_NAME_MAPPING"] -->|"2. 本地路径/名称匹配"| D
    C["兜底默认配置<br/>default.yaml"] -->|"3. 兜底填充"| D
```

### 5.4 推理默认配置

**文件**: `studio/backend/assets/configs/inference_defaults.json`

按模型家族定义推理参数默认值，采用最长匹配优先策略：

```json
{
  "families": {
    "qwen3.5": {"temperature": 0.7, "top_p": 0.8, "top_k": 20, "presence_penalty": 1.5},
    "gemma-4": {"temperature": 1.0, "top_p": 0.95, "top_k": 64},
    "llama-3.3": {"temperature": 1.5, "top_p": 0.95, "min_p": 0.1},
    "deepseek-ocr": {"temperature": 0.0, "top_p": 0.95},
    "gpt-oss": {"temperature": 1.0, "top_p": 1.0, "top_k": 0}
  },
  "patterns": ["qwen3.6", "qwen3.5", "qwen3-coder", ...]
}
```

---

## 6. 数据集工具

### 6.1 格式检测 (`format_detection.py`)

`detect_dataset_format()` (第19-100行) 通过检查列名和消息结构自动识别数据集格式：

```mermaid
flowchart TD
    A[检查列名] --> B{有 instruction+output?}
    B -->|是| C[格式: alpaca]
    B -->|否| D{有 messages/conversations/texts?}
    D -->|否| E[格式: unknown]
    D -->|是| F{消息键包含 from/value?}
    F -->|是| G[格式: sharegpt]
    F -->|否| H{消息键包含 role+content?}
    H -->|是| I[格式: chatml]
    H -->|否| E
```

`detect_multimodal_dataset()` 检测多模态数据集，识别图像列和音频列。`detect_vlm_dataset_structure()` 专门分析 VLM 数据集结构。`detect_custom_format_heuristic()` 使用启发式规则推断列映射。

### 6.2 格式转换 (`format_conversion.py`)

`standardize_chat_format()` (第19行起) 将非标准格式统一为 ChatML（role/content）：

- 将 `from`/`value` 键转换为 `role`/`content`
- 角色别名映射：`human`→`user`、`gpt`→`assistant` 等
- 自动判断哪个键是角色（唯一值较少的那个）

其他转换函数：
- `convert_chatml_to_alpaca()`：ChatML → Alpaca 格式
- `convert_alpaca_to_chatml()`：Alpaca → ChatML 格式
- `convert_to_vlm_format()`：转换为 VLM 多模态格式
- `convert_llava_to_vlm_format()`：LLaVA 格式转换
- `convert_sharegpt_with_images_to_vlm_format()`：带图像的 ShareGPT 转换

### 6.3 数据整理器 (`data_collators.py`)

#### DataCollatorSpeechSeq2SeqWithPadding (第19-43行)

Whisper 语音识别专用整理器：
- 分别填充音频特征和文本标签
- 用 -100 掩码标签中的填充位
- 去除开头的 BOS token

#### DeepSeekOCRDataCollator (第47行起)

DeepSeek OCR VLM 训练专用整理器：
- 从消息内容中提取 PIL 图像
- 使用 VL processor 的 `apply_chat_template` 处理文本
- 生成 `input_ids`、`attention_mask`、`labels`、`pixel_values`

### 6.4 聊天模板 (`chat_templates.py`)

`get_tokenizer_chat_template()` (第48行起) 为 tokenizer 应用正确的聊天模板：

1. 在 `MODEL_TO_TEMPLATE_MAPPER` 中查找模型对应的模板名
2. 调用 `unsloth.chat_templates.get_chat_template()` 应用模板
3. 无匹配时使用 tokenizer 自有模板或默认 ChatML

`apply_chat_template_to_dataset()` 将模板应用到整个数据集，生成 `text` 列供 SFTTrainer 使用。

### 6.5 VLM 处理 (`vlm_processing.py`)

`generate_smart_vlm_instruction()` (第15-230行) 使用5级策略为 VLM 数据集生成智能指令：

```mermaid
flowchart TD
    A[Level 1: 显式指令列] -->|有 question/query/prompt 列| B[使用列内容]
    A -->|无| C[Level 2: 列名+内容推断]
    C -->|OCR/LaTeX/Caption等| D[使用推断指令]
    C -->|无匹配| E[Level 3: 数据集名分析]
    E -->|VQA/COCO| F[使用数据集类型指令]
    E -->|无匹配| G[Level 4: LLM辅助生成]
    G -->|成功| H[使用LLM生成指令]
    G -->|失败| I[Level 5: 通用兜底<br/>'Describe this image in detail.']
```

支持的推断任务类型：OCR、LaTeX、Caption、Medical、Code、Chart、Document。

### 6.6 原始文本处理 (`raw_text.py`)

`prepare_raw_text_dataset()` (第68行起) 为持续预训练（CPT）准备原始文本数据集：

- 自动选择字符串列作为 `text` 列
- 过滤无效行（null 或非字符串）
- 可选追加 EOS token

### 6.7 LLM 辅助 (`llm_assist.py`)

使用临时 GGUF 模型（默认 `unsloth/Qwen3.5-4B-MTP-GGUF`）辅助数据集分析：

- `precache_helper_gguf()` (第59行起)：预下载辅助模型到 HF 缓存
- `_run_with_helper()`：加载模型、运行推理、释放 VRAM
- `llm_generate_vlm_instruction()`：为 VLM 数据集生成指令
- `llm_detect_dataset_format()`：自动检测数据集格式

### 6.8 模型映射 (`model_mappings.py`)

`TEMPLATE_TO_MODEL_MAPPER` (第11-431行) 维护模板名到模型名列表的映射，涵盖 30+ 模型家族：

| 模板名 | 代表模型 |
|-------|---------|
| `llama-3.1` | Meta-Llama-3.1-8B/70B/405B |
| `qwen2.5` | Qwen2.5-0.5B~72B 全系列 |
| `gemma-3` | Gemma-3-1b~27b |
| `phi-4` | phi-4, phi-4-reasoning |
| `mistral` | Mistral-7B, Nemo, Small, Large |
| `gpt-oss` | gpt-oss-20b, gpt-oss-120b |

`TEMPLATE_TO_RESPONSES_MAPPER` (第465-590行) 定义每种模板的指令/响应标记，用于 `train_on_completions` 功能：

```python
"llama-3.1": {
    "instruction": "<|start_header_id|>user<|end_header_id|>\n\n",
    "response": "<|start_header_id|>assistant<|end_header_id|>\n\n",
},
"qwen2.5": {
    "instruction": "<|im_start|>user\n",
    "response": "<|im_start|>assistant\n",
},
```

### 6.9 None 检测 (`dataset_none_detect.py`)

扫描数据集中的空值/None 内容，支持4种格式：

| 格式 | 检测函数 | 关键特征 |
|------|---------|---------|
| alpaca | `find_none_alpaca()` | 检查 instruction/output 字段 |
| gptoss | `find_none_gptoss()` | role/content + developer 角色 |
| sharegpt | `find_none_sharegpt()` | from/value 键 |
| chatml | `find_none_chatml()` | role/content 键 |

`is_none_or_empty()` (第141-175行) 的判断逻辑覆盖多种空值类型：
- `None`、空字符串、纯空白字符串
- 含不可见字符（BOM、零宽字符）的字符串
- VLM 内容块列表：空列表、无文本块的列表

`scan_dataset()` (第500-580行) 是一站式入口，自动检测格式并扫描：

```python
stats = scan_dataset(dataset, fmt="auto")  # 自动检测+扫描
```

---

## 7. 模型工具

### 7.1 检查点管理 (`checkpoints.py`)

**文件**: `studio/backend/utils/models/checkpoints.py`

`scan_checkpoints()` (第38-142行) 扫描输出目录，发现训练运行及其检查点：

```python
# 返回结构: [(model_name, [(display_name, checkpoint_path, loss), ...], metadata), ...]
# metadata 包含: base_model, peft_type, lora_rank, is_quantized
```

关键逻辑：
- 读取 `adapter_config.json` 和 `config.json` 提取元数据
- 从 `trainer_state.json` 读取最后一步的 loss
- 扫描 `checkpoint-N` 子目录作为中间检查点
- 主适配器的 loss 继承最后一个检查点的 loss
- 按修改时间降序排列

### 7.2 GGUF 元数据 (`gguf_metadata.py`)

**文件**: `studio/backend/utils/models/gguf_metadata.py`

直接解析 GGUF 二进制文件头，提取 `general.*` 元数据字段，无需加载整个模型。

#### `read_gguf_general_metadata()` (第67-86行)

读取 GGUF 文件头中的 `general.*` 字符串字段，带缓存（按 path+mtime+size 键控）：

```python
_WANTED_GENERAL_KEYS = frozenset({
    "general.architecture",
    "general.type",
    "general.name",
    "general.base_model.0.repo_url",
    "general.base_model.0.organization",
    ...
})
```

#### `_parse_gguf_header()` (第89-139行)

底层 GGUF 解析器：
1. 读取 24 字节头部：magic(4B) + version(4B) + tensor_count(8B) + kv_count(8B)
2. 遍历 KV 对：读取 key → 读取 value type → 根据 type 跳过或提取值
3. 仅提取 `_WANTED_GENERAL_KEYS` 中的字符串值（vtype=8）

#### `pairing_score()` (第284-311行)

为权重文件和 mmproj 文件计算配对置信度：

| 分数 | 含义 |
|------|------|
| 100 | `base_model.0.repo_url` 完全匹配 |
| 80 | basename + organization 匹配 |
| 60 | 仅 basename 匹配 |
| -1 | 明确不匹配 |
| 0 | 无法判断（回退到文件名） |

#### `detect_mmproj_file()` (model_config.py 第1055-1168行)

查找与模型配对的 mmproj（视觉投影）GGUF 文件：

1. 从模型文件所在目录开始，逐级向上扫描
2. 通过 `general.type=='mmproj'` 或文件名含 `mmproj` 识别候选
3. 使用 `pairing_score()` 排除不匹配的候选
4. 按分数、共享前缀长度、文件名长度排序选最优

### 7.3 模型配置 (`model_config.py`)

**文件**: `studio/backend/utils/models/model_config.py`

#### 模型大小提取

`extract_model_size_b()` (第65-81行) 从模型标识符提取参数规模：

```python
# 优先匹配 MoE 活跃参数标记
_ACTIVE_SIZE_RE = re.compile(r"(?:^|[-_/])a(\d+\.?\d*)\s*([bm])", re.IGNORECASE)
# 例: "Qwen3.5-35B-A3B" → 3.0 (B)
```

#### 视觉模型检测

`is_vision_model()` (第719-771行) 多层检测机制：

1. **缓存检查**：按 `(model_name, token_fingerprint)` 缓存结果
2. **transformers 5.x 子进程检测**：需要 5.x 的模型在子进程中检测
3. **主进程检测**：检查 `architectures`、`vision_config`、`model_type` 等属性

```python
_VLM_ARCH_SUFFIXES = ("ForConditionalGeneration", "ForVisionText2Text")
_VLM_MODEL_TYPES = {"phi3_v", "llava", "llava_next", "llava_onevision",
                     "internvl_chat", "cogvlm2", "minicpmv", "gemma4"}
_AUDIO_ONLY_MODEL_TYPES = {"csm", "whisper"}  # 排除音频模型
```

#### 音频模型检测

`detect_audio_type()` (第864-947行) 通过 tokenizer 特殊 token 动态检测6种音频类型：

| 音频类型 | 检测特征 |
|---------|---------|
| `snac` | `<custom_token_*>` 超过 10000 个 |
| `csm` | `<\|AUDIO\|>` + `<\|audio_eos\|>` |
| `whisper` | `<\|startoftranscript\|>` |
| `audio_vlm` | `<audio_soft_token>` 或 `<\|audio\|>` |
| `bicodec` | `<\|bicodec_*` 前缀 |
| `dac` | `<\|audio_start\|>` + `<\|audio_end\|>` + `<\|text_start\|>` + `<\|text_end\|>` |

#### GGUF 量化偏好

`_GGUF_QUANT_PREFERENCE` (第1220-1259行) 定义了量化级别优先级：

```python
_GGUF_QUANT_PREFERENCE = [
    # UD (Unsloth Dynamic) 变体优先
    "UD-Q4_K_XL", "UD-Q4_K_L", "UD-Q5_K_XL", "UD-Q3_K_XL", ...
    # 标准量化回退
    "Q4_K_M", "Q4_K_S", "Q5_K_M", "Q5_K_S", "Q6_K", "Q8_0", ...
]
```

#### ModelConfig 数据类

`ModelConfig` (第2152-2168行) 统一描述模型配置：

```python
@dataclass
class ModelConfig:
    identifier: str          # 模型标识符
    display_name: str        # UI显示名
    path: str                # 文件系统路径
    is_local: bool           # 本地 vs HF
    is_cached: bool          # 是否已缓存
    is_vision: bool          # VLM模型
    is_lora: bool            # LoRA适配器
    is_gguf: bool            # GGUF模型
    is_audio: bool           # 音频模型
    audio_type: Optional[str] # 音频编解码类型
    gguf_file: Optional[str]  # GGUF文件路径
    gguf_mmproj_file: Optional[str]  # mmproj文件路径
    gguf_variant: Optional[str]      # 量化变体
    base_model: Optional[str]        # 基础模型（LoRA用）
```

三种创建方式：
- `from_lora_path()`：从本地 LoRA 适配器路径创建
- `from_identifier()`：从模型标识符创建（FastAPI 路由使用）
- `from_ui_selection()`：从 UI 下拉选择创建（兼容旧接口）

#### 嵌入模型检测

`is_embedding_model()` (第1667-1724行) 三重信号检测：

1. HuggingFace 标签含 `sentence-transformers`
2. 标签含 `feature-extraction`
3. `pipeline_tag` 为 `sentence-similarity` 或 `feature-extraction`

本地路径则检查 `modules.json` 文件是否存在。

---

## 附录：训练流程总览

```mermaid
sequenceDiagram
    participant UI as 前端
    participant Route as routes/training.py
    participant Backend as TrainingBackend
    participant Worker as worker.py (子进程)
    participant Trainer as UnslothTrainer

    UI->>Route: POST /training/start
    Route->>Backend: start_training(job_id, **kwargs)
    Backend->>Backend: 构建 config dict
    Backend->>Backend: prepare_gpu_selection()
    Backend->>Worker: spawn 子进程
    Backend->>Backend: 启动 _pump_thread

    Worker->>Worker: 离线检测
    Worker->>Worker: 激活 transformers 版本
    Worker->>Worker: 安装快速路径内核
    Worker->>Trainer: pre_detect_and_load_tokenizer()
    Trainer-->>Backend: [status] "Detecting model type..."

    Worker->>Trainer: load_and_format_dataset()
    Trainer->>Trainer: detect_dataset_format()
    Trainer->>Trainer: standardize_chat_format()
    Trainer->>Trainer: apply_chat_template()
    Trainer-->>Backend: [status] "Loading and formatting dataset..."

    Worker->>Trainer: load_model()
    Trainer-->>Backend: [status] "Loading model..."

    Worker->>Trainer: prepare_model_for_training()
    Trainer-->>Backend: [status] "Configuring LoRA adapters..."

    Worker->>Trainer: _train_worker()
    loop 每个训练步
        Trainer-->>Backend: [progress] step/loss/lr/grad_norm
        Backend->>Backend: 更新状态 + DB写入
    end

    Trainer-->>Backend: [complete] output_dir
    Backend->>Backend: _finalize_run_in_db()
    Backend-->>UI: 训练完成
```
