# Unsloth Studio Tauri 桌面应用架构分析

## 1. Tauri 应用架构

### 1.1 主入口与初始化流程

`main.rs`（249行）是整个桌面应用的入口点，其初始化流程遵循严格的顺序：

```mermaid
flowchart TD
    A[main 函数入口] --> B[fix_path_env::fix 修复GUI应用PATH]
    B --> C[setup_logging 初始化日志]
    C --> D[windows_job::initialize Windows Job Object]
    D --> E[tauri::Builder 构建应用]
    E --> F[注册插件]
    F --> G[注册托管状态]
    G --> H[注册命令处理器]
    H --> I[setup 回调: 自定义标题栏 + 系统托盘]
    I --> J[on_window_event: 关闭时隐藏而非退出]
    J --> K[build + run]
    K --> L[RunEvent::Exit 时清理子进程]
```

**PATH 修复**（第166行）：GUI应用（macOS .app bundle、Linux AppImage、Windows）不继承 shell 的 dotfile PATH。`fix_path_env::fix()` 会派生用户登录 shell 来 source `.zshrc/.bashrc/.profile`，确保子进程能找到正确的二进制文件。

**日志系统**（`setup_logging`，第36-74行）：采用 `CombinedLogger` 双通道日志：
- **Stderr 日志**：始终输出到 stderr，供开发调试
- **文件日志**：写入 `~/.unsloth/studio/tauri.log`，支持日志轮转（5MB 上限，超出后重命名为 `tauri.log.1`）

**状态管理**（第191-196行）：通过 `tauri::Builder::manage()` 注册6个全局共享状态：

| 状态类型 | 创建函数 | 用途 |
|---------|---------|------|
| `DiagnosticsState` | `new_diagnostics_state()` | 诊断快照 |
| `InstallState` | `new_install_state()` | 安装进程状态 |
| `NativeIntakeState` | `new_native_intake_state()` | 原生路径意图 |
| `BackendState` | `new_backend_state()` | 后端进程状态 |
| `ShutdownFlag` | `new_shutdown_flag()` | 关闭标志 |
| `UpdateState` | `new_update_state()` | 更新进程状态 |

### 1.2 插件体系

应用注册了8个 Tauri 插件（第172-190行）：

- **tauri-plugin-single-instance**：单实例控制，第二个实例启动时聚焦主窗口
- **tauri-plugin-process**：进程管理
- **tauri-plugin-opener**：URL/文件打开
- **tauri-plugin-notification**：系统通知
- **tauri-plugin-dialog**：文件选择对话框
- **tauri-plugin-updater**：应用自动更新
- **tauri-plugin-clipboard-manager**：剪贴板操作
- **tauri-plugin-window-state**：窗口位置/大小持久化（SIZE | POSITION | MAXIMIZED），跳过初始状态恢复

### 1.3 窗口与托盘行为

**窗口关闭拦截**（第230-239行）：关闭请求时隐藏窗口而非退出，保持后端进程运行。完整清理仅在两条路径触发：
- 托盘 "Quit" 菜单项（显式用户操作）
- `RunEvent::Exit` 处理器（OS 关机、SIGTERM 等）

**系统托盘**（`setup_tray`，第109-160行）：提供三个菜单项：
- **Open Studio**：显示并聚焦主窗口
- **Start/Stop Server**：通过 `tray-toggle-server` 事件通知前端
- **Quit**：在新线程中执行 `cleanup_child_processes` 后调用 `app.exit(0)`，确保后端进程树被收割后才退出

**自定义标题栏**（第77-83行）：Windows 和 Linux 上禁用原生窗口装饰（`set_decorations(false)`），实现自定义标题栏。

### 1.4 子进程清理

`cleanup_child_processes`（第85-107行）按顺序清理三类子进程：

```mermaid
flowchart LR
    A[cleanup_child_processes] --> B[记录安装意图停止]
    B --> C[stop_install 停止安装]
    C --> D[记录更新意图停止]
    D --> E[stop_update 停止更新]
    E --> F[stop_backend 停止后端]
```

每个步骤都先记录诊断信息（`record_*_intentional_stop`），再执行实际停止操作。

---

## 2. 命令系统

`commands.rs` 定义了前端与 Rust 后端交互的核心 Tauri 命令，共15个：

### 2.1 安装与预检命令

| 命令 | 签名 | 功能 |
|------|------|------|
| `desktop_preflight` | `async (AppHandle, BackendState, ShutdownFlag, DiagnosticsState) -> DesktopPreflightResult` | 启动前预检，可能采纳已有后端 |
| `check_install_status` | `async () -> bool` | 运行 `unsloth -h` 验证安装完整性 |
| `start_install` | `async (AppHandle, InstallState, DiagnosticsState) -> Result<()>` | 启动安装流程 |

### 2.2 服务器管理命令

| 命令 | 功能 |
|------|------|
| `start_server(port)` | 启动后端并启动健康看门狗 |
| `start_managed_server(port)` | 启动托管后端（不复用已有） |
| `stop_server` | 停止桌面拥有的后端 |
| `check_health(port)` | 检查 `http://127.0.0.1:{port}/api/health` 健康状态 |
| `get_server_logs` | 获取缓冲的服务器日志 |
| `open_logs_dir` | 在文件管理器中打开 `~/.unsloth/studio` |

### 2.3 更新与修复命令

| 命令 | 功能 |
|------|------|
| `start_backend_update` | 停止后端 → 运行 `unsloth studio update` → 发送进度事件 |
| `start_managed_repair` | 修复流程：先尝试更新，失败后回退到完整安装 |

### 2.4 健康看门狗

`health_watchdog`（第720-851行）是核心的异步监控循环：

```mermaid
flowchart TD
    A[启动看门狗] --> B[休眠15秒]
    B --> C{shutdown标志?}
    C -->|是| Z[退出]
    C -->|否| D{generation匹配?}
    D -->|否| Z
    D -->|是| E{后端是否存活?}
    E -->|否| Z
    E -->|是| F{启动宽限期内?}
    F -->|是 且 未见过健康| G[忽略失败]
    F -->|否| H[计数连续失败]
    G --> B
    H --> I{连续失败>=3?}
    I -->|否| B
    I -->|是| J[emit server-crashed]
    J --> Z
```

关键常量：
- `BACKEND_STARTUP_GRACE_PERIOD`：5分钟启动宽限期
- `HEALTH_WATCHDOG_INTERVAL`：15秒检查间隔
- `HEALTH_WATCHDOG_MAX_FAILURES`：3次连续失败触发崩溃事件

`should_count_watchdog_failure`（第13-15行）决定是否计数失败：仅在已见过健康响应或宽限期过后才计数，避免误杀启动缓慢的后端。

---

## 3. 进程管理

`process.rs` 是最核心的模块（1328行），管理后端进程的完整生命周期。

### 3.1 后端进程状态模型

#### 后端进程状态机

```mermaid
stateDiagram-v2
    [*] --> 未启动
    未启动 --> 启动中: start_server
    启动中 --> 运行中: 端口验证通过
    启动中 --> 异常: 启动失败/超时
    运行中 --> 停止中: stop_server
    运行中 --> 异常: 健康检查连续失败
    停止中 --> 已停止: 进程退出
    停止中 --> 异常: 停止超时/强制终止
    异常 --> 启动中: 重试启动
    已停止 --> 启动中: 重新启动
    异常 --> 已停止: 清理完成
    运行中 --> [*]
```

```mermaid
classDiagram
    class BackendProcess {
        +owned: Option~OwnedBackendHandle~
        +port: Option~u16~
        +logs: VecDeque~String~
        +intentional_stop: bool
        +generation: u64
        +diagnostics_session: Option~BackendLog~
        +adopted_watchdog_generation: Option~u64~
        +has_owned_backend() bool
        +has_adopted_backend() bool
        +owned_backend_port() Option~u16~
    }
    class OwnedBackendHandle {
        <<enum>>
        Spawned: child + owner + reported_port + pid + generation
        Adopted: owner + port + pid + generation
    }
    BackendProcess --> OwnedBackendHandle
```

`OwnedBackendHandle` 区分两种后端关系：
- **Spawned**：由 Tauri 亲自启动的子进程，拥有完整的进程句柄
- **Adopted**：从之前的 Tauri 实例或终端启动的后端"领养"而来，仅有元数据

### 3.2 后端启动流程

`start_backend`（第552-735行）的完整流程：

1. **解析二进制路径**：`resolve_backend_binary()` 优先使用开发仓库的 `.venv`，回退到 `~/.unsloth/studio/unsloth_studio/`（新布局）或 `~/.unsloth/studio/.venv/`（旧布局）
2. **构建命令**：`unsloth studio --api-only -H 127.0.0.1 -p {port}`
3. **注入环境变量**：
   - `UNSLOTH_STUDIO_NATIVE_PATH_LEASE_SECRET`：原生路径租约密钥
   - `UNSLOTH_STUDIO_DESKTOP_OWNER_TOKEN`：后端所有权令牌
   - `UNSLOTH_STUDIO_DESKTOP_OWNER_KIND=tauri`：所有者类型
4. **清理 AppImage 环境变量**（Linux）：移除 `LD_LIBRARY_PATH`、`PYTHONHOME`、`PYTHONPATH`
5. **清理根目录变量**：移除 `UNSLOTH_STUDIO_HOME`、`STUDIO_HOME`
6. **原子性状态更新**：在持有 `BackendState` 互斥锁的情况下重置状态、生成子进程、存储句柄
7. **启动输出读取线程**：分别读取 stdout 和 stderr

### 3.3 端口验证机制

后端启动后通过 stdout 输出 `TAURI_PORT=XXXX` 行来报告端口。`read_output_stream`（第865-1017行）使用正则 `TAURI_PORT=(\d+)` 捕获端口候选，然后通过 `validate_candidate_port` 异步验证：

- 有 owner 时：通过 `probe_owned_backend_state` 验证所有权
- 无 owner 时：通过 `generic_backend_health_ok` 验证健康状态

验证通过后 emit `server-port` 事件通知前端。

### 3.4 后端停止策略

`stop_backend_inner`（第1205-1328行）根据后端类型采用不同策略：

```mermaid
flowchart TD
    A[stop_backend_inner] --> B{后端类型?}
    B -->|Spawned| C[stop_spawned_backend]
    B -->|Adopted| D[stop_adopted_backend]
    C --> E[Windows: HTTP shutdown → CTRL_BREAK → taskkill]
    C --> F[Unix: SIGTERM → wait → SIGKILL]
    D --> G[验证所有权 → HTTP shutdown → 等待端口断开]
    G -->|失败| H[拒绝PID回退 - 安全约束]
```

**Spawned 后端**（`stop_spawned_backend`，第1075-1152行）：
- **Windows**：先尝试精确端口 HTTP shutdown，再发 `CTRL_BREAK_EVENT`，最后 `taskkill /T /F`
- **Unix**：先 `SIGTERM` 到进程组（`kill(-pgid, SIGTERM)`），等待5秒，再 `SIGKILL`

**Adopted 后端**（`stop_adopted_backend`，第1154-1181行）：
- 必须先验证所有权（`verifies_exact_port_blocking`）
- 仅通过精确端口 HTTP shutdown 停止
- 拒绝 PID 回退，因为无法将验证端口绑定到 PID

---

## 4. 认证系统

`desktop_auth.rs` 实现了桌面端安全认证，使 Tauri 应用能自动登录后端而无需用户输入密码。

### 4.1 认证流程

```mermaid
sequenceDiagram
    participant 前端
    participant Tauri
    participant 后端

    前端->>Tauri: desktop_auth 命令
    Tauri->>Tauri: 获取 DESKTOP_AUTH_LOCK
    Tauri->>Tauri: current_backend_port (缓存/发现)
    Tauri->>Tauri: 读取 .desktop_secret
    Tauri->>后端: POST /api/auth/desktop-login {secret}
    后端-->>Tauri: 200 {access_token, refresh_token}
    Tauri-->>前端: DesktopAuthResponse

    Note over Tauri: 如果401(密钥过期)
    Tauri->>Tauri: provision_desktop_auth()
    Tauri->>后端: unsloth studio provision-desktop-auth
    Tauri->>Tauri: 重新读取 .desktop_secret
    Tauri->>后端: POST /api/auth/desktop-login {新secret}
```

核心函数 `desktop_auth_inner`（第329-370行）：
1. 获取全局互斥锁 `DESKTOP_AUTH_LOCK`，防止并发认证
2. 获取后端端口（缓存优先，否则通过预检发现）
3. 最多尝试2次：
   - 第1次：使用现有密钥
   - 第2次：调用 `provision_desktop_auth` 重新生成密钥
4. 密钥交换通过 `POST /api/auth/desktop-login` 完成

### 4.2 端口发现与重试

`current_backend_port`（第91-139行）实现端口发现策略：
- 优先使用 `BackendState` 中缓存的端口
- 缓存失败时通过 `discover_compatible_backend_port` 自动发现

`should_retry_with_discovered_port`（第168-176行）仅在以下条件同时满足时重试：
- 端口来源是 `Cached`（非已发现）
- 错误类型是 `Connectivity` 或 `StaleResponder`

### 4.3 密钥存储

密钥文件位于 `~/.unsloth/studio/auth/.desktop_secret`，由后端 Python 进程通过 `unsloth studio provision-desktop-auth` 命令生成。

---

## 5. 更新系统

### 5.1 后端更新

`update.rs` 管理后端更新流程，核心函数 `run_backend_update_with_terminal_events`（第221-342行）：

1. 创建诊断尝试记录
2. 查找 `unsloth` 二进制
3. `spawn_update`：以进程组方式启动 `unsloth studio update`
4. `stream_output`：解析 `[TAURI:STEP]`、`[TAURI:PROGRESS]`、`[TAURI:DIAG]` 结构化输出
5. `wait_for_exit`：轮询等待退出（最长2小时）
6. 根据退出状态 emit 事件

更新命令注入 `UNSLOTH_TAURI_UPDATE=1` 环境变量，告知 CLI 跳过创建桌面快捷方式（Tauri 管理自己的 bundle 入口）。

### 5.2 桌面应用更新策略

`desktop_update_policy.rs` 定义两种更新模式：

| 模式 | 平台 | 说明 |
|------|------|------|
| `InApp` | macOS, Windows, Linux AppImage | 应用内自动更新 |
| `ManualLinuxPackage` | Linux 原生包 | 需手动更新 |

`check_desktop_manual_update`（第58-105行）从 GitHub Releases 获取 `latest.json`，验证元数据完整性（URL 必须以 `desktop-v{version}` 为前缀，防止供应链攻击），然后通过语义化版本比较判断是否需要更新。

版本比较系统（`ParsedVersion` + `VersionSuffix`）支持完整的 PEP 440 风格后缀：dev、alpha、beta、rc、post、build、pre-release，优先级为 dev < alpha < beta < rc < stable < post。

---

## 6. 安装系统

`install.rs` 管理首次安装和修复安装流程。

### 6.1 安装脚本解析

`resolve_install_script`（第46-81行）区分开发和生产模式：
- **开发模式**：使用仓库根目录的 `install.sh`/`install.ps1`，附加 `--local` 参数
- **生产模式**：使用 Tauri 打包的资源文件中的安装脚本

### 6.2 安装事件协议

安装脚本通过 stdout 输出结构化协议行：

| 前缀 | 含义 | 事件 |
|------|------|------|
| `[TAURI:NEED_SUDO]` | 需要提权安装的系统包 | `install-needs-elevation` |
| `[TAURI:STEP]` | 安装步骤 | `install-step` |
| `[TAURI:PROGRESS]` | 进度详情 | `install-progress-detail` |
| `[TAURI:DIAG]` | 诊断标记 | （仅记录到诊断） |

### 6.3 Linux 提权安装

`install_system_packages`（第674-835行，仅 Linux）：
1. 验证包名格式（正则 `^[a-zA-Z0-9][a-zA-Z0-9.+\-]*$`）
2. 检查 `/usr/bin/apt-get` 是否存在（仅支持 apt 系发行版）
3. 先运行 `apt-get update -y`（提权）
4. 再运行 `apt-get install -y {packages}`（提权）
5. 使用 `elevated-command` crate 弹出原生认证对话框

退出码 2 表示需要提权安装，返回 `NEEDS_ELEVATION` 错误码给前端。

### 6.4 修复安装

`start_managed_repair`（commands.rs 第452-612行）实现两阶段修复：
1. 先尝试 `unsloth studio update`（轻量修复）
2. 如果更新后预检仍不通过，回退到完整安装脚本

---

## 7. 后端所有权与租约

### 7.1 后端所有权

`desktop_backend_owner.rs` 实现了跨进程的后端所有权协调机制，通过文件系统元数据 `~/.unsloth/studio/run/desktop_backend.json` 记录所有权信息：

```mermaid
classDiagram
    class DesktopBackendMetadata {
        +schema_version: u8
        +kind: String (tauri)
        +token: String
        +token_sha256: String
        +app_pid: u32
        +backend_pid: u32
        +generation: u64
        +requested_port: u16
        +port: Option~u16~
        +studio_root_id: String
        +started_at_ms: u64
        +updated_at_ms: u64
    }
    class OwnedBackendProbe {
        <<enum>>
        NoMetadata
        RemovedMalformed
        NotVerified {reason}
        Unmanageable {port, reason}
        Verified {VerifiedOwnedBackend}
    }
    class HealthOwnerMatch {
        <<enum>>
        None
        CurrentApp
        PreviousApp
        OtherDesktopOwner
    }
```

**所有权声明流程**：
1. `new_pending_owner()`：生成随机令牌 + 读取 `studio_install_id`
2. `activate_owner()`：将令牌通过环境变量传给后端进程，后端在 `/api/health` 响应中包含 `desktop_owner.token_sha256`
3. `probe_owned_backend_state()`：通过健康端点验证所有权

**安全措施**：
- 元数据文件权限设为 0o600（Unix）
- 令牌 SHA256 哈希存储和传输，原始令牌仅存在于进程环境变量
- 写入使用原子重命名（tmp → 目标文件）
- 前一应用 PID 存活性检查（Unix: `kill(pid, 0)`，Windows: `OpenProcess + WaitForSingleObject`）

### 7.2 后端租约

`native_backend_lease.rs` 实现了基于 HMAC-SHA256 签名的路径访问租约系统：

```mermaid
sequenceDiagram
    participant 前端
    participant Tauri
    participant 后端

    前端->>Tauri: consume_native_path_token(token, operation)
    Tauri->>Tauri: 验证令牌有效性 + 操作权限
    Tauri->>Tauri: 验证路径指纹(大小/修改时间)
    Tauri->>Tauri: sign_path_lease(secret, operation, path, ...)
    Tauri-->>前端: NativePathLeaseResponse {lease, label, expires}
    前端->>后端: 请求携带 native_path_lease
    后端->>后端: 验证 HMAC 签名 + 检查过期
```

租约有效期为2分钟（`LEASE_TTL`），签名格式为 `{base64url(payload)}.{base64url(hmac_signature)}`。后端通过 `UNSLOTH_STUDIO_NATIVE_PATH_LEASE_SECRET` 环境变量获取验证密钥。

---

## 8. 原生意图与路径策略

### 8.1 原生意图

`native_intents.rs` 管理从操作系统到前端的文件/模型传递：

- **拖放**（`NativePathSourceKind::Drop`）：用户拖文件到窗口
- **文件对话框**（`NativePathSourceKind::Dialog`）：通过 `pick_native_model` 弹出 GGUF 文件选择器
- **深度链接/文件关联**（`NativePathSourceKind::DeepLink`/`FileAssociation`）

每个路径注册后生成一个带 TTL（15分钟）的令牌，支持的操作由路径类型决定。

### 8.2 路径策略

`native_path_policy.rs` 实现严格的安全分类：

**模型路径**（`classify_native_model_path`）：
- 必须是 `.gguf` 文件
- 允许操作：`ValidateModel`、`LoadModel`、`Reveal`

**制品路径**（`classify_artifact_path`）：
- 必须在允许的根目录下（如 `~/.unsloth/studio/outputs/`、`exports/`、`logs/`）
- 拒绝敏感路径（`/auth/`、`auth.db`、`studio.db`、可执行文件）
- 安全文件类型（txt/log/json/csv 等）允许 `Open` 操作

**通用安全检查**：
- 拒绝符号链接（防止替换攻击）
- 拒绝网络路径和设备路径（`/dev/`、`/proc/`、`\\server\`）
- 拒绝包含 NUL 字符的路径
- 操作前重新验证路径指纹（大小 + 修改时间）

---

## 9. 诊断系统

### 9.1 诊断状态

`diagnostics/state.rs` 维护全局诊断快照 `DiagnosticsSnapshot`：

```mermaid
classDiagram
    class DiagnosticsSnapshot {
        +app_session_id: String
        +app_started_at_ms: u64
        +latest_preflight: Option~PreflightSummary~
        +install: Option~AttemptSummary~
        +install_history: Vec~AttemptSummary~
        +repair_groups: Vec~RepairGroupSummary~
        +update: Option~AttemptSummary~
        +backend: Option~BackendSummary~
        +auth: Option~AuthSummary~
    }
    class AttemptSummary {
        +flow: String
        +attempt_id: String
        +repair_group_id: Option~String~
        +log_segments: Vec~PathBuf~
        +steps/progress_details/diag_markers: CappedStrings
    }
    class RepairGroupSummary {
        +repair_group_id: String
        +children: Vec~AttemptSummary~
        +final_status: Option~String~
    }
    DiagnosticsSnapshot --> AttemptSummary
    DiagnosticsSnapshot --> RepairGroupSummary
```

`CappedStrings` 实现容量限制（最多200项），超出时移除最旧条目并记录 `omitted` 计数。

### 9.2 阶段日志

`diagnostics/phase_log.rs` 实现分段日志写入器 `PhaseLogWriter`：

- 每段最大 5MB（`PHASE_LOG_SEGMENT_MAX_BYTES`）
- 每组最多3段（`PHASE_LOG_MAX_SEGMENTS_PER_GROUP`）
- 每类保留5组（`PHASE_LOG_KEEP_GROUPS_PER_KIND`）
- 单行最大 16KB（`MAX_PHASE_LINE_BYTES`）
- 日志文件权限 0o600（Unix）
- 拒绝通过符号链接写入
- 写入时自动轮转和清理旧段

日志文件命名格式：`{flow}-{attempt_id}-s{segment_index:02}.log`

### 9.3 诊断报告

#### 诊断报告生成流程

```mermaid
flowchart TD
    A["收集阶段日志<br/>PhaseLogWriter"] --> B["收集 Tauri 日志<br/>tauri.log 尾部"]
    B --> C["收集预检/安装/更新摘要"]
    C --> D["收集后端/认证/看门狗状态"]
    D --> E["收集设备信号<br/>CPU/OS/架构"]
    E --> F["数据脱敏处理<br/>redaction.rs"]
    F --> G["正则替换敏感信息<br/>令牌/密钥/路径/邮箱"]
    G --> H["大小限制检查<br/>单文件≤200KB<br/>总计≤1MB"]
    H -->|未超限| I["生成完整报告"]
    H -->|超限| J["截断正文保留页脚"]
    J --> I
    I --> K["输出诊断报告<br/>render_report"]
```

`diagnostics/report.rs` 的 `render_report` 函数生成完整的支持诊断报告，包含：

1. **头部**：schema版本、创建时间、应用版本、OS/架构
2. **前端状态**：UI状态、错误、步骤、进度
3. **预检状态**：disposition、端口、托管二进制路径
4. **流程摘要**：安装/更新/修复的尝试记录
5. **后端/认证/看门狗**：会话ID、端口、退出状态
6. **设备信号**：CPU核数、安装诊断标记
7. **日志尾部**：tauri.log + 阶段日志（最多1000行/200KB 每个）
8. **收集警告 + 脱敏摘要**

报告总大小限制为 1MB（`REPORT_MAX_BYTES`），超出时截断正文但保留页脚。

### 9.4 数据脱敏

`diagnostics/redaction.rs` 实现多层正则脱敏：

| 模式 | 替换为 |
|------|--------|
| ANSI 转义序列 | 移除 |
| 私钥（PEM格式） | `<redacted private key>` |
| URL 凭证（`user:pass@`） | `<redacted>@` |
| Authorization/Cookie 头 | `<redacted>` |
| HF/GitHub/OpenAI 令牌 | `<redacted token>` |
| 环境变量密钥（`*_TOKEN=*`） | `=<redacted>` |
| native_path_lease | `<redacted native path lease>` |
| Studio 路径 | `<studio_home>` |
| 用户主目录 | `$HOME` / `%USERPROFILE%` |
| 邮箱地址 | `<redacted email>` |

---

## 10. 预检系统

### 10.1 预检类型

`preflight/types.rs` 定义了7种预检结果：

| Disposition | 含义 |
|-------------|------|
| `NotInstalled` | 未安装 |
| `ManagedReady` | 托管安装就绪 |
| `ManagedStale` | 托管安装过时 |
| `OwnedReady` | 拥有的后端就绪 |
| `OwnedStale` | 拥有的后端过时 |
| `AttachedReady` | 附加外部后端就绪 |
| `ExternalConflict` | 外部冲突 |

### 10.2 预检决策逻辑

`desktop_preflight_result_with_state`（preflight.rs 第185-287行）实现复杂的预检决策：

```mermaid
flowchart TD
    A[并行探测: managed + backend + owned] --> B{BackendState有快照?}
    B -->|是| C{有owner?}
    C -->|否| D[探测无主spawned后端]
    C -->|是| E[probe_owned_backend_state]
    E -->|Verified| F[choose_owned_preflight]
    E -->|Unmanageable| G[返回冲突]
    E -->|NotVerified| H{是adopted?}
    H -->|是| I[清除adopted + choose_preflight]
    H -->|否| J[choose_owned_transitional_preflight]
    B -->|否| K{owned probe结果?}
    K -->|Verified| L[adopt_verified_backend + choose_owned_preflight]
    K -->|其他| M[choose_preflight]
```

### 10.3 托管安装探测

`preflight/managed.rs` 的 `probe_managed_install` 通过两步验证：
1. `run_cli_probe`：运行 `unsloth -h` 验证二进制可用
2. `probe_cli_capability`：运行 `unsloth studio desktop-capabilities --json` 获取能力声明

能力声明包含：`desktop_protocol_version`、`desktop_manageability_version`、`supports_api_only`、`supports_provision_desktop_auth`、`supports_desktop_backend_ownership`、`version`。

### 10.4 后端探测

`preflight/backend.rs` 的 `probe_existing_backends` 在端口范围 8888-8908 上并发探测健康端点，然后按优先级分类：ExternalConflict > Ready > Old > Missing。

### 10.5 版本兼容性

`preflight/version.rs` 定义：
- `DESKTOP_PROTOCOL_VERSION = 1`
- `DESKTOP_MANAGEABILITY_VERSION = 1`
- `MIN_DESKTOP_BACKEND_VERSION = "2026.5.3"`

`backend_version_compatible` 比较后端版本与最低要求，开发模式下接受 `"dev"` 版本。

---

## 11. 平台特定：Windows Job Object

`windows_job.rs`（仅 Windows）在应用启动时创建一个 `KILL_ON_JOB_CLOSE` Job Object：

```rust
limits.BasicLimitInformation.LimitFlags = JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE;
```

将当前进程分配到该 Job Object 后，如果应用进程崩溃（非正常退出），Windows 会自动终止所有子进程。这比 per-child JobObject 更可靠，避免了 Tauri v1 时代已知的 JobObject 嵌套 bug。

`std::mem::forget(job)` 确保句柄在应用生命周期内不被关闭，仅在进程退出时由操作系统回收。

---

## 12. 配置分析

### 12.1 tauri.conf.json

**应用标识**：
- `productName`: "Unsloth Studio (Desktop)"
- `identifier`: "ai.unsloth.studio"

**安全策略**（CSP）：
- `default-src 'self'`
- `connect-src`: 允许 localhost、127.0.0.1、HuggingFace 域名
- `img-src`: 允许 self、data、https
- `style-src`: 允许 self + unsafe-inline
- `font-src`: 允许 self + data

**窗口配置**：
- 初始大小 690×480，居中，初始不可见，不可调整大小
- 使用 `withGlobalTauri: true` 暴露 `__TAURI__` 全局对象

**更新器配置**：
- 公钥用于签名验证
- 端点：`https://github.com/unslothai/unsloth/releases/download/desktop-latest/latest.json`
- Windows 安装模式：`passive`

**打包配置**：
- 目标格式：app、appimage、deb、dmg、nsis
- 捆绑资源：`install.sh`、`install.ps1`
- 许可证：AGPL-3.0-only

### 12.2 Cargo.toml

**核心依赖**：

| 依赖 | 版本 | 用途 |
|------|------|------|
| `tauri` | 2 | 框架核心（含 tray-icon 特性） |
| `tauri-plugin-*` | 2.x | 官方插件集 |
| `reqwest` | 0.12 | HTTP 客户端（含 json 特性） |
| `tokio` | 1 | 异步运行时（full 特性） |
| `process-wrap` | 9 | 进程组管理 |
| `serde`/`serde_json` | 1/1 | 序列化 |
| `sha2`/`hmac` | 0.10/0.12 | 签名与哈希 |
| `base64` | 0.22 | 编码 |
| `regex` | 1 | 正则匹配 |
| `rand` | 0.10 | 随机数生成 |
| `simplelog` | 0.12 | 日志框架 |
| `fix-path-env` | git | GUI应用PATH修复 |

**平台特定依赖**：
- Unix: `libc = "0.2"`（进程信号）
- Linux: `elevated-command = "1.1.2"`（提权安装）
- Windows: `windows` + `windows-sys`（Job Object、进程控制、控制台事件）

**特性标志**：
- `default = ["custom-protocol"]`：生产构建使用自定义协议
- `custom-protocol`：启用 `tauri/custom-protocol`

### 12.3 权限配置

`capabilities/default.json` 定义了主窗口的权限白名单：

**核心权限**：
- `core:default`、`core:window:default`、`core:tray:default`
- 窗口操作：show、hide、set-focus、set-size、set-resizable、center、start-dragging、minimize、toggle-maximize、close

**插件权限**：
- `process:default`：进程管理
- `notification:allow-*`：通知权限请求与发送
- `opener:allow-open-url`：打开 URL（仅 https/http/mailto）
- `updater:default`：应用更新
- `clipboard-manager:allow-write-text`：剪贴板写入
- `window-state:default`：窗口状态持久化

URL 打开限制为 `https://*`、`http://*`、`mailto:*`，防止任意协议滥用。

---

## 架构总结

Unsloth Studio 桌面应用采用了精心设计的多层架构：

```mermaid
flowchart TB
    subgraph 前端
        UI[React/TypeScript UI]
    end
    subgraph Tauri命令层
        CMD[commands.rs]
        AUTH[desktop_auth.rs]
        INT[native_intents.rs]
        DIAG[diagnostics/mod.rs]
    end
    subgraph 核心服务层
        PROC[process.rs 进程管理]
        OWNER[desktop_backend_owner.rs 所有权]
        LEASE[native_backend_lease.rs 租约]
        POLICY[native_path_policy.rs 路径策略]
    end
    subgraph 生命周期层
        INST[install.rs 安装]
        UPD[update.rs 更新]
        PREF[preflight/ 预检]
    end
    subgraph 平台层
        WIN[windows_job.rs]
        LOG[diagnostics/phase_log.rs]
        REDACT[diagnostics/redaction.rs]
    end
    UI --> CMD
    UI --> AUTH
    UI --> INT
    UI --> DIAG
    CMD --> PROC
    CMD --> INST
    CMD --> UPD
    CMD --> PREF
    PROC --> OWNER
    PROC --> LEASE
    INT --> POLICY
    INT --> LEASE
    PROC --> WIN
    CMD --> LOG
    DIAG --> REDACT
```

核心设计原则：
1. **进程安全**：通过所有权元数据、HMAC 签名租约、路径指纹验证等多重机制确保安全
2. **优雅降级**：看门狗宽限期、修复回退、诊断降级收集等
3. **跨平台一致性**：统一的进程组管理，平台特定的停止策略
4. **可观测性**：完整的诊断系统，从阶段日志到脱敏报告
5. **防御性编程**：poisoned mutex 恢复、symlink 检查、环境变量清理、原子文件写入
