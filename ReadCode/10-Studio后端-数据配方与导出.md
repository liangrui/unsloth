# Unsloth Studio 后端分析（四）：数据配方与导出

本文档深入分析 Unsloth Studio 后端的数据配方系统（Data Recipe）与模型导出系统（Export），涵盖配方创建/验证/执行的完整生命周期、任务管理调度、OXC 代码验证器、导出编排架构，以及插件生态。

---

## 1. 数据配方系统

数据配方系统是 Unsloth Studio 的数据生成核心，基于 NVIDIA NeMo Data Designer 引擎封装，提供了从配方定义、验证到执行和发布的完整流程。

### 1.1 配方服务核心（service.py）

文件路径：`core/data_recipe/service.py`

该模块是数据配方的入口点，负责配方的构建、验证和预览执行，核心函数如下：

#### 1.1.1 图像上下文补丁机制

```python
# service.py:104-126
def _apply_data_designer_image_context_patch() -> None:
```

由于 Data Designer 原生的 `ImageContext._auto_resolve_context_value` 不支持 Unsloth Studio 前端传入的多种图像格式，该函数通过猴子补丁（Monkey Patch）方式增强了图像解析能力。补丁逻辑：

- **全局标记**：使用 `_IMAGE_CONTEXT_PATCHED` 全局变量确保只执行一次
- **前置检测**：检查 `ImageContext` 是否已有 `_unsloth_image_context_patch_applied` 标记，避免重复打补丁
- **包装调用**：在原始 `_auto_resolve_context_value` 之前插入 `_normalize_image_context_value` 预处理

`_normalize_image_context_value`（第61-101行）支持以下图像输入格式的归一化：

| 输入类型 | 处理方式 |
|---------|---------|
| `str` | 直接返回（URL 或 Base64） |
| `bytes/bytearray` | 编码为 Base64 |
| PIL Image | 保存为 PNG/JPEG/WEBP 后编码为 Base64 |
| `dict["url"]` | 提取 URL |
| `dict["image_url"]["url"]` | 提取嵌套 URL（OpenAI 格式） |
| `dict["data"]` | 提取 inline data |
| `dict["bytes"]` | 编码为 Base64 |
| `dict["path"]` | 从文件系统加载并编码 |

#### 1.1.2 模型提供者构建

```python
# service.py:129-149
def build_model_providers(recipe: dict[str, Any]):
```

从配方字典中提取 `model_providers` 列表，逐个构建 `ModelProvider` 对象。关键逻辑：

- **API Key 解析**：优先使用 `api_key` 字段，若为空则从 `api_key_env` 指定的环境变量读取
- **默认值**：`provider_type` 默认为 `"openai"`
- **扩展字段**：支持 `extra_headers` 和 `extra_body` 传递给底层 API

#### 1.1.3 MCP 提供者构建

```python
# service.py:167-214
def build_mcp_providers(recipe: dict[str, Any]) -> list:
```

MCP（Model Context Protocol）提供者支持三种类型：

1. **stdio**：本地子进程模式，通过 `stdio_mcp_enabled()` 门控（仅桌面端/显式开启），传递 `command`、`args`、`env`
2. **sse**：Server-Sent Events 远程服务模式
3. **streamable_http**：HTTP 流式远程服务模式

安全设计：stdio 类型在托管环境中被跳过，防止配方在服务端启动任意子进程。

#### 1.1.4 配方配置构建器

```python
# service.py:242-274
def build_config_builder(recipe: dict[str, Any]):
```

这是配方执行的关键桥梁函数，将前端配方字典转换为 Data Designer 的 `DataDesignerConfigBuilder`。处理流程：

1. **应用图像补丁**：`_apply_data_designer_image_context_patch()`
2. **分离核心配置**：从配方中移除 `model_providers` 和 `mcp_providers`
3. **清理前端元数据**：`_strip_frontend_model_config_metadata()` 移除 `gguf_variant` 等前端专用字段
4. **拆分 OXC 验证器**：`split_oxc_local_callable_validators()` 将 OXC 验证列从配方中提取
5. **构建配置**：`DataDesignerConfigBuilder.from_config()` 创建构建器
6. **注册 OXC 验证器**：`register_oxc_local_callable_validators()` 将提取的验证器注册到构建器
7. **附加处理器**：手动添加 `processors`（因 `from_config` 跳过处理器），支持 `drop_columns`、`schema_transform` 等

#### 1.1.5 DataDesigner 实例创建

```python
# service.py:277-303
def create_data_designer(recipe: dict[str, Any], *, artifact_path: str | None = None):
```

创建 `DataDesigner` 实例时的关键设计：

- **无 LLM 列表的配方**：当配方不含 LLM 列时，仍需提供一个 stub `ModelProvider`（`name="_unused"`），因为 Data Designer 内部要求注册表中至少有一个提供者
- **运行时验证**：`_validate_recipe_runtime_support()` 确保含 LLM 列的配方必须配置模型提供者

#### 1.1.6 验证与预览

```python
# service.py:306-309
def validate_recipe(recipe: dict[str, Any]) -> None:
```

验证流程：构建配置 → 创建 DataDesigner → 调用 `designer.validate(builder)`

```python
# service.py:312-330
def preview_recipe(recipe, num_records) -> tuple[list[dict], dict | None, dict | None]:
```

预览返回三元组：`(dataset, artifacts, analysis)`，其中数据集通过 `to_jsonable` 转换为 JSON 安全格式。

### 1.1.7 配方核心类型关系

下图展示了数据配方系统中核心类型之间的依赖与组合关系：

```mermaid
classDiagram
    class RecipeConfig {
        +dict model_providers
        +dict mcp_providers
        +list columns
        +list processors
        +dict seed_config
    }

    class ModelProvider {
        +str name
        +str provider_type
        +str api_key
        +str api_key_env
        +dict extra_headers
        +dict extra_body
    }

    class MCPProvider {
        +str type
        +str command
        +list args
        +str url
    }

    class OxcLocalCallableValidatorSpec {
        +str column_name
        +str lang
        +str validation_mode
        +str code_shape
    }

    class DataDesignerConfigBuilder {
        +from_config(recipe) DataDesignerConfigBuilder
        +register_oxc_local_callable_validators(specs)
        +add_processor(processor)
    }

    class DataDesigner {
        +validate(builder)
        +preview(num_records) tuple
        +create(artifact_path) Dataset
    }

    class ImageContext {
        -_auto_resolve_context_value()
        -_unsloth_image_context_patch_applied
    }

    class Processor {
        +str type
        +dict config
    }

    RecipeConfig "1" --> "*" ModelProvider : build_model_providers
    RecipeConfig "1" --> "*" MCPProvider : build_mcp_providers
    RecipeConfig "1" --> "*" OxcLocalCallableValidatorSpec : split_oxc_local_callable_validators
    RecipeConfig "1" --> "*" Processor : 附加处理器
    RecipeConfig ..> DataDesignerConfigBuilder : 构建为
    DataDesignerConfigBuilder ..> DataDesigner : 创建
    DataDesignerConfigBuilder --> "*" OxcLocalCallableValidatorSpec : 注册验证器
    ImageContext ..> RecipeConfig : 图像补丁增强
    MCPProvider : stdio / sse / streamable_http
    Processor : drop_columns / schema_transform
```

### 1.2 HuggingFace 集成（huggingface.py）

文件路径：`core/data_recipe/huggingface.py`

该模块负责将配方生成的数据集发布到 HuggingFace Hub。

#### 1.2.1 制品路径安全验证

```python
# huggingface.py:24-41
def _resolve_recipe_artifact_path(artifact_path: str) -> Path:
```

安全检查三步骤：
1. **路径遍历防护**：使用 `resolved.relative_to(root)` 确保制品路径在 `recipe_datasets_root()` 之下
2. **存在性检查**：验证制品目录存在
3. **类型检查**：确认路径是目录而非文件

#### 1.2.2 数据集发布流程

```python
# huggingface.py:44-121
def publish_recipe_dataset(*, artifact_path, repo_id, description, hf_token, private) -> str:
```

发布流程如下：

1. **验证制品路径**：`_resolve_recipe_artifact_path()`
2. **创建 HF 客户端**：`HuggingFaceHubClient(token=hf_token)`
3. **验证仓库 ID 和数据集路径**
4. **创建或获取仓库**：`_create_or_get_repo()`
5. **读取元数据**：从 `metadata.json` 和 `sdg_config.json` 加载
6. **生成数据集卡片**：`DataDesignerDatasetCard.from_metadata()`，并将页脚替换为 Unsloth Studio 品牌
7. **推送卡片到 Hub**：显式传递 `token` 参数（因 Data Designer 默认丢弃 token）
8. **上传文件**：依次上传主数据集（parquet）、图片、处理器输出、配置文件
9. **返回 URL**：`https://huggingface.co/datasets/{repo_id}`

### 1.3 JSON 序列化（jsonable.py）

文件路径：`core/data_recipe/jsonable.py`

该模块提供两种序列化策略，处理 Data Designer 输出中的特殊类型。

#### 1.3.1 基础序列化 `to_jsonable`

```python
# jsonable.py:62-86
def to_jsonable(value: Any) -> Any:
```

转换规则：

| 输入类型 | 输出 |
|---------|------|
| `np.ndarray` | `value.tolist()` |
| `np.generic`（标量） | `value.item()` |
| `dict` | 递归转换所有键值 |
| `list/tuple/set` | 递归转换所有元素 |
| 带有 `isoformat()` 方法的对象 | 调用 `isoformat()`（日期时间） |
| 其他 | 原样返回 |

#### 1.3.2 预览序列化 `to_preview_jsonable`

```python
# jsonable.py:104-119
def to_preview_jsonable(value: Any) -> Any:
```

在 `to_jsonable` 基础上增加了图像处理：

- **PIL Image**：转换为 JPEG 格式的 Base64 编码 payload，包含 `type`、`mime`、`width`、`height`、`data` 字段
- **HF Image Dict**：从 `bytes` 或 `path` 字段重建 PIL Image 后转换
- **bytes/bytearray**：直接 Base64 编码
- **其他非基本类型**：调用 `str()` 转换

---

## 2. 配方任务管理

配方任务管理子系统采用进程级隔离架构，将耗时的数据生成任务放入独立子进程执行，通过多进程队列实现事件驱动的状态同步。

### 2.1 类型定义（types.py）

文件路径：`core/data_recipe/jobs/types.py`

#### 2.1.1 JobStatus

```python
# types.py:10-18
JobStatus = Literal["created", "pending", "active", "cancelling", "cancelled", "error", "completed"]
```

任务生命周期的七种状态，状态转换关系：

```
created → pending → active → completed
                   ↓         ↓
              cancelling  error
                   ↓
              cancelled
```

#### 2.1.2 核心数据类

- **Progress**（第22-29行）：进度跟踪，包含 `done`、`total`、`percent`、`eta_sec`、`rate`、`ok`、`failed`
- **BatchProgress**（第33-35行）：批次进度，`idx` 和 `total`
- **SourceProgress**（第39-52行）：数据源抓取进度，专为 GitHub 设计，包含 `repo`、`resource`、`page`、`fetched_items`、`estimated_total`、`rate_remaining`、`retry_after_sec`
- **ModelUsage**（第56-65行）：模型使用统计，包含 token 计数（input/output/total/tps）和请求统计（success/failed/total/rpm）
- **Job**（第69-102行）：任务完整状态，聚合上述所有数据类，并维护内部状态如 `_column_done`（每列完成行数）、`_source_seen_pages`（已抓取页面去重）、`_source_counts`（每资源抓取计数）

### 2.2 常量定义（constants.py）

文件路径：`core/data_recipe/jobs/constants.py`

定义了配方执行的阶段常量和事件类型：

**执行阶段**：`create`、`preview`、`dag`、`healthcheck`、`sampling`、`source`、`column_config`、`generating`、`batch`、`profiling`

**事件类型**：`job.enqueued`、`job.started`、`job.cancelling`、`job.cancelled`、`job.completed`、`job.error`

**USAGE_RESET_STAGES**：当任务进入这些阶段时，重置模型使用统计的解析状态。

### 2.3 任务管理器（manager.py）

文件路径：`core/data_recipe/jobs/manager.py`

`JobManager` 是单例任务运行器，设计为同一时间只运行一个任务。

#### 2.3.1 任务启动

```python
# manager.py:126-187
def start(self, *, recipe, run, internal_api_key_id=None) -> str:
```

启动流程：

1. **LLM 列计数**：统计配方中 `column_type` 以 `"llm"` 开头的列数，用于进度计算
2. **并发保护**：`self._lock` 确保线程安全，检查是否有正在运行的任务
3. **创建 Job**：生成 UUID 作为 `job_id`，设置初始状态为 `"pending"`
4. **GitHub 源估算**：`_github_source_estimated_total()` 根据仓库数 × 资源类型数 × limit 估算总条目数
5. **子进程启动**：使用 `mp.get_context("spawn")` 创建子进程，通过 `native_path_secret_removed_for_child_start` 上下文管理器移除原生路径密钥
6. **事件泵线程**：启动 `_pump_loop` 后台线程消费子进程事件
7. **发射入队事件**：`EVENT_JOB_ENQUEUED`

#### 2.3.2 SSE 订阅机制

```python
# manager.py:383-399
def subscribe(self, job_id, *, after_seq=None) -> Subscription | None:
```

SSE（Server-Sent Events）订阅设计：

- **重放缓冲区**：`_events` 是 `deque(maxlen=5000)`，保留最近 5000 个事件用于重放
- **序列号过滤**：`after_seq` 参数允许客户端从指定序列号之后开始接收，避免重复
- **背压处理**：每个订阅者队列 `maxsize=2000`，满时自动移除

`Subscription` 类（第91-111行）提供：
- `next_event(timeout_sec)`：异步等待下一个事件，使用 `asyncio.to_thread` 包装阻塞队列读取
- `format_sse(event)`：将事件格式化为 SSE 协议字节流（`id`/`event`/`data` 三行格式）

#### 2.3.3 事件泵循环

```python
# manager.py:449-494
def _pump_loop(self) -> None:
```

后台线程的核心循环：

1. **读取事件**：`_read_queue_with_timeout(mp_q, timeout_sec=0.25)` 从多进程队列读取
2. **处理事件**：`_handle_event(job, event)` 更新 Job 状态并广播
3. **进程退出检测**：当子进程不再存活时，排空剩余事件，设置终态
4. **密钥回收**：`_retire_workflow_key()` 在任务终态时撤销 `sk-unsloth-*` API 密钥

#### 2.3.4 数据集分页加载

```python
# manager.py:284-381
def get_dataset(self, job_id, *, limit, offset=0) -> dict | None:
```

支持两种数据源：

1. **内存数据集**：直接切片（preview 模式）
2. **磁盘 Parquet**：优先使用 DuckDB 读取（高性能），回退到 Data Designer 的 `read_parquet_dataset`

DuckDB 读取策略（第334-370行）：
- 使用 `read_parquet` 带 `filename=true` 参数
- 通过 `row_number() OVER (PARTITION BY filename)` 保证跨文件排序一致性
- 移除辅助列 `filename` 和 `__row_num__`

#### 2.3.5 工作流密钥回收

```python
# manager.py:537-552
def _retire_workflow_key(self, job: Job) -> None:
```

当任务到达终态时，撤销为本地模型工作流铸造的 `sk-unsloth-*` API 密钥。设计为尽力而为（best-effort），失败时静默吞异常——密钥本身有 24 小时 TTL 兜底。

### 2.3.6 JobManager 任务调度流程

下图展示了 JobManager 从接收请求到任务完成的完整调度流程：

```mermaid
flowchart TD
    A[前端提交配方执行请求] --> B[JobManager.start]
    B --> C[统计 LLM 列数]
    C --> D{并发锁检查}
    D -->|已有运行中任务| D1[拒绝请求]
    D -->|无运行中任务| E[创建 Job 对象]
    E --> E1[生成 job_id UUID]
    E1 --> E2[设置状态为 pending]
    E2 --> F[估算 GitHub 源总量]
    F --> G[创建子进程 spawn]
    G --> G1[移除原生路径密钥]
    G1 --> H[启动事件泵线程 _pump_loop]
    H --> I[发射 EVENT_JOB_ENQUEUED]

    I --> J[子进程: run_job_process]
    J --> J1[发射 EVENT_JOB_STARTED]
    J1 --> J2[构建配置和 DataDesigner]
    J2 --> J3[注册日志捕获器]
    J3 --> J4{执行模式}
    J4 -->|preview| J5[designer.preview]
    J4 -->|full| J6[designer.create]

    J5 --> K[事件队列推送结果]
    J6 --> K1[保存到磁盘 Parquet]
    K1 --> K2{merge_batches?}
    K2 -->|是| K3[合并为单个 Parquet]
    K2 -->|否| K4[保留多批次文件]
    K3 --> K
    K4 --> K

    K --> L[_pump_loop 读取事件]
    L --> L1[_read_queue_with_timeout]
    L1 --> L2[_handle_event]
    L2 --> L3[parse.py: 日志解析为 ParsedUpdate]
    L3 --> L4[更新 Job 状态和进度]
    L4 --> L5[广播 SSE 事件到订阅者]

    L5 --> M[前端 SSE 订阅接收]
    L5 --> N[状态查询 API]

    L2 --> O{子进程是否存活?}
    O -->|否| P[排空剩余事件]
    P --> Q[设置终态]
    Q --> R[_retire_workflow_key 回收密钥]
    R --> S[任务完成]
```

### 2.4 任务工作进程（worker.py）

文件路径：`core/data_recipe/jobs/worker.py`

#### 2.4.1 子进程入口

```python
# worker.py:75-188
def run_job_process(*, event_queue, recipe, run) -> None:
```

子进程执行流程：

1. **环境配置**：抑制 Python 警告，配置日志系统
2. **发射启动事件**：`EVENT_JOB_STARTED`
3. **构建配置和 DataDesigner**：调用 `build_config_builder(recipe)` 和 `create_data_designer(recipe, artifact_path=...)`
4. **日志捕获**：创建 `_QueueLogHandler` 附加到 `data_designer`、`scraper`、`gh_client`、`data_designer_github_repo_seed` 四个日志器
5. **执行模式分支**：
   - **preview**：调用 `designer.preview()`，结果直接放入事件
   - **full**：调用 `designer.create()`，结果保存到磁盘
6. **批次合并**：如果 `merge_batches=True`，调用 `_merge_batches_to_single_parquet()` 将多个 Parquet 文件合并为单个文件
7. **异常处理**：捕获所有异常，发送 `EVENT_JOB_ERROR` 事件

#### 2.4.2 日志脱敏

```python
# worker.py:30-32
def _sanitize_log_message(message: str) -> str:
```

两个正则表达式脱敏规则：
- `_RE_GITHUB_CURSOR`：替换 GitHub cursor 参数为 `<redacted>`
- `_RE_SECRET_TOKEN`：替换 `ghp_`/`gho_`/`ghu_`/`ghs_`/`ghr_`/`github_pat_`/`sk-unsloth-` 前缀的令牌为 `<redacted-token>`

#### 2.4.3 Parquet 合并

```python
# worker.py:191-240
def _merge_batches_to_single_parquet(base_dataset_path) -> None:
```

当存在多个 Parquet 文件时，读取所有文件合并为一个 `batch_00000.parquet`，并更新 `metadata.json` 中的 `file_paths`、`total_num_batches`、`num_completed_batches`。

### 2.5 日志解析（parse.py）

文件路径：`core/data_recipe/jobs/parse.py`

该模块将 Data Designer 的文本日志解析为结构化的 `ParsedUpdate`，实现从非结构化日志到结构化 UI 状态的转换。

#### 2.5.1 正则表达式模式

模块定义了约 20 个正则表达式，覆盖 Data Designer 的所有日志模式：

| 正则 | 匹配内容 | 解析阶段 |
|------|---------|---------|
| `_RE_SAMPLERS` | "Preparing samplers to generate N records across M columns" | `STAGE_SAMPLING` |
| `_RE_COLCFG` | "model config for column 'X'" | `STAGE_COLUMN_CONFIG` |
| `_RE_PROCESSING_COL` | "Processing ... column 'X'" | `STAGE_GENERATING` |
| `_RE_PROGRESS` | "progress: D/T (P%) complete, O ok, F failed, R rec/s, eta Es" | `STAGE_GENERATING` |
| `_RE_BATCH` | "Processing batch I of T" | `STAGE_BATCH` |
| `_RE_GITHUB_PAGE` | GitHub 分页抓取 | `STAGE_SOURCE` |
| `_RE_GITHUB_RATE_LIMIT` | GitHub 速率限制 | `STAGE_SOURCE` |

#### 2.5.2 总体进度计算

```python
# parse.py:427-463
def _compute_overall_progress(job, column_progress) -> Progress:
```

多列进度聚合算法：

1. 记录每列的完成行数到 `job._column_done`
2. 计算所有列完成行数之和，除以总列数得到整体完成行数
3. 进度只增不减（`done < prev_done` 时保留旧值）
4. 百分比同样只增不减

#### 2.5.3 GitHub 源进度追踪

```python
# parse.py:372-424
def _apply_source_progress(job, progress) -> SourceProgress:
```

去重设计：使用 `_source_seen_pages` 集合记录已处理的 `(repo:resource:page)` 组合，避免重复计数。`fetched_items` 通过 `_source_counts` 累加各资源的页面条目数。

---

## 3. OXC 验证器

OXC 验证器是一个基于 Node.js 的代码质量验证系统，集成在数据配方中用于验证生成的代码列。

### 3.1 Python 端集成（local_callable_validators.py）

文件路径：`core/data_recipe/local_callable_validators.py`

#### 3.1.1 验证器规格解析

```python
# local_callable_validators.py:53-80
def split_oxc_local_callable_validators(recipe_core) -> tuple[dict, list[OxcLocalCallableValidatorSpec]]:
```

从配方中提取 OXC 验证列的流程：

1. 深拷贝配方（避免修改原始数据）
2. 遍历所有列，调用 `_parse_oxc_spec()` 识别 OXC 验证列
3. 将识别出的列从配方中移除（因 Data Designer 不识别此类型）
4. 返回清理后的配方和验证器规格列表

识别条件（`_parse_oxc_spec`，第115-155行）：
- `column_type == "validation"`
- `validator_type == "local_callable"`
- `validation_function` 以 `"unsloth_oxc_validator"` 开头

#### 3.1.2 验证标记解析

```python
# local_callable_validators.py:166-177
def _parse_oxc_validation_marker(fn_name) -> tuple[str, str, str]:
```

标记格式：`unsloth_oxc_validator:<lang>:<mode>:<code_shape>`

- **lang**：`javascript`/`typescript`/`jsx`/`tsx`（默认 `javascript`）
- **mode**：`syntax`/`lint`/`syntax+lint`（默认 `syntax`）
- **code_shape**：`auto`/`module`/`snippet`（默认 `auto`）

#### 3.1.3 验证函数构建

```python
# local_callable_validators.py:180-216
def _build_oxc_validation_function(lang, validation_mode, code_shape):
```

使用 `@lru_cache(maxsize=8)` 缓存验证函数，避免重复构建。验证函数接收 pandas DataFrame，提取第一列的代码值，调用 `_run_oxc_batch()` 执行 Node.js 验证。

#### 3.1.4 Node.js 子进程调用

```python
# local_callable_validators.py:219-307
def _run_oxc_batch(*, node_lang, validation_mode, code_shape, code_values) -> list[dict]:
```

调用流程：

1. **检查运行器**：验证 `_OXC_RUNNER_PATH`（`oxc-validator/validate.mjs`）存在
2. **构建 Payload**：`{lang, mode, code_shape, codes}` 的 JSON
3. **子进程执行**：`subprocess.run(["node", validate.mjs])`，通过 stdin 传入 JSON
4. **环境隔离**：设置 `TMPDIR`/`TMP`/`TEMP` 到专用临时目录，移除原生路径密钥
5. **结果解析**：解析 stdout 的 JSON 数组，提取 `is_valid`、`error_count`、`error_message`、`severity`、`code`、`labels`、`codeframe`、`warning_count`
6. **降级处理**：任何失败都返回 `_fallback_results()`，标记所有行为无效

### 3.2 Node.js 端实现（validate.mjs）

文件路径：`core/data_recipe/oxc-validator/validate.mjs`

#### 3.2.1 架构概览

依赖两个 OXC 工具：
- **oxc-parser**（`^0.131.0`）：语法解析器
- **oxlint**（`^1.65.0`）：代码风格检查器

#### 3.2.2 代码形状处理

```javascript
// validate.mjs:74-90
function makeValidationEntry({ code, index, lang, codeShape })
```

三种代码形状：
- **module**：原样传入，作为 ES Module 解析
- **snippet**：包裹为 `(() => { ... })(); export {};`，使代码片段可以被解析为合法模块
- **auto**：先尝试 module，若语法错误再尝试 snippet，取错误较少者

#### 3.2.3 语法验证

```javascript
// validate.mjs:278-327
function validateSyntaxOne({ code, lang, index, codeShape })
```

`auto` 模式的双重尝试策略：
1. 以 `module` 形状解析，若无错误则直接返回
2. 以 `snippet` 形状解析，若无错误则返回
3. 两者都有错误时，取错误数较少者

#### 3.2.4 Lint 验证

```javascript
// validate.mjs:377-485
function runLintBatch(entries)
```

批量 Lint 流程：
1. 创建临时目录，将每段代码写入 `snippet_{index}.{ext}` 文件
2. 调用 `oxlint` 二进制，参数：`-A no-unused-vars -A no-new-array --format json`
3. 解析 JSON 输出，按文件名索引分组诊断结果
4. 区分 error 和 warning，优先报告 error
5. 清理临时目录

#### 3.2.5 综合验证模式

```javascript
// validate.mjs:499-543
function runValidation({ codes, lang, mode, codeShape })
```

三种验证模式：
- **syntax**：仅语法检查
- **lint**：仅 Lint 检查（先解析确定代码形状）
- **syntax+lint**：先语法检查，仅对语法通过的代码执行 Lint

---

## 4. 导出系统

导出系统采用子进程编排架构，将 GPU 密集的模型导出操作隔离在独立进程中，支持多种导出格式和 HuggingFace Hub 推送。

### 4.1 导出后端（export.py）

文件路径：`core/export/export.py`

`ExportBackend` 是导出操作的实际执行者，运行在子进程内。

#### 4.1.1 检查点加载

```python
# export.py:146-289
def load_checkpoint(self, checkpoint_path, max_seq_length=2048, load_in_4bit=True, trust_remote_code=False):
```

模型类型自动检测与加载策略：

| 模型类型 | 检测方式 | 加载方法 |
|---------|---------|---------|
| CSM 音频 | `detect_audio_type()` | `FastModel.from_pretrained` + `CsmForConditionalGeneration` |
| Whisper 音频 | `detect_audio_type()` | `FastModel.from_pretrained` + `WhisperForConditionalGeneration` |
| SNAC (Orpheus) 音频 | `detect_audio_type()` | `FastLanguageModel.from_pretrained` |
| BiCodec (Spark-TTS) 音频 | `detect_audio_type()` | `FastModel.from_pretrained` |
| DAC (OuteTTS) 音频 | `detect_audio_type()` | `FastModel.from_pretrained` |
| 视觉模型 | `is_vision_model()` | `FastVisionModel.from_pretrained` |
| 文本模型 | 默认 | `FastLanguageModel.from_pretrained` |

PEFT 检测：GPU 环境通过 `isinstance(model, PeftModel)` 判断，MLX 环境通过 `adapter_config.json` 存在性判断。

#### 4.1.2 合并模型导出

```python
# export.py:307-425
def export_merged_model(self, save_directory, format_type, push_to_hub, repo_id, hf_token, private):
```

支持两种精度格式：
- **16-bit (FP16)**：`save_method = "merged_16bit"`
- **4-bit (FP4)**：`save_method = "merged_4bit_forced"`

MLX 平台使用 `merged_16bit`/`merged_4bit` 方法。导出后写入 `export_metadata.json` 记录基础模型信息。

#### 4.1.3 GGUF 导出

```python
# export.py:562-729
def export_gguf(self, save_directory, quantization_method, push_to_hub, repo_id, hf_token):
```

GGUF 导出是最复杂的导出路径，涉及多个文件重定位步骤：

1. **llama.cpp 脚本锁定**：设置 `UNSLOTH_LLAMA_CPP_SCRIPTS_DIR` 环境变量，防止转换脚本版本漂移
2. **WSL 补丁**：`_apply_wsl_sudo_patch()` 在 WSL 环境下跳过 sudo 检查
3. **快照现有 GGUF**：记录 `cwd` 下已有的 `.gguf` 文件
4. **执行转换**：`save_pretrained_gguf(model_save_path, tokenizer, quantization_method)`
5. **文件重定位**：将 `cwd` 下新生成的 `.gguf` 文件移动到导出目录
6. **子目录扁平化**：将 `model_gguf/` 等子目录中的 GGUF 文件移出并清理
7. **检查点目录清理**：处理非 PEFT 模型在检查点路径下生成的 `*_gguf` 目录

#### 4.1.4 LoRA 适配器导出

```python
# export.py:731-803
def export_lora_adapter(self, save_directory, push_to_hub, repo_id, hf_token, private):
```

仅导出 LoRA 适配器权重（不合并），MLX 使用 `save_lora_adapters()`，GPU 使用 `save_pretrained()`。

### 4.2 导出编排器（orchestrator.py）

文件路径：`core/export/orchestrator.py`

`ExportOrchestrator` 是导出系统的主入口，通过子进程委托所有 ML 操作。

#### 4.2.1 子进程生命周期

```python
# orchestrator.py:164-230
def _spawn_subprocess(self, config) -> None:
def _shutdown_subprocess(self, timeout=10.0) -> None:
```

关闭流程四步骤：
1. 排空残留响应
2. 发送 `shutdown` 命令
3. 等待优雅退出（默认 10 秒）
4. 强制终止（`terminate` → `kill`）

#### 4.2.2 实时日志捕获

```python
# orchestrator.py:93-154
def _append_log(self, entry) -> None:
def clear_logs(self) -> None:
def get_logs_since(self, cursor) -> Tuple[list, int]:
```

日志系统设计：
- **环形缓冲区**：`deque(maxlen=4000)`，约 1MB 内存占用
- **单调序列号**：`_log_seq` 永不重置，SSE 客户端可稳定游标
- **运行起点快照**：`_run_start_seq` 在每次操作开始时捕获，确保后连接的客户端也能看到完整输出
- **活动状态标记**：`_export_active` 标记导出是否正在进行

#### 4.2.3 响应等待

```python
# orchestrator.py:264-325
def _wait_response(self, expected_type, timeout=3600.0) -> dict:
```

超时设计：默认 1 小时（GGUF 转换 30B+ 模型可能需要 20-30 分钟）。等待期间：
- **log 类型**：转发到日志缓冲区
- **status 类型**：同时转发到日志缓冲区（高级进度信息）
- **error 类型**：立即抛出 `RuntimeError`
- **子进程崩溃**：检测到子进程死亡时抛出异常

#### 4.2.4 检查点加载策略

```python
# orchestrator.py:344-402
def load_checkpoint(self, checkpoint_path, ...) -> Tuple[bool, str]:
```

**每次加载都创建新子进程**，确保干净的 Python 解释器状态。这是解决 transformers 版本切换问题的关键设计——不同模型可能需要不同版本的 transformers。

### 4.2.5 ExportOrchestrator 导出编排流程

下图展示了 ExportOrchestrator 从检测模型类型到完成导出的完整编排流程：

```mermaid
flowchart TD
    A[前端请求导出] --> B[ExportOrchestrator 接收请求]
    B --> C{当前是否有子进程?}
    C -->|是| D[_shutdown_subprocess 关闭旧子进程]
    D --> D1[排空残留响应]
    D1 --> D2[发送 shutdown 命令]
    D2 --> D3[等待优雅退出 10秒]
    D3 --> D4[强制 terminate → kill]
    C -->|否| E[_spawn_subprocess 创建新子进程]
    D4 --> E

    E --> F[worker: FD级日志捕获]
    F --> G[worker: 激活 transformers 版本]
    G --> H[worker: 导入 ML 库]
    H --> I[ExportBackend.load_checkpoint]
    I --> I1{检测模型类型}
    I1 -->|CSM/Whisper/SNAC/BiCodec/DAC 音频| I2[FastModel + 音频专用类]
    I1 -->|视觉模型| I3[FastVisionModel.from_pretrained]
    I1 -->|文本模型| I4[FastLanguageModel.from_pretrained]
    I2 --> J[返回 loaded 响应]
    I3 --> J
    I4 --> J

    J --> K[Orchestrator 记录模型信息]
    K --> L{选择导出格式}
    L -->|merged 16bit/4bit| M[export_merged_model]
    L -->|GGUF| N[export_gguf]
    L -->|LoRA 适配器| O[export_lora_adapter]
    L -->|Base 模型| P[export_base_model]

    M --> Q[发送 export 命令到子进程]
    N --> Q
    O --> Q
    P --> Q

    Q --> R[worker: _handle_export]
    R --> R1[开启日志转发门控 _log_forward_gate.set]
    R1 --> R2[调用 ExportBackend 对应方法]
    R2 --> R3[FD 捕获输出 → resp_queue]

    R3 --> S[_wait_response 等待结果]
    S --> S1{响应类型}
    S1 -->|log/status| S2[追加到日志缓冲区 deque]
    S1 -->|error| S3[抛出 RuntimeError]
    S1 -->|result| S4[返回导出结果]

    S2 --> S5[SSE 推送到前端]
    S4 --> T{推送 HuggingFace Hub?}
    T -->|是| U[push_to_hub / upload_folder]
    T -->|否| V[返回本地路径]
    U --> W[导出完成]
    V --> W
```

### 4.3 导出工作进程（worker.py）

文件路径：`core/export/worker.py`

#### 4.3.1 FD 级日志捕获

```python
# worker.py:50-179
def _setup_log_capture(resp_queue) -> None:
```

这是导出日志流的核心机制，通过操作系统级别的文件描述符重定向实现：

1. **保存原始 FD**：`os.dup(1)` / `os.dup(2)` 保存原始 stdout/stderr
2. **创建管道**：`os.pipe()` 创建读写对
3. **重定向 FD**：`os.dup2(w_out, 1)` / `os.dup2(w_err, 2)` 将 fd 1/2 指向管道写端
4. **启动读取线程**：两个守护线程分别读取 stdout/stderr 管道
5. **双写策略**：每行同时回写到原始 FD（服务器控制台可见）和转发到 `resp_queue`
6. **日志门控**：`_log_forward_gate` 控制是否转发到父进程（引导阶段关闭，导出阶段开启）

#### 4.3.2 日志转发门控

```python
# worker.py:47
_log_forward_gate = threading.Event()
```

门控设计：
- **默认关闭**：引导阶段（transformers venv 激活、Unsloth/torch 导入、模型加载等）的噪声输出不转发到 UI
- **导出时开启**：`_handle_export()` 调用 `_log_forward_gate.set()`，此后所有输出都转发
- **进程级重置**：编排器每次加载新检查点都创建新子进程，门控自动重置为关闭

#### 4.3.3 命令循环

```python
# worker.py:365-572
def run_export_process(*, cmd_queue, resp_queue, config) -> None:
```

子进程生命周期：

1. **FD 捕获**：`_setup_log_capture()` 最先执行
2. **环境配置**：禁用 tokenizers 并行、Python 警告、启用无缓冲输出
3. **Transformers 版本激活**：`_activate_transformers_version()` 在 ML 导入之前
4. **ML 库导入**：导入 `ExportBackend`、`transformers`
5. **初始加载**：创建 `ExportBackend` 并加载检查点
6. **命令循环**：处理 `load`、`export`、`cleanup`、`status`、`shutdown` 命令

---

## 5. 插件系统

数据配方的种子数据源通过插件机制扩展，遵循 Data Designer 的 `data_designer.plugins` 入口点规范。

### 5.1 GitHub 仓库种子插件

目录：`plugins/data-designer-github-repo-seed/`

#### 5.1.1 功能概述

该插件从 GitHub 仓库抓取真实数据（issues、pull requests、commits），作为配方的种子数据集。

**输出列**：

| 列名 | 描述 |
|------|------|
| `item_type` | `issue` / `pull` / `commit` |
| `repo` | `owner/name` 格式 |
| `number` | Issue/PR 编号或 commit SHA |
| `title` | 标题或 commit 消息首行 |
| `body` | Issue/PR 正文或完整 commit 消息 |
| `state` | `OPEN` / `CLOSED` / `MERGED` |
| `author` | 作者 GitHub 登录名 |
| `created_at` | ISO8601 时间戳 |
| `url` | 永久链接 |
| `labels` | 标签名称列表 |
| `comments` | 前 N 条评论拼接 |

#### 5.1.2 配置格式

```json
{
  "seed_config": {
    "source": {
      "seed_type": "github_repo",
      "repos": ["unslothai/unsloth"],
      "token": "",
      "item_types": ["issues", "pulls"],
      "limit": 100,
      "include_comments": true,
      "max_comments_per_item": 30
    }
  }
}
```

#### 5.1.3 技术实现

- **API**：使用 GitHub GraphQL API 批量获取数据
- **认证**：支持 `public_repo`（公开仓库）和 `repo`（私有仓库）scope
- **速率限制**：检查 `x-ratelimit-*` 响应头，在预算不足时自动休眠
- **入口点**：`data_designer.plugins` → `github_repo_seed = data_designer_github_repo_seed.plugin:github_repo_seed_plugin`
- **依赖**：`data-designer-engine>=0.5.4,<0.6`、`requests>=2.31`

### 5.2 非结构化数据种子插件

目录：`plugins/data-designer-unstructured-seed/`

#### 5.2.1 功能概述

该插件从本地非结构化文档（PDF、Word 等）提取文本，作为配方的种子数据。

#### 5.2.2 技术实现

- **入口点**：`data_designer.plugins` → `unstructured = data_designer_unstructured_seed.plugin:unstructured_seed_plugin`
- **依赖**：
  - `data-designer-engine>=0.5.4,<0.6`
  - `pandas>=2,<3`
  - `pymupdf>=1.24.0`：PDF 解析
  - `pymupdf4llm>=0.0.17`：PDF 转 Markdown
  - `mammoth>=1.8.0`：Word 文档转 HTML

---

## 6. 整体架构流程图

### 6.1 数据配方执行流程

```mermaid
flowchart TD
    A[前端提交配方] --> B[service.py: build_config_builder]
    B --> B1[应用图像上下文补丁]
    B --> B2[清理前端元数据]
    B --> B3[拆分 OXC 验证器]
    B --> B4[构建 DataDesignerConfigBuilder]
    B --> B5[注册 OXC 验证器]
    B --> B6[附加处理器]

    B --> C{执行类型}
    C -->|验证| D[validate_recipe]
    C -->|预览| E[preview_recipe]
    C -->|完整执行| F[JobManager.start]

    F --> F1[创建子进程]
    F1 --> F2[worker.py: run_job_process]
    F2 --> F3[构建配置和 DataDesigner]
    F3 --> F4{执行模式}
    F4 -->|preview| F5[designer.preview]
    F4 -->|full| F6[designer.create]

    F5 --> F7[事件队列: job.completed]
    F6 --> F8[保存到磁盘 Parquet]
    F8 --> F9[可选: 合并批次]
    F9 --> F7

    F7 --> G[manager.py: _pump_loop]
    G --> G1[解析日志消息]
    G1 --> G2[更新 Job 状态]
    G2 --> G3[广播 SSE 事件]

    G3 --> H[前端 SSE 订阅]
    G3 --> I[状态查询 API]

    F8 --> J[huggingface.py: publish_recipe_dataset]
    J --> J1[验证制品路径]
    J --> J2[创建 HF 仓库]
    J --> J3[上传数据集文件]
    J --> J4[返回 HF URL]
```

### 6.2 OXC 验证流程

```mermaid
flowchart LR
    A[配方列定义] --> B{column_type=validation?}
    B -->|否| C[保留在配方中]
    B -->|是| D{validator_type=local_callable?}
    D -->|否| C
    D -->|是| E{validation_function 以 unsloth_oxc_validator 开头?}
    E -->|否| C
    E -->|是| F[提取 OxcLocalCallableValidatorSpec]

    F --> G[从配方中移除该列]
    G --> H[构建验证函数]
    H --> I[注册为 ValidationColumnConfig]

    I --> J[DataDesigner 执行时调用]
    J --> K[构建 JSON Payload]
    K --> L[subprocess: node validate.mjs]

    L --> M{验证模式}
    M -->|syntax| N[oxc-parser 语法检查]
    M -->|lint| O[oxlint 代码检查]
    M -->|syntax+lint| P[先语法后 Lint]

    N --> Q[返回验证结果]
    O --> Q
    P --> Q

    Q --> R[更新 DataFrame 列]
```

### 6.3 模型导出流程

```mermaid
flowchart TD
    A[前端请求导出] --> B[ExportOrchestrator]
    B --> C{操作类型}

    C -->|load_checkpoint| D[关闭旧子进程]
    D --> E[创建新子进程]
    E --> F[worker: 激活 transformers 版本]
    F --> G[worker: 导入 ML 库]
    G --> H[worker: ExportBackend.load_checkpoint]
    H --> I[返回 loaded 响应]

    C -->|export_merged| J[发送 export 命令]
    C -->|export_base| J
    C -->|export_gguf| J
    C -->|export_lora| J

    J --> K[worker: _handle_export]
    K --> K1[开启日志转发门控]
    K1 --> K2[调用 ExportBackend 对应方法]
    K2 --> K3[返回导出结果]

    K2 --> L{导出类型}
    L -->|merged| M[save_pretrained_merged]
    L -->|base| N[save_pretrained]
    L -->|gguf| O[save_pretrained_gguf + 文件重定位]
    L -->|lora| P[save_pretrained / save_lora_adapters]

    M --> Q{推送 Hub?}
    N --> Q
    O --> Q
    P --> Q

    Q -->|是| R[push_to_hub_merged / upload_folder]
    Q -->|否| S[返回本地路径]

    K3 --> T[日志流: SSE 推送到前端]
```

### 6.4 导出子进程命令循环

```mermaid
stateDiagram-v2
    [*] --> 初始化: spawn
    初始化 --> FD捕获: setup_log_capture
    FD捕获 --> 版本激活: activate_transformers
    版本激活 --> ML导入: import ExportBackend
    ML导入 --> 检查点加载: load_checkpoint
    检查点加载 --> 命令循环: loaded

    命令循环 --> 命令循环: load → 重新加载
    命令循环 --> 命令循环: export → 执行导出
    命令循环 --> 命令循环: cleanup → 清理内存
    命令循环 --> 命令循环: status → 返回状态
    命令循环 --> [*]: shutdown → 退出
```

---

## 7. 关键设计总结

### 7.1 进程隔离策略

数据配方和模型导出都采用子进程隔离架构，但策略不同：

| 维度 | 数据配方 | 模型导出 |
|------|---------|---------|
| 子进程生命周期 | 任务级（执行完即退出） | 会话级（持久存活直到下次加载） |
| 通信模式 | 单向事件流（worker → manager） | 双向命令/响应 |
| 并发模型 | 单任务串行 | 单任务串行 + 日志流并行 |
| 重启策略 | 每次任务自动重启 | 每次加载检查点重启 |

### 7.2 安全设计

- **路径遍历防护**：HuggingFace 发布时验证制品路径在允许范围内
- **令牌脱敏**：日志中自动替换 GitHub token 和 API key
- **子进程密钥隔离**：子进程启动时移除原生路径密钥
- **stdio MCP 门控**：托管环境禁止启动本地子进程
- **工作流密钥回收**：任务终态时撤销临时 API 密钥

### 7.3 可观测性

- **SSE 实时流**：配方执行和导出过程都通过 SSE 推送实时进度
- **日志解析**：将 Data Designer 的文本日志解析为结构化状态
- **FD 级捕获**：导出子进程通过文件描述符重定向捕获所有输出
- **门控机制**：引导阶段噪声被过滤，仅导出阶段的输出转发到 UI
