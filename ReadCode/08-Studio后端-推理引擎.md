# Unsloth Studio 后端 — 推理引擎架构与实现

## 1. 推理引擎整体架构

Unsloth Studio 的推理引擎采用**子进程隔离 + 多后端**的架构设计，核心由 `InferenceOrchestrator`（编排器）和 `InferenceBackend`（实际推理后端）两层组成。编排器运行在主进程中，通过 `multiprocessing.Queue` 与推理子进程通信；子进程内部根据硬件平台选择不同的推理后端（GPU/MLX），实现模型加载与文本/音频生成的全部 ML 操作。

### 1.1 架构总览

```mermaid
graph TB
    subgraph 主进程
        Route[路由层 routes/inference.py]
        Orch[InferenceOrchestrator<br/>orchestrator.py]
        Llama[LlamaCppBackend<br/>llama_cpp.py]
        ExtProv[ExternalProvider<br/>external_provider.py]
        Tools[工具执行 tools.py]
        MCP[MCP客户端 mcp_client.py]
    end

    subgraph 推理子进程
        Worker[run_inference_process<br/>worker.py]
        subgraph GPU路径
            Backend[InferenceBackend<br/>inference.py]
            Unsloth[Unsloth FastLanguageModel]
        end
        subgraph MLX路径
            MLX[MLXInferenceBackend<br/>mlx_inference.py]
            MLXLib[mlx-lm / mlx-vlm]
        end
    end

    subgraph 外部服务
        LlamaServer[llama-server子进程]
        OpenAI[OpenAI API]
        Anthropic[Anthropic API]
        Gemini[Google Gemini API]
    end

    Route --> Orch
    Route --> Llama
    Route --> ExtProv
    Orch -->|cmd_queue/resp_queue| Worker
    Worker -->|硬件检测| Backend
    Worker -->|MLX设备| MLX
    Llama --> LlamaServer
    ExtProv --> OpenAI
    ExtProv --> Anthropic
    ExtProv --> Gemini
    Tools --> MCP
```

### 1.2 InferenceBackend — 进程内推理后端

**文件**: `core/inference/inference.py`

`InferenceBackend` 是在推理子进程内部运行的统一推理后端，支持文本、视觉、LoRA适配器和音频模型。它是一个单例类（模块级全局实例 `inference_backend`），在子进程启动时创建。

**核心属性**（第220-238行）：

```python
class InferenceBackend:
    def __init__(self):
        self.models = {}                    # 已加载模型注册表
        self.active_model_name = None       # 当前活跃模型
        self.loading_models = set()         # 正在加载的模型集合
        self.loaded_local_models = []       # 本地已加载模型列表
        self.default_models = get_default_models()
        self.device = get_device().value    # 运行设备 (cuda/cpu)
        self._audio_codec_manager = AudioCodecManager()
        self._generation_lock = threading.Lock()      # 生成操作串行化锁
        self._model_state_lock = threading.Lock()     # 模型状态保护锁
```

**关键设计决策**：

1. **`_generation_lock` 使用普通 Lock 而非 RLock**（第232-238行注释）：在 FastAPI 的异步事件循环中，多个请求共享同一线程，RLock 的可重入性会导致 compare-mode 的并发请求在 GPU 上竞争。Lock 由后台生成线程获取，而非事件循环线程。

2. **HarmonyTextStreamer**（第38-215行）：为 gpt-oss 模型实现了专用的流式解码器，解析多通道 harmony 协议（`<|channel|>analysis<|message|>...`），将 analysis 通道映射为 `thinking` 标签，final 通道映射为正常输出。采用**有状态增量解析**，避免 delta-on-transformed 缺陷。

**模型加载流程** `load_model()`（第248-552行）：

```mermaid
flowchart TD
    A[load_model 调用] --> B{模型已加载?}
    B -->|是| C[设为活跃,返回True]
    B -->|否| D{正在加载?}
    D -->|是| E[返回False]
    D -->|否| F[加入loading_models]
    F --> G{是否音频模型?}
    G -->|是| H[音频模型加载路径]
    G -->|否| I{是否视觉模型?}
    I -->|是| J[FastVisionModel.from_pretrained]
    I -->|否| K[FastLanguageModel.from_pretrained]
    H --> L[加载对应音频编解码器]
    J --> M[FastVisionModel.for_inference]
    K --> N[FastLanguageModel.for_inference]
    M --> O[加载聊天模板信息]
    N --> O
    O --> P[设为活跃模型]
```

音频模型支持四种编解码器类型（第298-453行）：
- **CSM** (Sesame)：使用 `FastModel` + `CsmForConditionalGeneration`
- **BiCodec** (Spark-TTS)：使用 `FastModel`，支持 LoRA 适配器
- **DAC** (OuteTTS)：使用 `FastModel`
- **Whisper**：使用 `FastModel` + `WhisperForConditionalGeneration`，构建 ASR pipeline
- **SNAC** (Orpheus)：使用 `FastLanguageModel`

**生成流程** `generate_chat_response()` → `_generate_chat_response_inner()`（第882-1063行）：

1. 检查活跃模型，判断是否为视觉模型
2. 视觉模型 + 图片输入 → `_generate_vision_response()`
3. 文本模型 → 应用 `get_chat_template` → `tokenizer.apply_chat_template()` → `generate_stream()`
4. 流式生成使用 `TextIteratorStreamer` + 后台线程，通过 `_generation_lock` 串行化

**LoRA适配器管理**（第692-791行）：
- `load_adapter()`：仅当适配器未加载时才从磁盘加载
- `set_active_adapter()`：切换当前活跃适配器
- `_apply_adapter_state()`：通过 PEFT 的 `disable_adapter_layers()` / `enable_adapter_layers()` 切换，无需卸载/重载模型

### 1.3 InferenceOrchestrator — 子进程编排器

**文件**: `core/inference/orchestrator.py`

`InferenceOrchestrator` 是推理引擎的入口，暴露与 `InferenceBackend` 相同的 API 接口，但将所有 ML 工作委托给持久化子进程。这种设计解决了 **transformers 版本切换**问题（如 GLM-4.7-Flash 需要 5.x，Qwen 需要 4.57.x）——切换模型时直接杀死旧子进程并启动新子进程。

**子进程生命周期**（第160-247行）：

```python
def _spawn_subprocess(self, config: dict) -> None:
    self._cmd_queue = _CTX.Queue()       # 命令队列
    self._resp_queue = _CTX.Queue()      # 响应队列
    self._cancel_event = _CTX.Event()    # 取消事件
    self._proc = _CTX.Process(
        target=run_without_native_path_secret,
        args=(run_inference_process,),
        kwargs={...},
        daemon=True,
    )
```

使用 `mp.get_context("spawn")` 创建子进程，确保干净的 Python 解释器状态。

**调度器（Dispatcher）机制**（第367-603行）：

为支持 compare-mode（适配器对比模式），编排器实现了**每请求邮箱路由**机制：

```mermaid
sequenceDiagram
    participant R1 as 请求1(compare-mode)
    participant R2 as 请求2(compare-mode)
    participant Disp as Dispatcher线程
    participant Sub as 推理子进程

    R1->>Disp: 注册mailbox[request_id_1]
    R2->>Disp: 注册mailbox[request_id_2]
    R1->>Sub: 发送generate命令(request_id_1)
    R2->>Sub: 发送generate命令(request_id_2)
    Sub->>Disp: token事件(request_id_1)
    Disp->>R1: 路由到mailbox_1
    Sub->>Disp: token事件(request_id_2)
    Disp->>R2: 路由到mailbox_2
```

关键设计：
- `_generate_dispatched()`（第435-553行）：不持有 `_gen_lock`，通过每请求邮箱接收 token，允许多个 compare-mode 请求同时排队
- `_generate_inner()`（第928-987行）：持有 `_gen_lock`，串行化生成操作，适用于普通请求
- `_wait_dispatcher_idle()`（第574-603行）：从 dispatched 路径切换到 locked 路径前，等待所有邮箱清空

**模型加载策略**（第609-732行）：

每次 `load_model()` 都**杀死旧子进程并启动新子进程**，而非复用。原因：unsloth 在加载模型时会修补 torch 内部结构，导致后续模型的 `inspect.getsource()` 失败。还实现了 Xet 传输协议的自动降级：首次下载失败后禁用 Xet 重试。

**心跳与下载停滞检测**：子进程中的 `_start_heartbeat()`（worker.py 第159-241行）每30秒发送状态心跳，监控 HF Hub 缓存目录的 `*.incomplete` 文件。当下载活跃但缓存大小180秒无变化时报告停滞。

### 1.4 Worker — 推理子进程入口

**文件**: `core/inference/worker.py`

`run_inference_process()` 是子进程的入口函数，实现了一个命令循环：

```mermaid
flowchart TD
    A[run_inference_process 启动] --> B[设置环境变量]
    B --> C{设备类型?}
    C -->|MLX| D[MLXInferenceBackend]
    C -->|GPU/CPU| E[激活transformers版本]
    E --> F[导入ML库]
    F --> G[InferenceBackend]
    D --> H[加载初始模型]
    G --> H
    H --> I[命令循环]
    I --> J{命令类型?}
    J -->|generate| K[_handle_generate]
    J -->|load| L[_handle_load]
    J -->|unload| M[_handle_unload]
    J -->|generate_audio| N[_handle_generate_audio]
    J -->|generate_audio_input| O[_handle_generate_audio_input]
    J -->|cancel| P[cancel_event.set]
    J -->|shutdown| Q[退出]
    K --> I
    L --> I
    M --> I
    N --> I
    O --> I
```

**命令处理** `_handle_generate()`（第397-492行）：
1. 解码 base64 图片（如有）
2. 构建生成参数
3. 根据是否有 `use_adapter` 选择生成路径
4. 逐 token 发送 `{"type": "token", "text": ...}` 响应
5. 完成后发送 `{"type": "gen_done", "stats": ...}`

**自动量化检测**（第253-281行）：读取 `adapter_config.json` 中的 `unsloth_training_method`，自动设置 `load_in_4bit`：
- `lora` → `load_in_4bit=False`
- `qlora` → `load_in_4bit=True`

---

## 2. llama.cpp 集成

### 2.1 LlamaCppBackend 架构

**文件**: `core/inference/llama_cpp.py`

`LlamaCppBackend` 管理 llama-server 子进程，通过其 OpenAI 兼容的 `/v1/chat/completions` 端点代理聊天补全请求。这是 GGUF 模型的推理路径，运行在**主进程**中（而非推理子进程）。

**类结构**（第600-698行）：

```python
class LlamaCppBackend:
    def __init__(self):
        self._process: Optional[subprocess.Popen] = None  # llama-server进程
        self._port: Optional[int] = None                   # 服务端口
        self._model_identifier: Optional[str] = None
        self._gguf_path: Optional[str] = None
        self._hf_repo: Optional[str] = None
        self._is_vision: bool = False
        self._healthy = False
        self._context_length: Optional[int] = None
        self._chat_template: Optional[str] = None
        self._supports_reasoning: bool = False
        self._supports_tools: bool = False
        self._cache_type_kv: Optional[str] = None
        # KV-cache估算字段
        self._n_layers: Optional[int] = None
        self._n_kv_heads: Optional[int] = None
        # ... 更多架构感知字段
```

**生命周期**：
1. `load_model()` — 启动 llama-server，加载 GGUF 文件
2. `generate_chat_completion()` — 代理到 `/v1/chat/completions`，流式返回
3. `unload_model()` — 终止 llama-server 子进程

### 2.2 GGUF 模型加载

GGUF 模型加载流程包括：
- 从 HuggingFace 下载 GGUF 分片文件
- 读取 GGUF 元数据获取模型架构参数
- 根据 VRAM 大小自动适配上下文长度（`_fit_context_to_vram`）
- 启动 llama-server 子进程，配置 GPU offload 层数
- 等待健康检查通过

### 2.3 服务器参数配置

**文件**: `core/inference/llama_server_args.py`

该模块实现了 llama-server 透传参数的边界验证，拒绝 Studio 管理的标志（模型身份、认证、网络），允许其他标志（采样参数、`-c`、`-ngl`、`--flash-attn` 等）通过。

**拒绝列表分组**（第21-68行）：

| 分组 | 标志 | 拒绝原因 |
|------|------|----------|
| 并行槽 | `-np`, `--parallel` | 与 typer `--parallel` 冲突 |
| 模型身份 | `-m`, `--model`, `-hf`, `--hf-repo` | Studio 解析模型 |
| 网络 | `--host`, `--port`, `--path` | Studio 绑定+代理 |
| 认证 | `--api-key`, `--ssl-*` | Studio 终止认证 |
| Web UI | `--webui`, `--ui` | Studio 有自己的 UI |

**关键函数**：
- `validate_extra_args()`（第97-115行）：验证用户提供的参数，拒绝管理标志
- `parse_ctx_override()`（第165-201行）：解析 `-c` / `--ctx-size` 覆盖值
- `parse_cache_override()`（第216-251行）：解析 `-ctk` / `-ctv` 缓存类型覆盖
- `strip_shadowing_flags()`（第266-310行）：剥离与 Studio 一级设置冲突的标志

---

## 3. MLX 推理后端

**文件**: `core/inference/mlx_inference.py`

`MLXInferenceBackend` 是 Apple Silicon 的推理后端，使用 `mlx-lm` / `mlx-vlm` 替代 torch/transformers。作为 `InferenceBackend` 的替代品运行在推理子进程中。

**核心特性**：

1. **Metal 内存管理** `_configure_memory_limits()`（第65-95行）：
   - 设置 `memory_limit` = 85% 推荐工作集大小
   - 设置 `wired_limit` = min(推荐, memory_limit)
   - 卸载时释放 `wired_limit` 回收固定内存

2. **GGUF 防护**（第113-132行）：MLX 后端不能加载 GGUF 模型（GGUF 由主进程的 llama-server 服务），如果误入则抛出明确错误。

3. **双路径生成**：
   - `_generate_text()`（第351-449行）：文本模型使用 `mlx_lm.stream_generate`，支持采样器和 logits 处理器
   - `_generate_vlm()`（第451-548行）：视觉模型使用 `mlx_vlm.stream_generate`

4. **生成统计** `_build_generation_stats()`（第15-41行）：将 MLX 的 `prompt_tps` / `generation_tps` 映射为与 llama-server 相同的 usage/timings 格式，确保前端渲染一致。

5. **聊天模板**：复用 `chat_template_helpers.apply_chat_template_for_generation()` 处理工具调用和推理控制参数。

---

## 4. 外部提供商系统

### 4.1 ExternalProvider

**文件**: `core/inference/external_provider.py`

`ExternalProvider` 实现了对外部 AI API 的调用，支持 OpenAI、Anthropic、Gemini 等多种提供商。核心功能包括：
- SSE 流式传输
- Anthropic Messages API 的兼容层转换
- Gemini 原生 API 的请求/响应翻译
- 工具调用的透传和执行

### 4.2 提供商注册表

**文件**: `core/inference/providers.py`

以下是提供商注册表的结构层次，展示从注册表到各提供商配置、模型列表和定价信息的完整关系：

```mermaid
graph TD
    PR[PROVIDER_REGISTRY<br/>静态注册表] --> OA[OpenAI 提供商]
    PR --> AN[Anthropic 提供商]
    PR --> GM[Gemini 提供商]
    PR --> DS[DeepSeek 提供商]
    PR --> ML[Mistral 提供商]
    PR --> KM[Kimi 提供商]
    PR --> QW[Qwen 提供商]
    PR --> HF[HuggingFace 提供商]
    PR --> VL[vLLM 提供商]
    PR --> OL[Ollama 提供商]
    PR --> OR[OpenRouter 提供商]

    OA --> OA_CFG[base_url / 流式 / 视觉 / 工具调用]
    OA_CFG --> OA_ML[model_id_allowlist<br/>model_id_denylist<br/>正则过滤模型列表]
    OA_ML --> OA_PRICE[定价信息<br/>GPT-5.5 / GPT-5.4 / GPT-5.4-mini]

    AN --> AN_CFG[base_url / 流式 / 视觉 / 无工具调用]
    AN_CFG --> AN_ML[原生 Messages API<br/>需 x-api-key]
    AN_ML --> AN_PRICE[定价信息<br/>Opus / Sonnet / Haiku<br/>缓存乘数 / Fast模式]

    GM --> GM_CFG[base_url / 流式 / 视觉 / 工具调用]
    GM_CFG --> GM_ML[原生 Gemini REST API]
    GM_ML --> GM_PRICE[按量计费]

    KM --> KM_CFG[body_omit: 剥离 temperature/top_p]
    OR --> OR_CFG[extra_headers: HTTP-Referer / X-Title<br/>curated 模型列表]
    HF --> HF_CFG[model_list_mode: remote<br/>跨提供商路由]
    VL --> VL_CFG[用户自定义 base_url<br/>hidden]
    OL --> OL_CFG[localhost:11434<br/>hidden]
```

`PROVIDER_REGISTRY` 是一个静态注册表，定义了所有支持的外部 LLM 提供商（第14-357行）：

| 提供商 | base_url | 流式 | 视觉 | 工具调用 | 备注 |
|--------|----------|------|------|----------|------|
| OpenAI | api.openai.com/v1 | ✓ | ✓ | ✓ | 含模型ID白名单/黑名单 |
| Anthropic | api.anthropic.com/v1 | ✓ | ✓ | ✗ | 原生 Messages API，需 x-api-key |
| Gemini | generativelanguage.googleapis.com/v1beta | ✓ | ✓ | ✓ | 原生 Gemini REST API |
| DeepSeek | api.deepseek.com/v1 | ✓ | ✗ | ✓ | OpenAI 兼容 |
| Mistral | api.mistral.ai/v1 | ✓ | ✓ | ✓ | OpenAI 兼容 |
| Kimi | api.moonshot.ai/v1 | ✓ | ✓ | ✓ | 推理类模型，禁止自定义采样 |
| Qwen | dashscope-intl.aliyuncs.com | ✓ | ✓ | ✓ | DashScope API |
| HuggingFace | router.huggingface.co/v1 | ✓ | ✓ | ✓ | 跨提供商路由 |
| vLLM | 用户自定义 | ✓ | ✓ | ✓ | 自托管，hidden |
| Ollama | localhost:11434/v1 | ✓ | ✓ | ✓ | 本地，hidden |
| OpenRouter | openrouter.ai/api/v1 | ✓ | ✓ | ✓ | 统一网关 300+ 模型 |

每个提供商条目包含：
- `model_id_allowlist` / `model_id_denylist`：正则表达式过滤模型列表
- `model_list_mode`：`"remote"`（HF）、`"curated"`（OpenRouter）或默认
- `body_omit`：Kimi 模型需要剥离 `temperature`/`top_p` 字段
- `extra_headers`：OpenRouter 需要 `HTTP-Referer` 和 `X-Title`

### 4.3 API 定价

**文件**: `core/inference/pricing.py`

实现了精确的 API 成本计算，支持 Anthropic 和 OpenAI 的完整定价模型。

**Anthropic 定价**（第17-33行）：
- Claude Opus 4.7/4.6：输入 $5/MTok，输出 $25/MTok
- Claude Sonnet 4.6/4.5：输入 $3/MTok，输出 $15/MTok
- Claude Haiku 4.5：输入 $1/MTok，输出 $5/MTok
- 缓存写入 5m：1.25x，1h：2.0x；缓存读取：0.1x
- Fast 模式：6x 乘数

**OpenAI 定价**（第35-63行）：
- GPT-5.5：输入 $5/MTok，输出 $30/MTok（长上下文 >272k：输入 $10，输出 $45）
- GPT-5.4：输入 $2.5/MTok，输出 $15/MTok
- GPT-5.4-mini：输入 $0.75/MTok，输出 $4.5/MTok

**`calculate_cost()` 函数**（第109-264行）：
- 支持原始 Anthropic/OpenAI 格式和 Studio 聊天格式的 usage 块
- 正确处理缓存桶：Anthropic 的 `input_tokens` 不含缓存，OpenAI 的含缓存读取
- 长上下文阶梯：整个轮次翻转（非逐 token 混合）
- 服务器工具附加费：网页搜索 $10/1K次，代码执行 $0.05/小时

### 4.4 Anthropic 兼容层

**文件**: `core/inference/anthropic_compat.py`

实现了 Anthropic Messages API ↔ OpenAI 格式的双向翻译：

1. **消息转换** `anthropic_messages_to_openai()`（第44-148行）：
   - 系统提示：Anthropic 独立 `system` 字段 → OpenAI `system` 角色
   - 图片块：Anthropic `image` 块 → OpenAI `image_url` 部分
   - 工具调用：Anthropic `tool_use` 块 → OpenAI `tool_calls` 数组
   - 工具结果：Anthropic `tool_result` 块 → OpenAI `tool` 角色消息

2. **工具转换** `anthropic_tools_to_openai()`（第151-170行）：Anthropic `input_schema` → OpenAI `parameters`

3. **流式发射器**：
   - `AnthropicStreamEmitter`（第211-418行）：将内部工具循环事件转为 Anthropic SSE
   - `AnthropicPassthroughEmitter`（第421-600行）：将 llama-server 的 OpenAI 格式 chunk 转为 Anthropic SSE

---

## 5. 工具调用系统

### 5.1 工具定义与执行

**文件**: `core/inference/tools.py`

支持四种内置工具和 MCP 外部工具：

| 工具 | 名称 | 功能 |
|------|------|------|
| 网页搜索 | `web_search` | DuckDuckGo 搜索 + URL 页面抓取 |
| Python执行 | `python` | 沙箱子进程执行 Python 代码 |
| 终端执行 | `terminal` | 沙盒子进程执行 bash/cmd 命令 |
| HTML渲染 | `render_html` | 渲染自包含 HTML/CSS/JS 产物 |

**沙箱安全机制**：

以下是沙箱安全检查的完整流程，展示从命令黑名单到最终执行/拒绝的层层防护：

```mermaid
flowchart TD
    A[接收执行请求] --> B[命令黑名单检查<br/>_find_blocked_commands]
    B --> C{发现禁止命令?}
    C -->|是| REJECT1[拒绝执行<br/>返回安全违规]
    C -->|否| D[AST 代码安全检查<br/>_check_signal_escape_patterns]
    D --> E{检测到危险模式?}
    E -->|是| REJECT2[拒绝执行<br/>返回安全违规]
    E -->|否| F[SSRF 防护检查<br/>_validate_and_resolve_host]
    F --> G{解析到私有/回环地址?}
    G -->|是| REJECT3[拒绝执行<br/>返回安全违规]
    G -->|否| H[资源限制设置<br/>_sandbox_preexec]
    H --> I[应用安全限制]
    I --> I1[NPROC: 进程数限制]
    I --> I2[FSIZE: 100MB 文件大小限制]
    I --> I3[AS: 8GB 地址空间限制]
    I --> I4[CPU: 600s 时间限制]
    I --> I5[NOFILE: 16384 文件描述符限制]
    I --> I6[PR_SET_NO_NEW_PRIVS: 禁止提权]
    I1 & I2 & I3 & I4 & I5 & I6 --> J[构建安全环境<br/>_build_safe_env]
    J --> J1[白名单环境变量]
    J --> J2[剥离 HF_TOKEN/WANDB/AWS/GH 凭证]
    J --> J3[HOME 指向沙箱工作目录]
    J1 & J2 & J3 --> K[允许执行]
```

1. **命令黑名单** `_find_blocked_commands()`（第152-279行）：
   - 使用 shlex 解析 + 正则匹配双重检测
   - 支持 shell 分隔符（`;`、`&&`、`||`、`|`）后的命令位置检测
   - 递归扫描嵌套 shell 调用（`bash -c 'sudo ...'`）
   - 检测 `find -exec` 中的命令

2. **代码安全检查** `_check_signal_escape_patterns()`（第982-1940行）：
   - AST 级别的信号处理器篡改检测（SIGALRM、setitimer、alarm）
   - 循环中的 `except TimeoutError` / `except BaseException` 检测
   - Shell 转义检测（`os.system`、`subprocess.Popen` 等）
   - 网络调用白名单：仅允许可信公共主机（Google、Wikipedia、GitHub 等）
   - 敏感文件读取检测（`/etc/passwd`、`/proc/self/environ`）
   - HF 上传策略：仅允许沙箱本地相对路径，禁止凭证传递

3. **沙箱子进程** `_sandbox_preexec()`（第331-393行）：
   - `os.setsid()` 创建新进程组
   - `os.umask(0o077)` 限制文件权限
   - `PR_SET_NO_NEW_PRIVS` 禁止提权
   - `PR_SET_PDEATHSIG = SIGKILL` 父进程死亡时自动终止
   - 资源限制：NPROC、FSIZE(100MB)、AS(8GB)、CPU(600s)、NOFILE(16384)

4. **安全环境** `_build_safe_env()`（第282-328行）：
   - 白名单构建，不继承父进程环境
   - 剥离 HF_TOKEN、WANDB_API_KEY、AWS_*、GH_TOKEN 等凭证
   - HOME 指向沙箱工作目录

5. **SSRF 防护** `_validate_and_resolve_host()`（第798-839行）：
   - DNS 解析后验证 IP 为公网地址
   - 拒绝私有/回环/链路本地/组播地址
   - IP 固定（DNS rebinding 防护）

6. **每会话工作目录** `_get_workdir()`（第439-471行）：
   - 每个 chat 线程独立的沙箱目录
   - 支持 project 前缀的工作空间映射

### 5.2 工具调用解析

**文件**: `core/inference/tool_call_parser.py`

后端无关的 XML 工具调用解析器，支持两种格式：

1. **JSON 标签格式**：` speciale{"name":"web_search","arguments":{"query":"..."}}`
2. **XML 函数块格式**：`<function=name><parameter=k>v</parameter></function>`

**关键函数**：
- `parse_tool_calls_from_text()`（第108-222行）：解析模型输出中的工具调用，返回 OpenAI 格式的 `tool_calls` 列表
- `strip_tool_markup()`（第95-105行）：从流式文本中剥离工具调用 XML
- `has_tool_signal()`（第225-226行）：检测文本是否包含工具调用信号

**解析策略**：
- 闭合标签（` speciale...`、`</function>`）均为可选
- JSON 格式使用平衡大括号扫描，跳过字符串内的大括号
- XML 格式支持单参数优化（直接取到 body 末尾，保留嵌入的 `</parameter>`）

### 5.3 SafeTensors 代理工具循环

**文件**: `core/inference/safetensors_agentic.py`

`run_safetensors_tool_loop()` 在原生 transformers 推理路径上实现代理工具循环，与 GGUF 路径保持相同的前端 SSE 事件协议。

**三状态流式状态机**（第184-186行）：

```python
_state_buffering = 0   # 缓冲：等待判断是否为工具调用
_state_streaming = 1   # 流式：正常文本输出
_state_draining = 2    # 排空：静默消耗工具调用内容
```

```mermaid
stateDiagram-v2
    [*] --> Buffering : 每轮开始
    Buffering --> Draining : 检测到工具信号
    Buffering --> Streaming : 确认非工具调用
    Streaming --> Draining : 流中发现工具信号
    Draining --> [*] : 流结束,解析工具调用
    Streaming --> [*] : 流结束,无工具调用
    Buffering --> [*] : 流结束,无工具信号
```

**工具调用执行流程**：
1. 检测到 ` speciale` 或 `<function=` 信号
2. 静默排空剩余 token
3. 解析完整内容中的工具调用
4. 执行每个工具（`execute_tool()`）
5. 将助手消息和工具结果追加到对话
6. 重新进入 `single_turn()` 进行下一轮
7. 达到 `max_tool_iterations` 后提示模型给出最终答案

**重复调用检测**（第399-424行）：通过 `tool_name + str(arguments)` 键跟踪历史，重复调用返回 `DUPLICATE_CALL_NUDGE`。

### 5.4 MCP 客户端

**文件**: `core/inference/mcp_client.py`

实现了 Model Context Protocol (MCP) 客户端，支持三种传输方式：

1. **SSE 传输**：`SSETransport`，用于 HTTP SSE 端点
2. **StreamableHTTP 传输**：`StreamableHttpTransport`，用于新式 HTTP 端点
3. **Stdio 传输**：`StdioTransport`，用于本地进程（如 `npx -y @modelcontextprotocol/server-filesystem`）

**安全控制**：
- `stdio_mcp_enabled()`（第41-48行）：stdio MCP 仅在桌面应用或显式启用时允许，Colab/网络部署默认禁用
- OAuth 令牌存储使用 `FileTreeStore` + `AlwaysHashStrategy`，防止 URL 作为文件路径
- `clear_oauth_tokens_async()`：服务器删除/URL变更时清除旧凭证

**工具调用** `call_tool_sync()`（第184-247行）：
- 使用 `asyncio.run()` 在同步上下文中运行异步调用
- 支持 `cancel_event` 取消：通过 `asyncio.wait` 竞争工具调用和取消监视
- 50ms 取消轮询间隔，保持响应性

---

## 6. 聊天模板与音频

### 6.1 聊天模板辅助

**文件**: `core/inference/chat_template_helpers.py`

`apply_chat_template_for_generation()` 是一个轻量级包装器，处理 `tokenizer.apply_chat_template()` 的 kwarg 兼容性问题：

**渐进式参数降级**（第32-39行）：

```python
attempts = [
    {"tools": tools, **reasoning_kwargs},  # 最丰富：工具+推理
    {"tools": tools},                       # 仅工具
    dict(reasoning_kwargs),                 # 仅推理
    {},                                     # 最简：无额外参数
]
```

每次尝试遇到 `TypeError`（模板不支持某些参数）时降级到下一级，直到成功。这确保了不同模型模板的兼容性：Qwen3 支持 `enable_thinking`，Llama 3.1+ 支持工具，而旧模板可能都不支持。

### 6.2 音频编解码

**文件**: `core/inference/audio_codecs.py`

`AudioCodecManager` 管理四种音频编解码器的加载和解码：

| 编解码器 | 模型 | 采样率 | 解码方式 |
|----------|------|--------|----------|
| SNAC | Orpheus | 24kHz | 7-per-frame → 3层 SNAC 解码 |
| CSM | Sesame | 24kHz | 模型直接输出波形 |
| BiCodec | Spark-TTS | 16kHz | semantic/global token → BiCodecTokenizer |
| DAC | OuteTTS | 24kHz | c1/c2 codec codes → DAC 解码 |

**SNAC 解码** `decode_snac()`（第180-229行）：
1. 查找 `START_OF_SPEECH` token (128257)
2. 裁剪到 7 的倍数
3. 重新分配为 3 层 SNAC 编码（1+2+4 per frame）
4. 使用 SNAC 模型解码为波形

**BiCodec 解码** `decode_bicodec()`（第239-279行）：
1. 正则提取 `<|bicodec_semantic_N|>` 和 `<|bicodec_global_N|>` token
2. Global token 固定填充/截断到 32 个
3. 使用 `BiCodecTokenizer.detokenize()` 解码

**通用 WAV 转换** `_numpy_to_wav_bytes()`（第28-43行）：float32 numpy 波形 → 16-bit PCM WAV 字节流，自动归一化峰值。

### 6.3 HTML 转 Markdown

**文件**: `core/inference/_html_to_md.py`

使用标准库 `html.parser.HTMLParser` 实现的最小化 HTML→Markdown 转换器，替代外部 `html2text`（GPL-3.0）依赖。支持标题、链接、粗体/斜体、列表、表格、引用块、代码块和实体解码。

用于 `web_search` 工具的 URL 页面抓取，将 HTML 内容转为 Markdown 供 LLM 消费。

---

## 7. 推理配置管理

**文件**: `utils/inference/inference_config.py`

推理配置采用三级优先链：

```mermaid
flowchart LR
    A[模型专属 YAML] -->|最高优先| B[推理参数]
    C[家族默认 inference_defaults.json] -->|次优先| B
    D[default.yaml] -->|兜底| B
```

**`load_inference_config()` 函数**（第123-195行）：

优先级逻辑：
1. 如果模型有专属 YAML 配置 → 模型 YAML > 家族默认 > default.yaml
2. 如果模型无专属 YAML → 家族默认 > default.yaml

**家族默认** `get_family_inference_params()`（第50-80行）：
- 从 `inference_defaults.json` 加载按模型家族的推荐参数
- 标准化模型 ID（小写、去除组织前缀）
- 按最长匹配优先匹配模式

**默认模型列表** `defaults.py`：
- `DEFAULT_MODELS_GGUF`：Chat-only 模式的 GGUF 模型列表
- `DEFAULT_MODELS_STANDARD`：标准模式的模型列表（含 GGUF + 非量化模型）
- `get_default_models()`：根据 `CHAT_ONLY` 标志返回对应列表
- `InferenceOrchestrator` 还会后台从 HuggingFace API 动态获取按下载量排序的热门模型

---

## 8. 密钥交换

**文件**: `core/inference/key_exchange.py`

实现了 RSA 密钥对用于 API 密钥的传输加密：

1. **`init_key_pair()`**（第35-64行）：服务启动时生成 RSA-2048 密钥对，仅存于内存
2. **`get_public_key_pem()`**（第72-76行）：前端通过 `GET /api/providers/public-key` 获取公钥
3. **`decrypt_api_key()`**（第79-126行）：使用 RSA-OAEP (SHA-256) 解密前端发送的加密 API 密钥

安全设计：
- 密钥对每次重启重新生成，旧密文自动失效
- 重复调用 `init_key_pair()` 会发出警告（使所有缓存旧公钥的前端失效）
- 解密失败日志包含密文长度和密钥指纹，便于区分密钥不匹配 vs 数据损坏

---

## 9. 包初始化与导出

**文件**: `core/inference/__init__.py`

```python
from .orchestrator import InferenceOrchestrator, get_inference_backend
from .llama_cpp import LlamaCppBackend

# 向后兼容：InferenceOrchestrator 导出为 InferenceBackend
InferenceBackend = InferenceOrchestrator
```

`get_inference_backend()` 返回 `InferenceOrchestrator` 的全局单例实例，路由层通过此函数获取推理后端。`InferenceBackend` 作为 `InferenceOrchestrator` 的别名导出，保持向后兼容。
