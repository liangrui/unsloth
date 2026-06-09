# Unsloth Studio 后端——认证与基础设施深度分析

> 本文档为 Unsloth Studio 后端第五份分析文档，聚焦认证系统、存储层、状态管理、日志系统、硬件检测、路径管理及通用工具函数。所有代码引用均标注文件路径与行号。

---

## 目录

1. [认证系统](#1-认证系统)
2. [存储层](#2-存储层)
3. [状态管理](#3-状态管理)
4. [日志系统](#4-日志系统)
5. [硬件检测](#5-硬件检测)
6. [路径管理](#6-路径管理)
7. [通用工具函数](#7-通用工具函数)

---

## 1. 认证系统

认证系统由三个核心模块组成：`auth/authentication.py`（JWT 令牌）、`auth/hashing.py`（密码哈希）、`auth/storage.py`（认证数据存储），通过 `auth/__init__.py` 统一导出。

### 1.1 JWT 令牌生成与验证

**文件**: `backend/auth/authentication.py`

系统采用双令牌机制：**Access Token**（JWT）和 **Refresh Token**（不透明随机令牌）。

#### 核心常量

```python
ALGORITHM = "HS256"                          # 行22: JWT签名算法
ACCESS_TOKEN_EXPIRE_MINUTES = 60              # 行23: Access Token有效期60分钟
REFRESH_TOKEN_EXPIRE_DAYS = 7                 # 行24: Refresh Token有效期7天
```

#### Access Token 创建

`create_access_token()` 函数（行52-74）负责生成 JWT：

- 载荷包含 `sub`（用户名）、`exp`（过期时间）、可选 `desktop` 标记
- 签名密钥从 SQLite 数据库按用户获取（`_get_secret_for_subject()`，行29-36）
- 密钥持久化于数据库，因此令牌在服务重启后仍然有效

```python
def create_access_token(subject, expires_delta=None, *, desktop=False):
    to_encode = {"sub": subject}
    if desktop:
        to_encode["desktop"] = True
    expire = datetime.now(timezone.utc) + (expires_delta or timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES))
    to_encode.update({"exp": expire})
    return jwt.encode(to_encode, _get_secret_for_subject(subject), algorithm=ALGORITHM)
```

#### Refresh Token 创建

`create_refresh_token()` 函数（行99-108）生成不透明令牌：

- 使用 `secrets.token_urlsafe(48)` 生成 384 位熵的随机字符串
- 令牌哈希后存入 SQLite，原始令牌仅返回一次
- 携带 `is_desktop` 标记区分桌面端令牌

#### 令牌刷新流程

`refresh_access_token()` 函数（行111-126）验证 Refresh Token 后签发新 Access Token，Refresh Token 本身不被消费（直到过期前持续有效）。

#### 请求认证依赖

`_get_current_subject()` 函数（行156-214）是 FastAPI 的核心认证依赖，支持两条认证路径：

1. **API Key 路径**（行171-178）：令牌以 `sk-unsloth-` 前缀开头时走 API Key 验证
2. **JWT 路径**（行180-214）：先无签名解码获取 `sub`，再从数据库加载密钥验证签名

关键安全逻辑：
- 密码必须修改检查（`must_change_password`，行204-208）：非桌面端用户若未修改初始密码则返回 403
- 桌面端令牌豁免密码修改要求（行204）

### 1.2 密码哈希

**文件**: `backend/auth/hashing.py`

使用 PBKDF2-HMAC-SHA256 算法，100,000 次迭代：

- `hash_password()`（行14-28）：生成随机 16 字节盐值，返回 `(salt, hex_hash)` 元组
- `verify_password()`（行31-43）：使用 `hmac.compare_digest()` 进行常量时间比较，防止时序攻击

### 1.3 认证数据存储

**文件**: `backend/auth/storage.py`

认证数据存储于 SQLite 数据库，路径由 `auth_db_path()` 决定（`studio_root/auth/auth.db`）。

#### 数据库表结构

`get_connection()` 函数（行110-174）创建四张核心表：

| 表名 | 用途 | 关键字段 |
|------|------|---------|
| `auth_user` | 用户凭证 | username, password_salt, password_hash, jwt_secret, must_change_password |
| `refresh_tokens` | 刷新令牌 | token_hash, username, expires_at, is_desktop |
| `api_keys` | API 密钥 | key_prefix, key_hash, name, created_at, last_used_at, expires_at, is_active, is_internal |
| `app_secrets` | 应用密钥 | key, value |

#### Bootstrap 密码机制

`generate_bootstrap_password()` 函数（行28-63）实现首次启动引导：

1. 检查进程内缓存 → 磁盘文件 → 首次启动生成
2. 使用 `diceware` 生成 4 词助记密码
3. 密码明文写入 `.bootstrap_password` 文件（权限 0600），确保重启后一致
4. `clear_bootstrap_password()`（行82-88）在用户修改密码后删除明文文件

#### 默认管理员初始化

`ensure_default_admin()` 函数（行402-422）在首次启动时：

- 创建 `unsloth` 默认管理员
- 使用 diceware 生成的引导密码
- 设置 `must_change_password = True`
- 生成 `secrets.token_urlsafe(64)` 作为 JWT 签名密钥

#### 密码更新与密钥轮换

`update_password()` 函数（行425-447）执行三重安全操作：

1. 重新哈希密码
2. **轮换 JWT 密钥**（`secrets.token_urlsafe(64)`），使旧令牌失效
3. 清除 bootstrap 密码和桌面端密钥

#### API Key 管理

API Key 采用 `sk-unsloth-` 前缀（行619），通过 PBKDF2 哈希存储：

- `create_api_key()`（行622-663）：生成 `secrets.token_hex(16)` 随机部分，PBKDF2 哈希后存储
- `validate_api_key()`（行730-757）：验证时更新 `last_used_at`
- `revoke_api_key()`（行698-709）：软删除（`is_active = 0`）
- `revoke_internal_api_key()`（行712-727）：工作流内部密钥无需用户名即可撤销
- 内部密钥（`is_internal = True`）默认不在用户界面显示

#### 桌面端认证

`create_desktop_secret()` / `validate_desktop_secret()`（行556-599）实现桌面端专用认证：

- 生成 `desktop-` 前缀的密钥
- 哈希后存储于 `app_secrets` 表
- 验证时返回默认管理员用户名

### 1.4 JWT 双令牌认证流程

下图展示了 JWT 双令牌认证的完整生命周期：用户登录后同时获得 Access Token 和 Refresh Token，Access Token 过期后通过 Refresh Token 自动续签，Refresh Token 过期则要求重新登录。

```mermaid
flowchart TD
    A[用户登录<br/>POST /api/auth/login] --> B{验证密码<br/>verify_password}
    B -->|失败| C[返回 401 Unauthorized]
    B -->|成功| D[生成 Access Token<br/>JWT, 有效期60分钟]
    D --> E[生成 Refresh Token<br/>随机令牌, 有效期7天]
    E --> F[返回双令牌给客户端]
    F --> G{Access Token<br/>是否过期?}
    G -->|未过期| H[正常访问 API]
    G -->|已过期| I{Refresh Token<br/>是否有效?}
    I -->|有效| J[签发新 Access Token<br/>refresh_access_token]
    J --> G
    I -->|无效/过期| K[要求重新登录<br/>返回 401]
    K --> A
```

### 1.5 认证流程图

```mermaid
sequenceDiagram
    participant C as 客户端
    participant A as authentication.py
    participant S as storage.py
    participant H as hashing.py
    participant DB as SQLite (auth.db)

    Note over C,DB: 首次启动初始化
    A->>S: ensure_default_admin()
    S->>S: generate_bootstrap_password() [diceware 4词]
    S->>H: hash_password(bootstrap_pw)
    H-->>S: (salt, pwd_hash)
    S->>DB: INSERT auth_user (unsloth, salt, hash, jwt_secret, must_change=1)

    Note over C,DB: 登录流程
    C->>A: POST /api/auth/login {username, password}
    A->>S: get_user_and_secret(username)
    S->>DB: SELECT salt, hash, jwt_secret, must_change FROM auth_user
    S-->>A: (salt, hash, jwt_secret, must_change)
    A->>H: verify_password(password, salt, hash)
    H-->>A: True/False
    A->>A: create_access_token(username, desktop=is_desktop)
    A->>A: create_refresh_token(username, desktop=is_desktop)
    A->>S: save_refresh_token(token_hash, username, expires_at)
    A-->>C: {access_token, refresh_token}

    Note over C,DB: 令牌刷新
    C->>A: POST /api/auth/refresh {refresh_token}
    A->>S: verify_refresh_token(token)
    S->>DB: SELECT username, is_desktop FROM refresh_tokens WHERE hash=?
    S-->>A: (username, is_desktop)
    A->>A: create_access_token(username, desktop=is_desktop)
    A-->>C: {access_token}

    Note over C,DB: API Key 认证
    C->>A: 请求携带 Authorization: Bearer sk-unsloth-xxx
    A->>S: validate_api_key(raw_key)
    S->>DB: SELECT username FROM api_keys WHERE key_hash=? AND is_active=1
    S-->>A: username
```

---

## 2. 存储层

存储层由三个数据库模块组成，共享 `studio.db` 文件，均采用 WAL 模式和线程安全的 Schema 初始化。

### 2.1 Studio 数据库

**文件**: `backend/storage/studio_db.py`

这是最核心的数据库模块，管理训练运行、聊天、设置等全部业务数据。

#### 数据库表结构

`_ensure_schema()` 函数（行132-306）创建以下表：

| 表名 | 用途 |
|------|------|
| `training_runs` | 训练运行记录（状态、模型、数据集、损失曲线等） |
| `training_metrics` | 训练指标（步数、损失、学习率、梯度范数等） |
| `scan_folders` | 自定义模型扫描目录 |
| `chat_projects` | 聊天项目（含工作空间路径） |
| `chat_threads` | 聊天线程（含模型类型、项目关联） |
| `chat_messages` | 聊天消息（树状结构，支持 parent_id） |
| `chat_settings` | 聊天设置（JSON 值，支持深度合并） |
| `app_settings` | 应用设置 |
| `chat_settings_quarantine` | 损坏设置隔离区 |
| `chat_legacy_imports` | 旧版 Dexie 导入账本 |

#### 数据库表关系图

下图展示了 Studio 数据库核心表之间的关联关系：训练运行与指标的一对多关系，聊天项目、线程与消息的层级结构，以及项目与设置的绑定。

```mermaid
erDiagram
    training_runs ||--o{ training_metrics : "包含指标"
    chat_projects ||--o{ chat_threads : "包含线程"
    chat_threads ||--o{ chat_messages : "包含消息"
    chat_projects ||--|| chat_settings : "配置"

    training_runs {
        int id PK
        string status
        string model_name
        string dataset_name
        string loss_curve
    }
    training_metrics {
        int id PK
        int run_id FK
        int step
        float loss
        float learning_rate
        float grad_norm
    }
    chat_projects {
        int id PK
        string name
        string workspace_path
    }
    chat_threads {
        int id PK
        int project_id FK
        string model_type
    }
    chat_messages {
        string id PK
        string thread_id FK
        string parent_id
        string role
        string content
    }
    chat_settings {
        int id PK
        int project_id FK
        string key
        string value_json
    }
    app_settings {
        string key PK
        string value
    }
    scan_folders {
        int id PK
        string path
    }
```

#### 连接管理

`get_connection()` 函数（行309-327）采用双重检查锁定模式：

```python
def get_connection():
    global _schema_ready
    conn = sqlite3.connect(str(db_path))
    conn.row_factory = sqlite3.Row
    conn.execute("PRAGMA foreign_keys=ON")
    if not _schema_ready:
        with _schema_lock:
            if not _schema_ready:
                _ensure_schema(conn)
                _schema_ready = True
    return conn
```

- WAL 模式确保并发读写安全
- `PRAGMA foreign_keys=ON` 启用级联删除
- Schema 初始化仅执行一次（`_schema_ready` + `_schema_lock`）

#### 训练运行管理

- `create_run()`（行330-349）：创建训练运行记录
- `update_run_progress()`（行364-376）：每步指标刷新时更新进度
- `finish_run()`（行379-414）：完成训练，记录最终状态和损失曲线
- `insert_metrics_batch()`（行417-453）：批量插入指标，使用 `ON CONFLICT DO UPDATE` 实现 upsert
- `cleanup_orphaned_runs()`（行660-676）：启动时将残留 `running` 状态标记为 `error`

#### 聊天数据管理

聊天系统采用树状消息结构：

- `upsert_chat_message()`（行1170-1214）：单条消息 upsert，带线程冲突检测
- `sync_chat_messages()`（行1217-1270）：批量同步消息，支持 `prune_missing` 模式
- `_raise_if_chat_message_thread_conflicts()`（行1143-1167）：防止消息 ID 跨线程复用

#### 设置深度合并

`upsert_chat_settings_merge()` 函数（行1410-1448）实现原子性读-合并-写：

- 使用 `BEGIN IMMEDIATE` 获取写锁
- 加载当前设置并隔离损坏的 JSON
- `_deep_merge_settings()` 递归合并字典
- 损坏键上的部分更新会抛出 `CorruptSettingsError`

#### 项目工作空间安全

`_delete_project_workspace()` 函数（行84-129）实现多重安全检查：

1. 路径名必须以项目 ID 后缀结尾
2. 不允许删除根目录或用户主目录
3. 平台感知的系统目录黑名单（`_denied_path_prefixes()`，行31-55）
4. 不允许删除符号链接或非目录

### 2.2 提供商数据库

**文件**: `backend/storage/providers_db.py`

管理外部 LLM 提供商配置（如 OpenAI、Anthropic 等的端点信息）。

**重要**：API 密钥不存储于此，仅保存在浏览器 localStorage 中，按请求加密传输。

表 `llm_providers` 包含：id, provider_type, display_name, base_url, is_enabled, created_at, updated_at。

CRUD 操作：
- `create_provider()`（行65-79）
- `update_provider()`（行82-115）：动态构建 SET 子句
- `delete_provider()`（行118-126）
- `list_providers()`（行139-146）

### 2.3 MCP 服务器数据库

**文件**: `backend/storage/mcp_servers_db.py`

管理 MCP（Model Context Protocol）服务器配置。

表 `mcp_servers` 包含：id, display_name, url, headers_json, is_enabled, use_oauth, created_at, updated_at。

`use_oauth` 列通过 `ALTER TABLE` 迁移添加（行32-34），体现了 Schema 演进的兼容性处理。

---

## 3. 状态管理

### 3.1 工具策略

**文件**: `backend/state/tool_policy.py`

进程级工具策略控制，由 CLI 启动参数设置：

```python
_tool_policy: Optional[bool] = None  # 行15

# None -> 无 CLI 覆盖，尊重每请求的 enable_tools
# True -> CLI 强制开启所有请求的工具
# False -> CLI 强制关闭所有请求的工具
```

三个操作函数：
- `get_tool_policy()`（行18-19）：读取当前策略
- `set_tool_policy()`（行22-25）：设置策略，带类型校验
- `reset_tool_policy()`（行28-30）：重置为 None

这是一个极简但有效的进程级状态管理模式，避免了全局配置的复杂性。

---

## 4. 日志系统

### 4.1 日志配置

**文件**: `backend/loggers/config.py`

`LogConfig.setup_logging()` 静态方法（行36-88）配置 structlog：

**处理器链**（按顺序）：
1. `TimeStamper(fmt="iso")`：ISO 格式时间戳
2. `add_log_level`：日志级别
3. `merge_contextvars`：合并上下文变量
4. `format_exc_info`：格式化异常信息
5. `filter_sensitive_data`：过滤敏感数据（原生路径租约）
6. 自定义展平处理器：将 `extra` 字段展平到主字典
7. 环境相关渲染器：生产环境用 `JSONRenderer`，开发环境用 `ConsoleRenderer`

**关键配置**：
- 日志级别从 `LOG_LEVEL` 环境变量读取，默认 INFO（行45-47）
- Windows 平台自动将 stdout/stderr 重编码为 UTF-8（行49-55）
- `cache_logger_on_first_use = True` 避免重复配置

### 4.2 日志处理器

**文件**: `backend/loggers/handlers.py`

#### LoggingMiddleware

`LoggingMiddleware` 类（行34-77）是 FastAPI 中间件：

- 记录请求方法、路径、状态码、处理时间（毫秒）
- 排除高频路径（`/api/train/status`、`/api/train/metrics` 等）和静态资源
- 异常时记录完整错误信息

#### 敏感数据过滤

`filter_sensitive_data()` 函数（行80-107）是 structlog 处理器：

- 递归处理字典、列表、字符串中的原生路径租约
- 使用 `redact_native_paths()` 替换已注册的本地路径
- 正则匹配 `native_path_lease` / `nativePathLease` 键值对并替换为 `<redacted native path lease>`

---

## 5. 硬件检测

### 5.1 核心检测模块

**文件**: `backend/utils/hardware/hardware.py`

#### 设备类型枚举

`DeviceType` 枚举（行41-47）定义四种计算后端：

```python
class DeviceType(str, Enum):
    CUDA = "cuda"    # NVIDIA GPU / AMD ROCm (HIP)
    XPU = "xpu"      # Intel GPU
    MLX = "mlx"      # Apple Silicon
    CPU = "cpu"      # 回退
```

#### 检测流程

`detect_hardware()` 函数（行100-161）按优先级检测：

1. **CUDA/ROCm**：`torch.cuda.is_available()` → 检查 `torch.version.hip` 或 `__version__` 中的 "rocm"
2. **XPU**：`torch.xpu.is_available()`
3. **MLX**：Apple Silicon + `mlx.core` 可导入
4. **CPU**：回退

ROCm 检测细节（行128-134）：AMD SDK 轮子可能不设置 `torch.version.hip`，因此额外检查 `torch.__version__` 中的 "rocm" 字符串。

#### GPU 检测决策树

下图展示了 `detect_hardware()` 函数的设备类型检测优先级：依次尝试 CUDA/ROCm → XPU → MLX → CPU 回退，确保始终返回可用的计算后端。

```mermaid
flowchart TD
    A[detect_hardware] --> B{torch.cuda<br/>is_available?}
    B -->|是| C{torch.version.hip<br/>或 __version__ 含 rocm?}
    C -->|是| D["DeviceType.CUDA<br/>(ROCm/HIP 模式)"]
    C -->|否| E["DeviceType.CUDA<br/>(NVIDIA GPU)"]
    B -->|否| F{torch.xpu<br/>is_available?}
    F -->|是| G["DeviceType.XPU<br/>(Intel GPU)"]
    F -->|否| H{Apple Silicon<br/>且 mlx 可导入?}
    H -->|是| I["DeviceType.MLX<br/>(Apple Silicon)"]
    H -->|否| J["DeviceType.CPU<br/>(回退模式)"]
```

#### GPU 内存信息

`get_gpu_memory_info()` 函数（行203-312）按设备类型返回内存信息：

- **CUDA**：`torch.cuda.memory_allocated/reserved` + 设备属性
- **XPU**：`torch.xpu` 对应 API
- **MLX**：`psutil.virtual_memory().total` + `ioreg` 读取 AGX 加速器统计
- **CPU**：返回 `available: False`

#### GPU 利用率

`get_gpu_utilization()` 函数（行631-766）获取实时利用率：

- CUDA 路径：优先使用 SMI 工具（nvidia-smi / amd-smi），回退到 torch
- ROCm 特殊处理：Linux 使用 DRM sysfs，Windows 使用 Performance Counter
- MLX 路径：`_read_apple_gpu_stats()` 通过 `ioreg` 读取 AGX 统计

#### GPU 自动选择

`auto_select_gpu_ids()` 函数（行1422-1569）实现智能 GPU 选择：

1. 估算模型所需 VRAM
2. 获取所有可见 GPU 的空闲内存
3. 按空闲内存降序排列
4. 逐个添加 GPU，考虑多 GPU 开销（0.85 系数）
5. 检查每 GPU 最小 VRAM 要求（激活不分片）

### 5.2 NVIDIA 检测

**文件**: `backend/utils/hardware/nvidia.py`

通过 `nvidia-smi` 命令行工具获取 GPU 信息：

- `get_physical_gpu_count()`（行51-70）：`nvidia-smi -L` 统计 GPU 数量
- `get_primary_gpu_utilization()`（行73-107）：查询利用率、温度、显存、功耗
- `get_visible_gpu_utilization()`（行110-193）：按 `parent_visible_ids` 过滤可见 GPU
- `get_backend_visible_gpu_info()`（行196-276）：查询 GPU 名称和总显存

所有子进程调用都使用 `child_env_without_native_path_secret()` 清除敏感环境变量，并通过 `windows_hidden_subprocess_kwargs()` 抑制 Windows 控制台窗口。

### 5.3 AMD 检测

**文件**: `backend/utils/hardware/amd.py`

通过 `amd-smi` JSON 输出获取 AMD GPU 信息：

- **熔断器机制**（行33-35）：连续失败 3 次后停止调用 `amd-smi`
- **超时配置**：Windows 30 秒（冷启动慢），Linux 10 秒
- `_parse_memory_mb()`（行113-155）：智能解析内存值，支持多种单位（GiB/MB/KiB/Bytes）
- `_extract_gpu_metrics()`（行158-236）：从 amd-smi JSON 提取标准化指标
- `_has_real_metrics()`（行239-248）：过滤全空响应（错误信封）

### 5.4 VRAM 估算

**文件**: `backend/utils/hardware/vram_estimation.py`

这是整个 VRAM 估算引擎，支持密集模型和 MoE 架构。

#### 核心数据结构

- `ModelArchConfig`（行72-104）：模型架构配置，支持 MoE、MLA、GQA 等高级特性
- `TrainingVramConfig`（行107-118）：训练配置（方法、批次大小、序列长度、LoRA 秩等）
- `VramBreakdown`（行120-162）：VRAM 分项明细，含 `min_gpu_vram()` 计算每 GPU 最小需求

#### VRAM 组成

```
Total VRAM = model_weights + lora_adapters + optimizer_states + gradients + activations + cuda_overhead
```

关键常量：
- `QUANT_4BIT_FACTOR = 16/5 = 3.2`（行18）
- `DOUBLE_QUANT_4BIT_FACTOR = 3.6`（行19）
- `CUDA_OVERHEAD_BYTES = 1.4 GB`（行20）
- `NON_FLASH_ATTENTION_FACTOR = 12.0`（行22）

#### VRAM 估算计算流程

下图展示了 VRAM 估算的逐步计算过程：从模型参数量出发，根据量化方式计算权重占用，再依次叠加 LoRA 适配器、优化器状态、梯度、激活内存和 CUDA 开销，最终得出总 VRAM 需求。

```mermaid
flowchart LR
    A[模型参数量] --> B{量化方式?}
    B -->|QLoRA 4bit| C["权重 = 量化部分 ÷ 3.2<br/>+ 非量化部分 × 2"]
    B -->|全精度| D["权重 = 参数量 × 2"]
    C --> E[模型权重]
    D --> E
    E --> F["+ LoRA 适配器"]
    F --> G["+ 优化器状态"]
    G --> H["+ 梯度"]
    H --> I["+ 激活内存<br/>梯度检查点 × 1.25 安全系数"]
    I --> J["+ KV Cache"]
    J --> K["+ CUDA 开销 1.4GB"]
    K --> L[总 VRAM 估算]
```

#### 模型权重计算

`compute_model_weights_bytes()` 函数（行861-878）：

- QLoRA + 4bit：量化部分 `weight_bytes / quant_4bit_factor` + 跳过量化的部分 `weight_bytes * 2`
- 全精度：`total_params * 2`

#### 激活内存计算

`compute_activation_bytes()` 函数（行1130-1173）：

- 梯度检查点乘数：`unsloth=1.0`（LoRA）/ `1.5`（全量），`true=1.0/2.0`，`none=n_layers`
- 非 Flash Attention 二次开销：`batch * heads * seq² * 2 * 12.0 * effective_layers`
- 每层激活 = QKV + 残差 + MLP + PLE，乘以 1.25 安全系数

#### MoE 支持

`extract_arch_config()` 函数（行233-385）支持多种 MoE 配置发现方式：

- DBRX：通过 `ffn_config` 子配置
- Llama4：`moe_layers` 列表
- ERNIE：`moe_layer_start_index/interval`
- 通用：`first_k_dense_replace` / `decoder_sparse_step`

---

## 6. 路径管理

### 6.1 路径工具

**文件**: `backend/utils/paths/path_utils.py`

#### 路径规范化

`normalize_path()` 函数（行46-75）处理跨平台路径：

- WSL 环境：`C:\Users\...` → `/mnt/c/Users/...`
- 原生 Windows：保留盘符，统一使用正斜杠
- Linux/macOS：替换反斜杠为正斜杠

#### 本地路径检测

`is_local_path()` 函数（行78-106）区分本地路径与 HuggingFace 模型标识符：

- 磁盘存在 → 本地
- 单斜杠且非绝对路径 → HF 标识符（如 `unsloth/llama-3.1-8b`）
- 以 `/`、`.`、`~` 开头 → 本地

#### HF 缓存路径解析

`resolve_cached_repo_id_case()` 函数（行146-216）解决 HF 缓存的大小写问题：

- 精确匹配优先 → 备忘录缓存 → 大小写不敏感扫描
- 多候选时按字典序确定性选择
- 带完整的统计计数器（`_CACHE_CASE_RESOLUTION_STATS`）

### 6.2 存储根

**文件**: `backend/utils/paths/storage_roots.py`

定义所有 Studio 目录的根路径，优先级链：

```
UNSLOTH_STUDIO_HOME > STUDIO_HOME > sys.prefix 推断 > ~/.unsloth/studio
```

关键路径函数：

| 函数 | 路径 | 行号 |
|------|------|------|
| `studio_root()` | 安装根目录 | 37-55 |
| `cache_root()` | `studio_root/cache` | 58-60 |
| `datasets_root()` | `studio_root/assets/datasets` | 67-69 |
| `outputs_root()` | `studio_root/outputs` | 79-81 |
| `auth_db_path()` | `studio_root/auth/auth.db` | 91-92 |
| `studio_db_path()` | `studio_root/studio.db` | 95-96 |
| `project_workspaces_root()` | `Documents/Unsloth Studio/Projects` | 124-128 |

`ensure_studio_directories()` 函数（行281-296）在启动时创建所有标准目录并设置缓存环境变量。

`_setup_cache_env()` 函数（行252-278）配置 HF、uv、vLLM 的缓存路径，仅设置未定义的环境变量。

#### 路径安全

`resolve_under_root()` 函数（行322-351）确保路径不逃逸根目录：

- 禁止空字节和 `..` 路径段
- 绝对路径必须已包含在根目录下
- 相对路径解析后验证 `realpath` 不逃逸

---

## 7. 通用工具函数

### 7.1 CPU 线程配置

**文件**: `backend/utils/cpu_threads.py`

`configure_cpu_threads()` 函数（行18-39）将 `UNSLOTH_CPU_THREADS` 环境变量应用到原生 CPU 线程池：

- 影响的变量：`OMP_NUM_THREADS`、`MKL_NUM_THREADS`、`OPENBLAS_NUM_THREADS`、`NUMEXPR_NUM_THREADS`
- 使用 `setdefault()` 不覆盖用户已设置的值
- 必须在导入 OpenMP/BLAS 库之前调用

### 7.2 缓存清理

**文件**: `backend/utils/cache_cleanup.py`

管理 `unsloth_compiled_cache` 目录（由 `unsloth_zoo/compiler.py` 生成）：

- `register_compiled_cache_on_path()`（行38-60）：将缓存目录添加到 `sys.path` 和 `PYTHONPATH`，确保 spawn 模式的子进程可导入
- `clear_unsloth_compiled_cache()`（行63-97）：支持选择性保留（如 `Unsloth*Trainer.py`），避免删除跨模型共享的编译产物

### 7.3 版本管理

**文件**: `backend/utils/studio_version.py`

`get_studio_version()` 函数（行74-90）返回 Studio 发布版本：

1. 源码检出（`.git` 存在）：`git describe --tags --exact-match` 获取精确标签
2. 构建轮子：读取 `_studio_release_build.STUDIO_RELEASE_VERSION`（构建时注入）
3. 回退：返回 `"dev"`

**文件**: `backend/utils/_studio_release_build.py`

`STUDIO_RELEASE_VERSION = None`（行11）——源码中为 None，构建时被重写为实际版本号。

### 7.4 子进程兼容

**文件**: `backend/utils/subprocess_compat.py`

`windows_hidden_subprocess_kwargs()` 函数（行10-33）在 Windows 上抑制子进程控制台窗口：

- 设置 `CREATE_NO_WINDOW` 创建标志
- 配置 `STARTUPINFO` 的 `wShowWindow = SW_HIDE`
- 非 Windows 平台返回空字典

### 7.5 Transformers 版本切换

**文件**: `backend/utils/transformers_version.py`

自动切换 transformers 版本以支持不同模型架构：

| 版本 | 适用模型 | 目录 |
|------|---------|------|
| 5.5.0 | Gemma-4, Qwen3.6 | `.venv_t5_550/` |
| 5.3.0 | Ministral-3, GLM-4.7-Flash, Qwen3 MoE | `.venv_t5_530/` |
| 4.57.6 | 默认 | 系统安装 |

**检测策略**（`get_transformers_tier()`，行352-375）：
1. 快速子串匹配（无 I/O）
2. `config.json` 架构检查（本地 → 网络）
3. `tokenizer_config.json` 检查

**激活方式**：
- 子进程：`activate_transformers_for_subprocess()` 修改 `sys.path` 和 `PYTHONPATH`
- 进程内（仅导出）：`ensure_transformers_version()` 通过 `_purge_modules()` 清除缓存模块后重新导入

`_purge_modules()` 函数（行422-435）清除 transformers 及其依赖的模块缓存，但**故意排除 bitsandbytes**（行409-412），因为其 torch 自定义算子注册在模块清除后仍存活，重复导入会导致崩溃。

### 7.6 更新状态

**文件**: `backend/utils/update_status.py`

PyPI 更新检查系统：

- `get_latest_pypi_version()`（行189-221）：带 TTL 缓存的 PyPI 版本查询
  - 成功缓存 12 小时，失败缓存 1 小时
  - 使用 `threading.Condition` 防止并发重复查询
- `detect_install_source()`（行66-91）：检测安装来源（pypi / editable / local_path / vcs / local_repo）
- 本地安装源跳过更新检查
- `UNSLOTH_DISABLE_UPDATE_CHECK=1` 可禁用

### 7.7 上传限制

**文件**: `backend/utils/upload_limits.py`

| 常量 | 值 | 行号 |
|------|-----|------|
| `DEFAULT_UPLOAD_LIMIT_MB` | 500 | 行12 |
| `MAX_UPLOAD_LIMIT_MB` | 8192 | 行14 |
| `LOCAL_SEED_UPLOAD_MAX_BYTES` | 100 MB | 行18 |
| `UNSTRUCTURED_RECIPE_UPLOAD_MAX_BYTES` | 500 MB | 行20 |
| `MULTIPART_OVERHEAD_BYTES` | 10 MB | 行16 |

`get_upload_limit_mb()` 函数（行52-58）优先级：数据库存储 → 环境变量 `UNSLOTH_STUDIO_MAX_BODY_MB` → 默认值。

### 7.8 Wheel 工具

**文件**: `backend/utils/wheel_utils.py`

Flash Attention 预编译轮子管理：

- `has_blackwell_gpu()`（行26-65）：检测 Blackwell 架构 GPU（计算能力 ≥ 10.0），结果进程级缓存
- `flash_attn_wheel_url()`（行156-168）：构建 Flash Attention wheel 下载 URL
- `install_wheel()`（行171-207）：优先使用 uv，回退到 pip 安装 wheel
- `probe_torch_wheel_env()`（行79-121）：探测当前 torch 环境参数（版本、CUDA、ABI）

### 7.9 原生路径租约

**文件**: `backend/utils/native_path_leases.py`

Tauri 桌面端原生路径访问的安全验证系统：

#### 验证流程

`verify_native_path_lease()` 函数（行111-174）：

1. HMAC-SHA256 签名验证（Rust 端签名，Python 端验证）
2. 载荷解码与字段校验（版本、操作、路径、过期时间、nonce）
3. 路径安全检查：拒绝网络路径、设备路径、符号链接
4. 文件状态验证：大小和修改时间必须与签名时一致
5. Nonce 消费：防止重放攻击（`_consume_nonce()`，行312-320）
6. 路径脱敏注册：验证通过的路径加入脱敏列表

#### 密钥管理

- 密钥从 `UNSLOTH_STUDIO_NATIVE_PATH_LEASE_SECRET` 环境变量读取
- `child_env_without_native_path_secret()`（行71-80）：子进程环境清除密钥
- `native_path_secret_removed_for_child_start()`（行93-109）：上下文管理器，子进程启动时临时移除密钥

#### 路径脱敏

`redact_native_paths()` 函数（行191-199）：将已验证的本地路径替换为 `<native_path>`，防止日志泄露。

### 7.10 降采样

**文件**: `backend/utils/downsample.py`

`downsample()` 函数（行7-15）：通过均匀间隔索引采样将列表缩减到目标长度，用于损失曲线等可视化场景。

### 7.11 通用工具

**文件**: `backend/utils/utils.py`

- `safe_error_detail()`（行25-42）：将异常映射为客户端安全消息，永不暴露原始错误文本
- `safe_curated_detail()`（行45-54）：保留已知异常的消息但脱敏本地路径
- `log_and_http_error()`（行57-74）：服务端完整日志 + 客户端安全 HTTP 异常
- `without_hf_auth()`（行77-131）：上下文管理器，临时禁用 HF 认证（移除环境变量和令牌文件）
- `format_error_message()`（行134-175）：将常见异常格式化为用户友好消息

### 7.12 平台兼容

**文件**: `backend/_platform_compat.py`

解决 Anaconda/conda-forge Python 构建的 `sys.version` 兼容性问题：

- Anaconda 在 `sys.version` 中插入 `| packaged by Anaconda, Inc. |` 元数据
- Python 标准库 `platform._sys_version()` 的正则无法解析，抛出 ValueError
- `_seed_sys_version_cache()` 函数（行25-55）：清理管道符元数据后解析，将结果注入 `platform._sys_version_cache`
- 仅在 `sys.version` 包含 `|` 时执行（行58-59）

---

## 架构总结

Unsloth Studio 后端的基础设施层展现了以下设计特点：

1. **安全优先**：认证系统采用 JWT + 不透明 Refresh Token 双令牌机制，密码修改时轮换 JWT 密钥，API Key 使用 PBKDF2 哈希存储，原生路径租约使用 HMAC 签名验证和 nonce 防重放。

2. **跨平台兼容**：从 WSL 路径转换到 Windows 子进程窗口抑制，从 Anaconda 版本字符串修复到 AMD/Intel GPU 检测，覆盖了 Linux、macOS、Windows 三大平台。

3. **渐进式 Schema 演进**：所有 SQLite 表通过 `ALTER TABLE ADD COLUMN` 添加新列，`PRAGMA table_info` 检查列是否存在，确保数据库升级无破坏性。

4. **硬件抽象层**：`DeviceType` 枚举统一了 CUDA/ROCm/XPU/MLX/CPU 五种后端，SMI 工具（nvidia-smi/amd-smi）与 torch API 形成互补回退链。

5. **模块化工具集**：从 VRAM 估算到 transformers 版本切换，从上传限制到缓存清理，每个工具模块职责单一、接口清晰，通过环境变量和数据库设置实现可配置性。
