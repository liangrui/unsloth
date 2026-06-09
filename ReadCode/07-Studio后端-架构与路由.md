# Unsloth Studio 后端架构与路由分析

## 一、FastAPI 应用架构

### 1.1 应用主入口 main.py 概览

`main.py`（748+ 行）是 Unsloth Studio 后端的核心入口文件，承担了应用创建、生命周期管理、中间件配置、路由注册和前端静态文件服务等职责。该文件以模块级代码的形式完成了大量初始化工作，在 FastAPI 应用实例化之前就完成了环境准备。

```python
# main.py:395-400
app = FastAPI(
    title = "Unsloth UI Backend",
    version = UNSLOTH_VERSION,
    description = "Backend API for Unsloth UI - Training and Model Management",
    lifespan = lifespan,
)
```

### 1.2 启动前环境准备

`main.py` 在创建 FastAPI 实例之前，执行了一系列关键的环境初始化操作：

**（1）Windows ROCm DLL 注入**（第 18-112 行）

针对 Windows 平台上的 AMD ROCm GPU 支持，模块级代码做了两项关键工作：
- 通过 `os.add_dll_directory()` 注册 ROCm bin 目录，使 Python 3.8+ 能找到 `amdhip64.dll` 等动态库
- 自动检测已安装的 `bitsandbytes` ROCm DLL 版本，设置 `BNB_ROCM_VERSION` 环境变量，解决版本不匹配导致的崩溃问题

**（2）CPU 线程配置**（第 121-127 行）

```python
from utils.cpu_threads import configure_cpu_threads
try:
    configure_cpu_threads()
except ValueError as exc:
    raise SystemExit(f"Error: Invalid UNSLOTH_CPU_THREADS value {_raw!r}: {exc}")
```

通过 `UNSLOTH_CPU_THREADS` 环境变量控制线程数，防止过度订阅。

**（3）Anaconda 兼容性修复**（第 132 行）

```python
import _platform_compat  # noqa: F401
```

Anaconda 修改了 `sys.version` 格式，导致 `platform._sys_version()` 解析失败。`_platform_compat` 模块在导入时预填充缓存，修复了 `structlog -> rich -> attrs -> platform` 的导入链崩溃。

**（4）Studio 根目录与 llama.cpp 路径设置**（第 137-151 行）

```python
from utils.paths.storage_roots import studio_root as _studio_root
```

确保 `UNSLOTH_STUDIO_HOME` 和 `UNSLOTH_LLAMA_CPP_PATH` 环境变量正确设置，使 `unsloth-zoo` 的导入时绑定能找到正确的路径。

**（5）安装标识符读取**（第 166-193 行）

```python
def _read_studio_install_id() -> str:
    """Per-install opaque id written by install.sh / install.ps1"""
    ...
```

读取 `$STUDIO_HOME/share/studio_install_id` 中的 64 字符十六进制令牌，用于 `/api/health` 端点的同实例鉴别，避免暴露安装路径信息。

### 1.3 应用生命周期管理

`lifespan` 异步上下文管理器（第 300-391 行）是 FastAPI 的生命周期钩子，管理启动和关闭两个阶段：

```python
@asynccontextmanager
async def lifespan(app: FastAPI):
    """Startup: detect hardware, seed default admin if needed.
    Shutdown: clean up compiled cache."""
    # 启动阶段
    clear_unsloth_compiled_cache()           # 清理旧编译缓存
    shutil.rmtree(overlay_dir, ...)          # 清理旧 .venv_overlay
    detect_hardware()                        # 硬件检测，设置 DEVICE 全局变量
    # llama.cpp 能力探测与新鲜度检查
    ...
    cleanup_orphaned_runs()                  # 清理孤立训练运行
    # 后台线程预缓存辅助 GGUF 模型
    threading.Thread(target=_precache, daemon=True).start()
    init_key_pair()                          # 初始化 RSA 密钥对
    storage.ensure_default_admin()           # 确保默认管理员存在
    yield
    # 关闭阶段
    _hw_module.DEVICE = None
    clear_unsloth_compiled_cache()
```

**启动阶段关键操作**：

| 步骤 | 功能 | 位置 |
|------|------|------|
| 清理编译缓存 | 移除上次运行遗留的 Unsloth 编译缓存 | 第 304 行 |
| 硬件检测 | 调用 `detect_hardware()` 设置全局 `DEVICE` | 第 313 行 |
| llama.cpp 探测 | 检测 MTP 支持和预编译版本新鲜度 | 第 317-347 行 |
| 清理孤立运行 | 数据库中标记为运行但实际已停止的训练 | 第 349-355 行 |
| GGUF 预缓存 | 后台线程下载辅助 GGUF 模型 | 第 361-368 行 |
| RSA 密钥初始化 | 为外部提供商 API 密钥加密准备密钥对 | 第 370-373 行 |
| 管理员初始化 | 首次运行时创建默认管理员并输出密码 | 第 375-387 行 |

**关闭阶段**：重置硬件设备状态并清理编译缓存。

### 1.4 中间件配置

`main.py` 配置了四层中间件，按注册顺序（FastAPI 中间件执行顺序为逆序注册）：

```mermaid
graph TD
    A[客户端请求] --> B[CORSMiddleware]
    B --> C[MaxBodyMiddleware]
    C --> D[SecurityHeadersMiddleware]
    D --> E[LoggingMiddleware]
    E --> F[路由处理]
```

**（1）LoggingMiddleware**（第 411 行）

```python
app.add_middleware(LoggingMiddleware)
```

结构化日志中间件，使用 `structlog` 记录请求/响应信息。通过 `LogConfig.setup_logging()` 初始化，服务名为 `unsloth-studio-backend`。

**（2）SecurityHeadersMiddleware**（第 480-504 行）

自定义安全头中间件，为每个响应添加：
- `Content-Security-Policy`：基于 `_build_csp()` 动态构建，支持内联脚本 nonce 注入
- `X-Frame-Options: DENY`（非 Colab 环境）
- `X-Content-Type-Options: nosniff`
- `Referrer-Policy: no-referrer`
- `Permissions-Policy: camera=(), microphone=(self), geolocation=()`
- `Server: unsloth-studio`（替换默认服务器标识）

CSP 策略根据环境动态调整：
- **Colab 模式**：`frame-ancestors *`，允许 `*.prod.colab.dev` 和 `*.googleusercontent.com` 的脚本和连接
- **标准模式**：`frame-ancestors 'none'`，仅允许同源和 HuggingFace 连接

**（3）MaxBodyMiddleware**（第 579-688 行）

原始 ASGI 中间件，在 ASGI 层面拦截请求体大小，防止分块上传绕过限制：

```python
app.add_middleware(
    MaxBodyMiddleware,
    max_bytes_getter = default_request_body_limit_bytes,
    protected_prefixes = _BODY_PROTECTED_PREFIXES,
    upload_passthrough_prefixes = _BODY_UPLOAD_PASSTHROUGH_PREFIXES,
    upload_passthrough_max_bytes_getter = _get_upload_passthrough_request_max_bytes,
)
```

受保护的路径前缀包括：`/v1/chat/completions`、`/api/inference`、`/api/data-recipe`、`/api/datasets` 等。上传路径（`/api/datasets/upload`、`/api/data-recipe/seed/upload-unstructured-file`）有独立的更大限制。

**（4）CORSMiddleware**（第 716-723 行）

```python
app.add_middleware(
    CORSMiddleware,
    allow_origins = _cors_origins,
    allow_origin_regex = _cors_origin_regex,
    allow_credentials = True,
    allow_methods = ["*"],
    allow_headers = ["*"],
)
```

CORS 配置根据运行模式区分：
- **API-only 模式**（Tauri 桌面应用）：仅允许 `tauri://localhost`、`http://localhost` 等特定来源
- **标准模式**：允许所有来源（`["*"]`）

### 1.5 请求生命周期

下面的时序图展示了从客户端发起请求到最终返回响应的完整生命周期，中间件按 FastAPI 逆序注册规则执行（最后注册的最先执行）：

```mermaid
sequenceDiagram
    participant Client as 客户端
    participant CORS as CORSMiddleware
    participant MaxBody as MaxBodyMiddleware
    participant Security as SecurityHeadersMiddleware
    participant Logging as LoggingMiddleware
    participant Router as 路由处理器
    participant Core as 核心模块/存储

    Client->>CORS: HTTP 请求
    CORS->>CORS: 检查 Origin 是否允许
    alt Origin 不允许
        CORS-->>Client: 403 Forbidden
    end
    CORS->>MaxBody: 传递请求
    MaxBody->>MaxBody: 累积读取请求体
    alt 请求体超限
        MaxBody-->>Client: 413 Payload Too Large
    end
    MaxBody->>Security: 传递请求
    Security->>Logging: 传递请求
    Logging->>Logging: 记录请求日志 (structlog)
    Logging->>Router: 传递至路由处理器
    Router->>Router: 认证检查 (Depends)
    Router->>Core: 调用业务逻辑
    Core-->>Router: 返回业务数据
    Router-->>Logging: 返回响应
    Logging->>Logging: 记录响应日志
    Logging-->>Security: 传递响应
    Security->>Security: 注入安全头 (CSP/X-Frame-Options 等)
    Security-->>MaxBody: 传递响应
    MaxBody-->>CORS: 传递响应
    CORS->>CORS: 注入 CORS 头
    CORS-->>Client: HTTP 响应
```

### 1.6 路由注册

所有 API 路由在 `main.py` 第 728-748 行集中注册：

```python
app.include_router(auth_router, prefix = "/api/auth", tags = ["auth"])
app.include_router(training_router, prefix = "/api/train", tags = ["training"])
app.include_router(models_router, prefix = "/api/models", tags = ["models"])
app.include_router(chat_history_router, prefix = "/api/chat", tags = ["chat"])
app.include_router(inference_router, prefix = "/api/inference", tags = ["inference"])
app.include_router(inference_studio_router, prefix = "/api/inference", tags = ["inference"])
app.include_router(inference_router, prefix = "/v1", tags = ["openai-compat"])
app.include_router(providers_router, prefix = "/api/providers", tags = ["providers"])
app.include_router(settings_router, prefix = "/api/settings", tags = ["settings"])
app.include_router(mcp_servers_router, prefix = "/api/mcp/servers", tags = ["mcp"])
app.include_router(datasets_router, prefix = "/api/datasets", tags = ["datasets"])
app.include_router(data_recipe_router, prefix = "/api/data-recipe", tags = ["data-recipe"])
app.include_router(export_router, prefix = "/api/export", tags = ["export"])
app.include_router(training_history_router, prefix = "/api/train", tags = ["training-history"])
```

值得注意的是，`inference_router` 同时挂载在 `/api/inference` 和 `/v1` 两个前缀下，后者提供 OpenAI 兼容接口，使外部工具（Open WebUI、SillyTavern 等）可以直接使用 `/v1/chat/completions` 路径。

### 1.6 健康检查与系统端点

**`/api/health`**（第 753-802 行）：分层信息返回策略
- 未认证调用者：返回 `status`、`service`、`chat_only`、`studio_root_id` 等基础信息
- 认证调用者：额外返回 `version`、`studio_version`、`device_type` 等主机指纹信息

**`/api/system`**（第 841-879 行）：需要认证，返回平台、Python 版本、GPU 信息、内存状态

**`/api/system/hardware`**（第 887-898 行）：需要认证，返回 GPU 摘要和 ML 包版本

**`/api/shutdown`**（第 817-838 行）：POST 端点，支持从 UI 优雅关闭服务器

### 1.7 前端静态文件服务

`setup_frontend()` 函数（第 1026-1076 行）负责挂载前端构建产物：

- 将 `assets/` 目录挂载为静态文件
- 根路径 `/` 和所有非 API 路径返回 `index.html`（SPA 回退）
- 路径遍历防护：检查解析后的路径是否在 `build_path` 内
- Bootstrap 凭证注入：当需要修改默认密码时，在 `index.html` 中注入 `window.__UNSLOTH_BOOTSTRAP__` 脚本
- CSP nonce 传递：通过 `x-internal-script-nonce` 内部头传递 nonce，由 `SecurityHeadersMiddleware` 合并到 CSP 中

---

## 二、API 路由体系

### 2.1 路由架构总览

下面的类图按功能分组展示了路由模块的层次结构，清晰呈现各路由的职责划分和依赖关系：

```mermaid
classDiagram
    class FastAPIApp {
        +include_router(router, prefix, tags)
    }

    class 认证路由 {
        prefix: /api/auth
        +login()
        +desktop_login()
        +refresh()
        +logout()
        +change_password()
        +api_keys_crud()
    }

    class 训练路由 {
        prefix: /api/train
        +start()
        +stop()
        +status()
        +progress_SSE()
        +metrics()
    }

    class 训练历史路由 {
        prefix: /api/train
        +list_runs()
        +get_run()
        +update_run()
        +delete_run()
    }

    class 推理路由 {
        prefix: /api/inference + /v1
        +load()
        +unload()
        +generate_stream()
        +chat_completions()
        +completions()
        +models()
    }

    class 模型路由 {
        prefix: /api/models
        +list()
        +checkpoints()
        +local()
        +gguf_variants()
        +browse_folders()
    }

    class 数据路由 {
        prefix: /api/datasets
        +check_format()
        +ai_assist_mapping()
        +upload()
        +local()
    }

    class 数据配方路由 {
        prefix: /api/data-recipe
        +jobs_crud()
        +seed_upload()
        +validate()
        +mcp_tools()
    }

    class 导出路由 {
        prefix: /api/export
        +load_checkpoint()
        +merged_model()
        +gguf()
        +lora_adapter()
    }

    class 聊天历史路由 {
        prefix: /api/chat
        +threads_crud()
        +messages_rw()
        +projects_crud()
        +export_import()
    }

    class 配置路由 {
        prefix: /api/providers + /api/settings + /api/mcp/servers
        +providers_crud()
        +test_connectivity()
        +upload_limit()
        +mcp_servers_crud()
    }

    FastAPIApp --> 认证路由 : tags=["auth"]
    FastAPIApp --> 训练路由 : tags=["training"]
    FastAPIApp --> 训练历史路由 : tags=["training-history"]
    FastAPIApp --> 推理路由 : tags=["inference","openai-compat"]
    FastAPIApp --> 模型路由 : tags=["models"]
    FastAPIApp --> 数据路由 : tags=["datasets"]
    FastAPIApp --> 数据配方路由 : tags=["data-recipe"]
    FastAPIApp --> 导出路由 : tags=["export"]
    FastAPIApp --> 聊天历史路由 : tags=["chat"]
    FastAPIApp --> 配置路由 : tags=["providers","settings","mcp"]

    训练路由 ..> 训练历史路由 : 共享 /api/train 前缀
    推理路由 ..> 模型路由 : 模型加载依赖
    导出路由 ..> 推理路由 : 卸载推理释放显存
```

```mermaid
graph LR
    subgraph "API 路由层"
        AUTH["/api/auth<br/>认证路由"]
        TRAIN["/api/train<br/>训练路由"]
        MODELS["/api/models<br/>模型路由"]
        CHAT["/api/chat<br/>聊天历史"]
        INFERENCE["/api/inference<br/>推理路由"]
        V1["/v1<br/>OpenAI兼容"]
        PROVIDERS["/api/providers<br/>提供商管理"]
        SETTINGS["/api/settings<br/>设置"]
        MCP["/api/mcp/servers<br/>MCP服务器"]
        DATASETS["/api/datasets<br/>数据集路由"]
        DATARECIPE["/api/data-recipe<br/>数据配方"]
        EXPORT["/api/export<br/>导出路由"]
        TRAINHIST["训练历史"]
    end

    subgraph "核心层"
        CORE_INF["core.inference"]
        CORE_TRAIN["core.training"]
        CORE_EXPORT["core.export"]
        CORE_DR["core.data_recipe"]
    end

    AUTH --> |"storage, hashing"| AUTH_CORE["auth 模块"]
    TRAIN --> CORE_TRAIN
    INFERENCE --> CORE_INF
    V1 --> CORE_INF
    EXPORT --> CORE_EXPORT
    DATARECIPE --> CORE_DR
    MODELS --> |"utils.models"| MODELS_CORE["模型工具"]
    CHAT --> |"storage.studio_db"| DB["SQLite 数据库"]
    TRAINHIST --> DB
```

### 2.2 认证路由 (`/api/auth`)

**文件**：`routes/auth.py`（434 行）

认证路由提供了完整的用户认证和 API 密钥管理功能：

| 端点 | 方法 | 功能 | 认证 |
|------|------|------|------|
| `/status` | GET | 获取认证初始化状态 | 无 |
| `/login` | POST | 用户名/密码登录 | 无 |
| `/desktop-login` | POST | 桌面应用本地认证 | 无 |
| `/refresh` | POST | 刷新令牌 | 无 |
| `/logout` | POST | 登出（撤销刷新令牌） | 需要 |
| `/change-password` | POST | 修改密码 | 允许待改密 |
| `/api-keys` | POST | 创建 API 密钥 | 需要 |
| `/api-keys` | GET | 列出 API 密钥 | 需要 |
| `/api-keys/{key_id}` | DELETE | 撤销 API 密钥 | 需要 |

**登录限流机制**（第 76-221 行）：

采用双层令牌桶算法：
- **每账户桶**：同一 IP + 用户名组合，60 秒窗口内最多 5 次失败
- **每 IP 聚合桶**：同一 IP 地址，60 秒窗口内最多 30 次失败
- 未知用户名折叠到 `\x00unknown-user` 桶，防止攻击者通过用户名枚举撑爆桶字典
- 桶字典上限 4096 条，溢出时修剪过期条目

```python
_LOGIN_BUCKETS: dict[tuple[str, str], deque] = {}
_LOGIN_IP_BUCKETS: dict[str, deque] = {}
_LOGIN_MAX_FAILS = 5
_LOGIN_IP_MAX_FAILS = 30
```

**桌面认证**：`/desktop-login` 端点通过本地桌面密钥交换实现 Tauri 应用的免密码认证。

### 2.3 训练路由 (`/api/train`)

**文件**：`routes/training.py`

训练路由管理模型微调的完整生命周期：

| 端点 | 方法 | 功能 |
|------|------|------|
| `/start` | POST | 启动训练任务 |
| `/stop` | POST | 停止当前训练 |
| `/status` | GET | 获取训练状态 |
| `/progress` | GET (SSE) | 训练进度实时流 |
| `/metrics` | GET | 训练指标历史 |
| `/resume-check` | POST | 检查是否可恢复训练 |

训练路由通过 `core.training.get_training_backend()` 获取训练后端实例，支持本地数据集路径验证（`_validate_local_dataset_paths`），训练进度通过 SSE（Server-Sent Events）实时推送。

### 2.4 模型路由 (`/api/models`)

**文件**：`routes/models.py`

模型管理路由提供模型发现、检查点扫描和本地模型管理：

| 端点 | 方法 | 功能 |
|------|------|------|
| `/list` | GET | 列出可用模型 |
| `/checkpoints` | GET | 扫描训练检查点 |
| `/local` | GET | 列出本地/缓存模型 |
| `/gguf-variants` | GET | 列出 GGUF 量化变体 |
| `/lora-scan` | GET | 扫描已训练的 LoRA 适配器 |
| `/browse-folders` | GET | 文件夹浏览器 |
| `/scan-folders` | GET/POST/DELETE | 自定义扫描目录管理 |
| `/vision-check` | GET | 检查是否为视觉模型 |
| `/embedding-check` | GET | 检查是否为嵌入模型 |
| `/lora-base-model` | GET | 获取 LoRA 基础模型 |
| `/defaults` | GET | 获取模型默认配置 |

模型路由集成了 `utils.models` 中的扫描工具，支持从 HuggingFace 缓存、LM Studio 目录和自定义目录发现模型。

### 2.5 推理路由 (`/api/inference` + `/v1`)

**文件**：`routes/inference.py`

推理路由是系统中最复杂的路由模块，同时提供 Studio 专用接口和 OpenAI 兼容接口：

**Studio 专用端点**（`/api/inference` 前缀）：

| 端点 | 方法 | 功能 |
|------|------|------|
| `/load` | POST | 加载模型 |
| `/unload` | POST | 卸载模型 |
| `/validate` | POST | 验证模型标识符 |
| `/status` | GET | 推理后端状态 |
| `/load-progress` | GET | GGUF 加载进度 |
| `/generate/stream` | POST | 流式生成 |
| `/cancel` | POST | 取消当前生成 |

**OpenAI 兼容端点**（`/v1` 前缀）：

| 端点 | 方法 | 功能 |
|------|------|------|
| `/v1/chat/completions` | POST | OpenAI Chat Completions API |
| `/v1/completions` | POST | OpenAI Completions API |
| `/v1/models` | GET | 列出模型 |
| `/v1/messages` | POST | Anthropic Messages API |
| `/v1/responses` | POST | OpenAI Responses API |

推理路由支持多种后端：
- **本地 GGUF**：通过 llama.cpp 的 llama-server 子进程
- **本地 Safetensors**：通过 Transformers 后端
- **外部提供商**：代理到 OpenAI、Anthropic、Mistral 等云 API

`_install_httpcore_asyncgen_silencer()` 函数（第 30-80 行）解决了 Python 3.13 上 httpx 流式代理的异步生成器 GC 警告问题。

### 2.6 数据集路由 (`/api/datasets`)

**文件**：`routes/datasets.py`

| 端点 | 方法 | 功能 |
|------|------|------|
| `/check-format` | POST | 检查数据集格式 |
| `/ai-assist-mapping` | POST | AI 辅助列映射 |
| `/upload` | POST | 上传数据集文件 |
| `/local` | GET | 列出本地数据集 |

数据集路由集成了 `utils.datasets.check_dataset_format` 进行格式检测，支持 HuggingFace 数据集和本地上传文件。

### 2.7 导出路由 (`/api/export`)

**文件**：`routes/export.py`

| 端点 | 方法 | 功能 |
|------|------|------|
| `/load-checkpoint` | POST | 加载检查点到导出后端 |
| `/status` | GET | 导出后端状态 |
| `/merged-model` | POST | 导出合并模型（FP16/4-bit） |
| `/base-model` | POST | 导出基础模型 |
| `/gguf` | POST | 导出 GGUF 格式 |
| `/lora-adapter` | POST | 导出 LoRA 适配器 |

导出路由在加载检查点前会自动卸载推理模型以释放 GPU 显存。

### 2.8 聊天历史路由 (`/api/chat`)

**文件**：`routes/chat_history.py`（513 行）

聊天历史路由基于 SQLite 数据库（`storage.studio_db`），提供完整的聊天数据持久化：

| 端点 | 方法 | 功能 |
|------|------|------|
| `/threads` | GET | 列出聊天线程 |
| `/threads` | POST | 保存线程 |
| `/threads/{id}` | GET/PATCH | 获取/更新线程 |
| `/threads` | DELETE | 批量删除线程 |
| `/projects` | GET/POST | 列出/创建项目 |
| `/projects/{id}` | GET/PATCH/DELETE | 项目 CRUD |
| `/threads/{id}/messages` | GET/PUT | 消息读写 |
| `/messages:batch` | POST | 批量获取消息 |
| `/settings` | GET/PUT | 聊天设置 |
| `/export` | GET | 导出聊天历史 |
| `/import-ledger` | GET/POST | 导入账本 |
| `/count` | GET | 线程计数 |

聊天路由支持项目（Project）概念，每个项目可关联工作空间路径和沙箱路径，用于代码执行场景。

### 2.9 提供商路由 (`/api/providers`)

**文件**：`routes/providers.py`

管理外部 LLM 提供商配置：

| 端点 | 方法 | 功能 |
|------|------|------|
| `/public-key` | GET | 获取 RSA 公钥 |
| `/registry` | GET | 可用提供商类型列表 |
| `/` | GET/POST | 列出/创建提供商配置 |
| `/{id}` | GET/PATCH/DELETE | 提供商配置 CRUD |
| `/test` | POST | 测试提供商连通性 |
| `/models` | POST | 列出提供商模型 |
| `/pricing` | GET | 价格快照 |

API 密钥通过 RSA 加密传输：前端使用公钥加密，后端使用私钥解密，密钥不落盘存储。

### 2.10 MCP 服务器路由 (`/api/mcp/servers`)

**文件**：`routes/mcp_servers.py`

管理 MCP（Model Context Protocol）服务器配置：

| 端点 | 方法 | 功能 |
|------|------|------|
| `/` | GET/POST | 列出/创建 MCP 服务器 |
| `/{id}` | GET/PATCH/DELETE | MCP 服务器 CRUD |
| `/test` | POST | 测试 MCP 服务器连通性 |
| `/tools` | POST | 列出 MCP 服务器工具 |

支持两种 MCP 服务器类型：
- **URL 类型**：远程 HTTP SSE 服务器
- **stdio 类型**：本地命令行服务器（仅 Tauri 桌面模式启用）

### 2.11 设置路由 (`/api/settings`)

**文件**：`routes/settings.py`

| 端点 | 方法 | 功能 |
|------|------|------|
| `/upload-limit` | GET | 获取上传限制 |
| `/upload-limit` | PUT | 更新上传限制 |

### 2.12 训练历史路由 (`/api/train`)

**文件**：`routes/training_history.py`

| 端点 | 方法 | 功能 |
|------|------|------|
| `/runs` | GET | 列出训练运行 |
| `/runs/{id}` | GET | 获取运行详情 |
| `/runs/{id}` | PATCH | 更新运行（显示名称） |
| `/runs/{id}` | DELETE | 删除训练运行 |

注意训练历史路由与训练路由共享 `/api/train` 前缀，通过不同的子路径区分。

### 2.13 数据配方路由 (`/api/data-recipe`)

**文件**：`routes/data_recipe/` 目录

数据配方是一个子路由包，包含四个子模块：

| 子模块 | 文件 | 功能 |
|--------|------|------|
| jobs | `jobs.py` | 任务生命周期管理（创建、状态、取消、发布） |
| seed | `seed.py` | 种子数据检查和上传 |
| validate | `validate.py` | 配方验证 |
| mcp | `mcp.py` | MCP 工具列表 |

**jobs 子模块关键端点**：

| 端点 | 方法 | 功能 |
|------|------|------|
| `/jobs` | POST | 创建数据配方任务 |
| `/jobs/{id}` | GET | 获取任务状态 |
| `/jobs/{id}/cancel` | POST | 取消任务 |
| `/jobs/{id}/publish` | POST | 发布到 HuggingFace |
| `/jobs/{id}/preview` | GET (SSE) | 实时预览流 |

**seed 子模块**：支持本地上传（CSV/JSON/JSONL）和非结构化文件上传（PDF/DOCX/TXT/MD），后者使用 `data_designer_unstructured_seed` 包进行分块处理。

---

## 三、Pydantic 模型体系

### 3.1 模型目录结构

下面的类图展示了关键 Pydantic 模型之间的继承与组合关系，涵盖认证、推理、导出三大核心领域：

```mermaid
classDiagram
    class BaseModel {
        <<Pydantic Base>>
    }

    class AuthLoginRequest {
        +username: str
        +password: str
    }

    class AuthStatusResponse {
        +initialized: bool
        +default_username: str
        +requires_password_change: bool
    }

    class ChangePasswordRequest {
        +current_password: str
        +new_password: str
    }

    class Token {
        +access_token: str
        +refresh_token: str
        +token_type: str
        +must_change_password: bool
    }

    class ExportCommonOptions {
        +save_directory: str
        +push_to_hub: bool
        +repo_id: Optional~str~
        +hf_token: Optional~str~
        +private: bool
    }

    class ExportMergedModelRequest {
        +format_type: Literal
    }

    class ExportGGUFRequest {
        +save_directory: str
        +quantization_method: str
        +push_to_hub: bool
    }

    class LoadRequest {
        +model: str
        +gguf_variant: Optional~str~
        +use_4bit: bool
        +gpu_selector: Optional~list~
    }

    class ChatCompletionRequest {
        +model: str
        +messages: list~ChatMessage~
        +top_k: int
        +min_p: float
        +enable_thinking: Optional~bool~
        +provider_id: Optional~str~
        +encrypted_api_key: Optional~str~
    }

    class ChatMessage {
        +role: str
        +content: Optional~str~
        +tool_calls: Optional~list~
    }

    class ContentPart {
        <<Discriminated Union>>
        +type: text | image_url | input_document | reasoning
    }

    class ResponsesRequest {
        +model: str
        +input: list~ResponsesInputItem~
    }

    class AnthropicMessagesRequest {
        +model: str
        +messages: list~AnthropicMessage~
        +system: Optional~str~
    }

    BaseModel <|-- AuthLoginRequest
    BaseModel <|-- AuthStatusResponse
    BaseModel <|-- ChangePasswordRequest
    BaseModel <|-- Token
    BaseModel <|-- ExportCommonOptions
    BaseModel <|-- ExportGGUFRequest
    BaseModel <|-- LoadRequest
    BaseModel <|-- ChatCompletionRequest
    BaseModel <|-- ResponsesRequest
    BaseModel <|-- AnthropicMessagesRequest

    ExportCommonOptions <|-- ExportMergedModelRequest : 继承

    ChatCompletionRequest *-- ChatMessage : 包含
    ChatMessage *-- ContentPart : 包含
    ResponsesRequest *-- ResponsesInputItem : 包含
    AnthropicMessagesRequest *-- AnthropicMessage : 包含
```

```
models/
├── __init__.py          # 统一导出
├── auth.py              # 认证相关模型
├── users.py             # 用户/令牌模型
├── training.py          # 训练请求/响应模型
├── models.py            # 模型管理模型
├── inference.py         # 推理请求/响应模型（最大，1500+行）
├── datasets.py          # 数据集模型
├── export.py            # 导出模型
├── responses.py         # 通用响应模型
├── providers.py         # 提供商模型
├── mcp_servers.py       # MCP 服务器模型
└── data_recipe.py       # 数据配方模型
```

### 3.2 认证模型 (`models/auth.py`)

```python
class AuthLoginRequest(BaseModel):
    username: str
    password: str

class AuthStatusResponse(BaseModel):
    initialized: bool
    default_username: str
    requires_password_change: bool

class ChangePasswordRequest(BaseModel):
    current_password: str
    new_password: str

class Token(BaseModel):  # models/users.py
    access_token: str
    refresh_token: str
    token_type: str        # 始终为 "bearer"
    must_change_password: bool
```

### 3.3 推理模型 (`models/inference.py`)

这是最复杂的模型文件（1500+ 行），定义了三套 API 兼容的请求/响应模型：

**（1）Studio 原生模型**

- `LoadRequest`：模型加载请求，支持 GGUF 变体选择、4-bit 量化、推测解码配置、GPU 选择等
- `UnloadRequest`：模型卸载请求
- `ValidateModelRequest/Response`：模型标识符验证
- `GenerateRequest`：文本生成请求（旧版）
- `LoadResponse`：加载响应，包含模型能力信息（视觉、音频、推理、工具调用等）
- `InferenceStatusResponse`：推理后端状态，包含活跃模型信息、llama.cpp 版本状态等

**（2）OpenAI Chat Completions 兼容模型**

- `ChatCompletionRequest`：兼容 OpenAI `/v1/chat/completions`，扩展了 Unsloth 特有字段（`top_k`、`min_p`、`repetition_penalty`、`enable_thinking`、`reasoning_effort` 等）
- `ChatMessage`：支持多模态内容（文本、图像、文档、推理块等）
- `ContentPart`：使用 Pydantic 判别器联合类型，支持 `text`、`image_url`、`input_document`、`reasoning`、`image_generation_call`、`compaction` 六种内容类型

`ChatCompletionRequest` 的关键扩展字段：

```python
# Unsloth 扩展字段（x-unsloth 前缀）
top_k: int = 20                           # Top-k 采样
min_p: float = 0.01                       # Min-p 采样
enable_thinking: Optional[bool]           # 思考/推理模式
reasoning_effort: Optional[Literal[...]]  # 推理努力级别
enable_tools: Optional[bool]              # 工具调用
mcp_enabled: Optional[bool]               # MCP 工具
provider_id: Optional[str]                # 外部提供商路由
encrypted_api_key: Optional[str]          # RSA 加密 API 密钥
compaction_threshold: Optional[int]       # 上下文压缩阈值
```

`ChatCompletionRequest` 包含一个复杂的 `model_validator`（第 833-898 行），自动解析缺失的 `tool_call_id`：通过回溯前一个 assistant 消息的 `tool_calls`，按函数名匹配或顺序分配 ID，无法匹配时生成随机 ID。

**（3）OpenAI Responses API 兼容模型**

- `ResponsesRequest`：兼容 OpenAI `/v1/responses` 端点
- `ResponsesInputItem`：使用判别器联合类型，支持 `message`、`function_call`、`function_call_output`、`unknown` 四种输入项
- `ResponsesResponse`：响应模型，包含输出项列表

**（4）Anthropic Messages API 兼容模型**

- `AnthropicMessagesRequest`：兼容 Anthropic `/v1/messages` 端点
- `AnthropicMessage`：支持文本、图像、工具使用和工具结果内容块
- `AnthropicMessagesResponse`：响应模型

`AnthropicMessagesRequest` 包含一个 `model_validator`（第 1458-1487 行），自动将 `messages` 中的 `system` 角色消息提取到顶层 `system` 字段，符合 Anthropic API 的要求。

### 3.4 导出模型 (`models/export.py`)

```python
class ExportCommonOptions(BaseModel):
    save_directory: str          # 带路径遍历防护验证
    push_to_hub: bool = False
    repo_id: Optional[str]
    hf_token: Optional[str]
    private: bool = False

class ExportMergedModelRequest(ExportCommonOptions):
    format_type: Literal["16-bit (FP16)", "4-bit (FP4)"]

class ExportGGUFRequest(BaseModel):
    save_directory: str
    quantization_method: str = "Q4_K_M"
    push_to_hub: bool = False
```

`_validate_save_directory` 函数（第 14-35 行）实现了严格的安全验证：拒绝绝对路径、`..` 路径段、空字节、控制字符和超长路径。

### 3.5 数据集模型 (`models/datasets.py`)

```python
class CheckFormatRequest(BaseModel):
    dataset_name: str
    is_vlm: bool = False
    hf_token: Optional[str]
    subset: Optional[str]
    train_split: Optional[str] = "train"

    @model_validator(mode="before")
    def _compat_split(cls, values):
        """Accept legacy 'split' field as alias for 'train_split'."""
        ...
```

`AiAssistMappingRequest/Response` 支持 LLM 辅助的列分类和转换建议。

### 3.6 模型管理模型 (`models/models.py`)

定义了模型发现和检查点管理的完整模型体系：

- `ModelDetails`：模型详细信息，包含类型标志（`is_vision`、`is_lora`、`is_gguf`、`is_mlx`、`is_audio`）
- `CheckpointListResponse`：检查点列表，支持训练运行分组
- `GgufVariantsResponse`：GGUF 量化变体列表
- `LocalModelListResponse`：本地模型发现结果
- `BrowseFoldersResponse`：文件夹浏览器响应，包含模型提示和截断标志

---

## 四、启动与运行

### 4.1 run.py 启动流程

**文件**：`run.py`（1005 行）

`run_server()` 函数（第 693-909 行）是服务器启动的核心入口。下面的流程图展示了从调用 `run_server()` 到服务器就绪的完整启动流程：

```mermaid
flowchart TD
    START([run_server 被调用]) --> ENV[设置环境变量<br/>UNSLOTH_API_ONLY 等]
    ENV --> NEST[应用 nest_asyncio<br/>允许嵌套事件循环]
    NEST --> MKDIR[确保必要目录存在<br/>studio_root/share 等]
    MKDIR --> PORT_CHECK{端口是否可用?}
    PORT_CHECK -->|可用| RESOLVE
    PORT_CHECK -->|被占用| FIND_PORT[自动递增查找空闲端口<br/>_find_free_port]
    FIND_PORT --> WILDCARD{通配符绑定<br/>0.0.0.0?}
    WILDCARD -->|是| CHECK_LOCAL[额外检查 localhost<br/>是否被占用]
    WILDCARD -->|否| RESOLVE
    CHECK_LOCAL --> RESOLVE
    RESOLVE[解析前端构建路径<br/>_resolve_frontend_path] --> SETUP_FE[挂载前端静态文件<br/>setup_frontend]
    SETUP_FE --> EXT_IP[解析外部 IP 地址]
    EXT_IP --> UVICORN_LOG[安装 uvicorn 日志重写<br/>替换默认格式化器]
    UVICORN_LOG --> CREATE_SERVER[创建 _ReadyServer<br/>继承 uvicorn.Server]
    CREATE_SERVER --> EXPOSE_SHUTDOWN[暴露 shutdown 回调<br/>供 /api/shutdown 调用]
    EXPOSE_SHUTDOWN --> DAEMON_START[在守护线程中<br/>启动 Uvicorn]
    DAEMON_START --> WAIT_READY[等待 ready_event<br/>服务器就绪信号]
    WAIT_READY --> PID_FILE[写入 PID 文件<br/>studio_server.pid]
    PID_FILE --> BANNER[输出启动横幅<br/>本地/网络访问 URL]
    BANNER --> DONE([返回 app 实例])

    subgraph 信号处理
        SIGINT[注册 SIGINT 处理器]
        SIGTERM[注册 SIGTERM 处理器]
        SIGBREAK[注册 SIGBREAK 处理器<br/>仅 Windows]
    end

    EXPOSE_SHUTDOWN --> SIGINT & SIGTERM & SIGBREAK

    SIGINT & SIGTERM & SIGBREAK --> GRACEFUL[_graceful_shutdown<br/>按序关闭子进程]
    GRACEFUL --> CLOSE_ORDER[关闭顺序:<br/>uvicorn → 推理 → 导出 → 训练 → llama-server]
```

`run_server()` 函数（第 693-909 行）是服务器启动的核心入口：

```mermaid
sequenceDiagram
    participant CLI as CLI/直接调用
    participant Run as run_server()
    participant Uvicorn as _ReadyServer
    participant Main as main.py app
    participant Frontend as 前端静态文件

    CLI->>Run: 调用 run_server(host, port, ...)
    Run->>Run: 设置环境变量 (UNSLOTH_API_ONLY)
    Run->>Run: 应用 nest_asyncio
    Run->>Run: 确保目录存在
    Run->>Run: 检查端口可用性
    Run->>Run: 解析前端路径
    Run->>Main: setup_frontend(app, chosen)
    Run->>Run: 解析外部 IP
    Run->>Run: 安装 uvicorn 日志重写
    Run->>Uvicorn: 创建 _ReadyServer
    Run->>Run: 暴露 shutdown 回调
    Run->>Uvicorn: 在守护线程中启动
    Run->>Run: 等待 ready_event
    Run->>Run: 写入 PID 文件
    Run->>Run: 输出启动横幅
    Run-->>CLI: 返回 app 实例
```

**关键启动步骤**：

1. **端口管理**：`_is_port_free()` 检查端口可用性，`_find_free_port()` 自动递增查找空闲端口。对于通配符绑定（`0.0.0.0`），额外检查 localhost 是否被占用。

2. **前端路径解析**：`_resolve_frontend_path()` 按优先级尝试多个前端构建路径，包括默认路径和安装器 venv 中的路径。

3. **Uvicorn 自定义**：`_ReadyServer` 继承 `uvicorn.Server`，在启动完成后设置 `ready_event`，使主线程能等待服务器就绪。

4. **Colab 代理头**：在 Colab 环境中启用 `proxy_headers` 和 `forwarded_allow_ips="*"`，信任 Colab 反向代理的 `X-Forwarded-*` 头。

5. **优雅关闭**：`_graceful_shutdown()` 按顺序关闭 uvicorn 服务器、推理子进程、导出子进程、训练子进程和 llama-server 子进程。

6. **信号处理**：注册 `SIGINT`、`SIGTERM` 和 `SIGBREAK`（Windows）信号处理器，确保子进程在 Ctrl+C 时被正确清理。

### 4.2 启动横幅 (`startup_banner.py`)

**文件**：`startup_banner.py`（194 行）

`print_studio_access_banner()` 函数生成格式化的终端输出，包含：
- 本地访问 URL（`http://127.0.0.1:port`）
- 网络访问 URL（绑定 `0.0.0.0` 时）
- API 和健康检查端点
- 停止提示（macOS 特别提示 Control+C 而非 Command+C）
- ANSI 颜色支持检测

### 4.3 Colab 环境适配 (`colab.py`)

**文件**：`colab.py`（267 行）

Colab 适配层提供了在 Google Colab 笔记本中运行 Studio 的完整支持：

**`start()` 函数**（第 178-263 行）：
1. 快速路径：如果 Studio 已在运行，直接重新显示链接和 iframe
2. 启动服务器：调用 `run_server(host="0.0.0.0")`
3. 健康检查轮询：最多 40 次（20 秒）确认服务器就绪
4. 嵌入 iframe：通过 `_show_and_embed()` 在笔记本中渲染带品牌标题栏的 iframe
5. 保持内核活跃：通过 `time.sleep(300)` 循环防止 Colab 回收内核

**`get_colab_url()` 函数**（第 26-58 行）：
- 调用 `google.colab.output.eval_js()` 获取 Colab 代理 URL
- 最多重试 3 次，验证返回的 URL 是有效的 HTTPS Colab URL
- 失败时回退到 `http://localhost:{port}`

### 4.4 平台兼容 (`_platform_compat.py`)

**文件**：`_platform_compat.py`（59 行）

解决 Anaconda/conda-forge Python 构建中 `sys.version` 格式不兼容的问题。Anaconda 在版本字符串中插入管道符分隔的分发元数据（如 `3.12.4 | packaged by Anaconda, Inc. |`），导致 `platform._sys_version()` 的硬编码正则解析失败。

`_seed_sys_version_cache()` 函数通过以下步骤修复：
1. 剥离 `|...|` 段
2. 处理连续的括号组
3. 通过标准解析器解析清理后的字符串
4. 将结果写入 `platform._sys_version_cache`，使后续调用跳过解析

---

## 五、API 设计模式

### 5.1 RESTful 设计

Unsloth Studio 后端遵循 RESTful 设计原则：

- **资源导向 URL**：`/api/models`、`/api/datasets`、`/api/chat/threads` 等
- **标准 HTTP 方法**：GET 查询、POST 创建、PATCH 部分更新、DELETE 删除
- **嵌套资源**：`/threads/{id}/messages`、`/projects/{id}` 等
- **查询参数过滤**：`?include_archived=true`、`?limit=50&offset=0`

特殊设计决策：
- 聊天消息使用 PUT（而非 POST）进行 upsert，因为消息 ID 由客户端生成
- `/v1/chat/completions` 等端点遵循 OpenAI API 规范，而非 REST 惯例
- `/api/train` 前缀下同时挂载训练路由和训练历史路由，通过子路径区分

### 5.2 认证集成

所有需要认证的端点使用 FastAPI 的 `Depends(get_current_subject)` 依赖注入：

```python
@router.get("/runs", response_model = TrainingRunListResponse)
async def list_training_runs(
    limit: int = Query(50, ge = 1, le = 200),
    current_subject: str = Depends(get_current_subject),  # 认证依赖
):
```

认证支持三种方式：
1. **JWT 访问令牌**：`Authorization: Bearer <token>`
2. **API 密钥**：`Authorization: Bearer usk_<key>`，通过 `storage.verify_api_key()` 验证
3. **桌面令牌**：Tauri 应用通过本地密钥交换获取

特殊认证变体 `get_current_subject_allow_password_change` 允许需要修改密码的用户访问有限端点（登出、改密）。

### 5.3 错误处理模式

后端采用统一的错误处理模式：

```python
from utils.utils import safe_error_detail, log_and_http_error

try:
    ...
except SomeError as exc:
    raise log_and_http_error(
        exc,
        400,
        safe_error_detail(exc, fallback="操作失败"),
        event = "module.error_event",
        log = logger,
    ) from exc
```

- `safe_error_detail()`：提取安全的错误详情，避免泄露内部信息
- `log_and_http_error()`：记录结构化日志并抛出 HTTPException
- `safe_curated_detail()`：更严格的错误信息过滤

### 5.4 流式响应模式

训练进度和推理生成使用 SSE（Server-Sent Events）实现实时流式传输：

```python
from fastapi.responses import StreamingResponse

@router.get("/progress")
async def training_progress(...):
    async def event_stream():
        while True:
            yield f"data: {json.dumps(progress)}\n\n"
            await asyncio.sleep(0.5)
    return StreamingResponse(event_stream(), media_type = "text/event-stream")
```

推理路由的 OpenAI 兼容端点也使用 SSE 流式响应，同时代理外部提供商的流式输出。

### 5.5 请求体大小限制

`MaxBodyMiddleware` 在 ASGI 层实现请求体大小限制，关键设计：

- **原始 ASGI 实现**：不依赖 Starlette/FastAPI 的请求解析，直接在 ASGI 层拦截
- **分块上传防护**：累积读取请求体块，超过限制立即返回 413
- **路径区分**：不同路径有不同的限制，上传端点有更大的配额
- **Content-Length 预检**：对于上传路径，要求必须提供 Content-Length 头

### 5.6 安全设计

**CSP 策略**：动态构建，支持 nonce 注入和 Colab 环境适配

**路径遍历防护**：
- 导出模型验证 `save_directory` 不包含 `..` 和绝对路径
- 前端文件服务检查解析路径在 `build_path` 内

**API 密钥安全**：
- 前端使用 RSA 公钥加密 API 密钥
- 后端使用私钥解密，密钥不落盘
- 数据库仅存储密钥前缀（`usk_****`）

**登录限流**：双层令牌桶防止暴力破解

**X-Forwarded-For 处理**：默认不信任，需显式设置 `UNSLOTH_STUDIO_TRUST_FORWARDED`

### 5.7 核心模块延迟加载

`core/__init__.py` 使用 `__getattr__` 实现延迟导入：

```python
def __getattr__(name):
    if name in ("InferenceBackend", "get_inference_backend"):
        from .inference import InferenceBackend, get_inference_backend
        globals()["InferenceBackend"] = InferenceBackend
        ...
        return globals()[name]
```

这种模式确保训练子进程可以在版本激活代码运行之前导入 `core.training.worker`，而不会拉入 `unsloth`、`transformers`、`torch` 等重型 ML 依赖。

### 5.8 工具修复 (`core/tool_healing.py`)

`tool_healing.py` 提供了模型输出中工具调用的 XML 解析和修复功能：

- 解析两种格式的工具调用：`<tool_call={"name":"...","arguments":{}}>` 和 `<function=name><parameter=key>value</parameter></function>`
- 闭合标签可选（模型经常省略）
- 支持带连字符的工具名和参数名（如 `mcp__srv__list-issues`）
- 从 `llama_cpp.py` 中提取为独立模块，供外部推理服务器复用

---

## 六、架构总结

```mermaid
graph TB
    subgraph "客户端层"
        BROWSER["浏览器 SPA"]
        TAURI["Tauri 桌面"]
        COLAB["Colab 笔记本"]
        OPENAI_CLIENT["OpenAI 兼容客户端"]
    end

    subgraph "中间件层"
        CORS["CORS"]
        MAXBODY["MaxBody"]
        SECURITY["SecurityHeaders"]
        LOGGING["Logging"]
    end

    subgraph "路由层"
        AUTH_R["/api/auth"]
        TRAIN_R["/api/train"]
        MODELS_R["/api/models"]
        INFERENCE_R["/api/inference + /v1"]
        CHAT_R["/api/chat"]
        EXPORT_R["/api/export"]
        DATASETS_R["/api/datasets"]
        DATARECIPE_R["/api/data-recipe"]
        PROVIDERS_R["/api/providers"]
        MCP_R["/api/mcp/servers"]
        SETTINGS_R["/api/settings"]
    end

    subgraph "核心层"
        CORE_INF["core.inference<br/>llama.cpp / Transformers / 外部提供商"]
        CORE_TRAIN["core.training<br/>子进程训练后端"]
        CORE_EXPORT["core.export<br/>子进程导出后端"]
        CORE_DR["core.data_recipe<br/>数据配方引擎"]
    end

    subgraph "存储层"
        SQLITE["SQLite<br/>studio_db"]
        HF_CACHE["HuggingFace 缓存"]
        LOCAL_FS["本地文件系统"]
    end

    BROWSER --> CORS
    TAURI --> CORS
    COLAB --> CORS
    OPENAI_CLIENT --> CORS

    CORS --> MAXBODY --> SECURITY --> LOGGING

    LOGGING --> AUTH_R & TRAIN_R & MODELS_R & INFERENCE_R & CHAT_R & EXPORT_R & DATASETS_R & DATARECIPE_R & PROVIDERS_R & MCP_R & SETTINGS_R

    AUTH_R --> SQLITE
    TRAIN_R --> CORE_TRAIN
    INFERENCE_R --> CORE_INF
    EXPORT_R --> CORE_EXPORT
    DATARECIPE_R --> CORE_DR
    CHAT_R --> SQLITE
    MODELS_R --> HF_CACHE & LOCAL_FS
    PROVIDERS_R --> CORE_INF
    MCP_R --> CORE_INF

    CORE_INF --> LOCAL_FS & HF_CACHE
    CORE_TRAIN --> LOCAL_FS & HF_CACHE
    CORE_EXPORT --> LOCAL_FS
    CORE_DR --> LOCAL_FS
```

Unsloth Studio 后端采用典型的分层架构：**客户端 → 中间件 → 路由 → 核心 → 存储**。其设计亮点包括：

1. **多协议兼容**：同时支持 Studio 原生 API、OpenAI Chat Completions、OpenAI Responses 和 Anthropic Messages 四种推理协议
2. **子进程隔离**：训练、导出、推理后端运行在独立子进程中，避免 GPU 内存冲突和版本依赖冲突
3. **安全纵深防御**：CSP + CORS + 请求体限制 + 路径遍历防护 + RSA 密钥加密 + 登录限流
4. **环境自适应**：自动适配 Windows/macOS/Linux、NVIDIA/AMD/Apple Silicon、本地/Colab/Tauri 等多种运行环境
5. **延迟加载**：核心模块通过 `__getattr__` 实现延迟导入，避免重型依赖的提前加载
