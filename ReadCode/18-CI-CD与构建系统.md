# Unsloth CI/CD 与构建系统分析

## 1. CI/CD 体系概览

Unsloth 项目构建了一套多层防御的 CI/CD 体系，覆盖从代码提交到桌面应用发布的完整生命周期。整个体系以 GitHub Actions 为核心平台，围绕"快速反馈、严格门禁、供应链安全"三大原则设计。

### 1.1 工作流分类

项目共有 **26 个** GitHub Actions 工作流文件，按功能可分为以下六大类：

| 类别 | 工作流 | 触发条件 | 核心职责 |
|------|--------|----------|----------|
| 核心测试 | `consolidated-tests-ci.yml` | PR + push | 多版本矩阵的 CPU 测试套件 |
| 代码质量 | `lint-ci.yml` | 每个 PR | 全仓库多语言静态检查 |
| Studio CI | `studio-backend-ci.yml`, `studio-frontend-ci.yml` | 路径过滤 PR | 后端/前端构建与测试 |
| 冒烟测试 | `studio-*-smoke.yml` (8个), `wheel-smoke.yml` | 路径过滤 PR | 各平台端到端验证 |
| 安全审计 | `security-audit.yml`, `lockfile-audit.yml` | PR + 定时 | 多语言供应链扫描 |
| 发布 | `release-desktop.yml` | 手动触发 | 跨平台桌面应用构建与签名 |
| 其他 | `mlx-ci.yml`, `version-compat-ci.yml`, `stale.yml` 等 | 各异 | MLX/版本兼容/维护 |

### 1.2 整体 CI/CD 流程

```mermaid
flowchart TD
    A[开发者提交 PR] --> B{路径过滤}
    B -->|unsloth/studio/tests| C[Core CI]
    B -->|所有 PR| D[Lint CI]
    B -->|studio/backend| E[Backend CI]
    B -->|studio/frontend| F[Frontend CI]
    B -->|依赖清单| G[Security Audit]
    B -->|lockfile| H[Lockfile Audit]
    
    C --> C1[3x transformers/TRL 矩阵]
    C --> C2[llama.cpp 构建]
    D --> D1[Python AST + ruff]
    D --> D2[Shell/YAML/JSON 解析]
    E --> E1[Python 3.10-3.13 矩阵]
    F --> F1[TypeScript 类型检查 + 构建]
    G --> G1[pip/npm/cargo 审计]
    G --> G2[OSV/Semgrep/TruffleHog]
    
    C1 & C2 & D1 & D2 & E1 & F1 & G1 & G2 & H --> I{所有检查通过?}
    I -->|是| J[允许合并]
    I -->|否| K[阻止合并]
    
    L[手动触发] --> M[Release Desktop]
    M --> M1[版本验证]
    M1 --> M2[macOS/Windows/Linux 构建]
    M2 --> M3[代码签名 + 公证]
    M3 --> M4[发布更新通道]
```

### 1.3 关键设计原则

1. **路径过滤触发**：大部分工作流通过 `paths` 过滤器仅在相关文件变更时触发，避免浪费 CI 资源
2. **并发控制**：所有工作流配置 `concurrency` + `cancel-in-progress: true`，同一 PR 的重复推送自动取消旧运行
3. **SHA 固定**：所有 GitHub Actions 使用 40 字符 SHA 引用而非可变标签，防止供应链攻击（如 litellm 1.82.7 事件中 Trivy action 标签被劫持）
4. **CPU-only 策略**：核心测试在 `ubuntu-latest` 上运行，通过 GPU 欺骗机制（`tests/conftest.py`）模拟 CUDA 环境

---

## 2. 核心测试 CI：consolidated-tests-ci.yml

这是项目最复杂、最关键的工作流，名称为 `Core`，负责验证 unsloth 核心库和 unsloth_zoo 在多种依赖版本组合下的正确性。

### 2.1 触发策略

```yaml
on:
  pull_request:
    paths:
      - 'unsloth/**'
      - 'unsloth_cli/**'
      - 'studio/**'
      - 'tests/**'
      - 'pyproject.toml'
  push:
    branches: [main, pip]
  workflow_dispatch:
    inputs:
      unsloth_zoo_ref:
        description: 'unsloth_zoo git ref to test against'
        default: 'main'
```

支持手动指定 `unsloth_zoo_ref`，便于测试 unsloth_zoo 特定分支的兼容性。

### 2.2 矩阵策略

工作流使用 3 组 `(transformers, TRL)` 版本组合的矩阵：

| 矩阵 ID | transformers 版本 | TRL 版本 | 测试意图 |
|---------|-------------------|---------|---------|
| `t4576-trl0latest` | `4.57.6` | `>=0.18.2,<1.0.0` | 旧版 transformers + TRL 0.x 兼容性 |
| `tlatest5-trl1latest` | `>=5,<6` | `>=1,<2` | 最新上游版本漂移检测 |
| `pyproject` | 从 `pyproject.toml` 动态解析 | 从 `pyproject.toml` 动态解析 | 项目声明的默认版本 |

`fail-fast: false` 确保每个矩阵单元独立运行，一个版本的失败不会取消其他版本——因为不同版本间的漂移信号需要独立观察。

下图展示了核心测试 CI 的矩阵策略与三层测试流程：

```mermaid
flowchart LR
    A[触发: PR/push] --> B{矩阵策略 fail-fast=false}
    B -->|矩阵1| C1[t4576-trl0latest<br/>transformers 4.57.6<br/>TRL >=0.18.2]
    B -->|矩阵2| C2[tlatest5-trl1latest<br/>transformers >=5<br/>TRL >=1]
    B -->|矩阵3| C3[pyproject<br/>动态解析版本]

    C1 & C2 & C3 --> D[环境准备]
    D --> D1[安装 unsloth_zoo]
    D1 --> D2[安装指定版本依赖]

    D2 --> E[漂移检测层]
    E --> E1[import_fixes 漂移<br/>18个检测器]
    E --> E2[公共 API 表面<br/>9个检测器]
    E --> E3[回调签名漂移]

    E1 & E2 & E3 --> F[功能测试层]
    F --> F1[Bucket-A CPU 测试]
    F --> F2[unsloth_zoo pytest]
    F --> F3[compiler test_apply_fused_lm_head]

    F1 & F2 & F3 --> G[深度验证层]
    G --> G1[静态符号检查]
    G --> G2[运行时 patch_* 验证]
    G --> G3[编译器缓存不变量]
    G --> G4[全模型编译扫描<br/>~383个模型]
    G --> G5[TRL Trainer + MoE]
```

### 2.3 关键环境变量

```yaml
env:
  PROTOCOL_BUFFERS_PYTHON_IMPLEMENTATION: python  # 绕过 protobuf C++ 实现的兼容性检查
  PYTHONPATH: ${{ github.workspace }}/studio       # 使 studio 包可导入
  UNSLOTH_COMPILE_DISABLE: '1'                     # 禁用编译，加速测试
  UNSLOTH_IS_PRESENT: '1'                          # 满足 unsloth_zoo 的导入前置条件
```

### 2.4 测试步骤详解

工作流包含 **12 个测试步骤**，形成从浅到深的验证层次：

```mermaid
flowchart LR
    S1[Sanity 收集] --> S2[import_fixes 漂移检测]
    S2 --> S3[公共 API 表面检测]
    S3 --> S4[回调签名漂移]
    S4 --> S5[Bucket-A CPU 测试]
    S5 --> S6[unsloth_zoo pytest]
    S6 --> S7[compiler test_apply_fused_lm_head]
    S7 --> S8[静态检查: TRL/transformers 符号]
    S8 --> S9[运行时 patch_* 调用]
    S9 --> S10[编译器缓存不变量]
    S10 --> S11[全模型编译扫描]
    S11 --> S12[TRL Trainer 发现 + MoE 覆盖]
```

**漂移检测器**（步骤 2-4）是这套 CI 的核心创新：

- `test_import_fixes_drift.py`：18 个漂移检测器，每个对应 `unsloth/import_fixes.py` 中的一个 `fix_*` / `patch_*` 函数。检测上游库（protobuf、datasets、TRL、transformers、peft、triton 等）的 API 漂移
- `test_public_api_surface.py`：9 个检测器，保护 unsloth 自身的公共 API（`FastLanguageModel`、`FastVisionModel` 等）不被意外重命名
- `test_callback_signature_drift.py`：检测回调函数的参数签名不匹配问题

**全模型编译扫描**（步骤 11）是最重量级的测试：遍历 `transformers.models.*` 下所有模型包（约 383 个），对每个调用 `unsloth_compile_transformers`，验证生成的缓存文件可解析、可导入。已知有 27 个模型在 transformers 5.x 上编译失败，被记录在 `KNOWN_BROKEN_COMPILE` 集合中；任何新出现的失败会导致 CI 红灯。

### 2.5 llama.cpp 独立作业

`llama-cpp-smoke` 作业从矩阵中拆分出来，因为 llama.cpp 的 cmake 构建与 `(transformers, TRL)` 版本无关，每个矩阵单元重复构建浪费约 14 分钟。独立运行一次即可覆盖。

---

## 3. 代码质量 CI：lint-ci.yml

`Lint CI` 工作流对全仓库进行多语言静态检查，**每个 PR 都触发**（无路径过滤），因为每个步骤都在秒级完成。

### 3.1 检查项一览

| 步骤 | 语言/格式 | 检查方式 | 门禁级别 |
|------|----------|---------|---------|
| Python AST/syntax | Python | `compileall -q -j 0` | 硬门禁 |
| ruff check | Python | `ruff check` (E9/F63/F7/F82) | 硬门禁 |
| import-hoist 自测 | Python | `verify_import_hoist.py --self-test` | 硬门禁 |
| import-hoist PR 检查 | Python | `verify_import_hoist.py --before --after` | 硬门禁 |
| 调试器残留 | Python | AST 扫描 `breakpoint()`/`pdb.set_trace()` | 硬门禁 |
| 许可证头漂移 | Python | 扫描 SPDX/Apache/GNU 标记 | 信息性 |
| Shell 解析 | Shell | `bash -n` | 硬门禁 |
| YAML 解析 | YAML | `yaml.safe_load_all` | 硬门禁 |
| JSON 解析 | JSON | `json.loads` | 硬门禁 |
| codespell 拼写 | 全部 | `codespell` | 信息性 |
| shellcheck | Shell | `shellcheck -e SC1090,SC2034` | 信息性 |
| ruff format 漂移 | Python | `ruff format --check` | 信息性 |

### 3.2 import-hoist 验证器

`verify_import_hoist.py` 是一个**作用域感知的 LEGB 解析器**，专门捕获 ruff 和 pyflakes 都会遗漏的两类 bug：

1. **悬空别名**：`from a import b as _b` 被提升为 `from a import b`，但残留的 `_b` 引用现在解析为空
2. **重命名冲突**：`_b -> b` 静默指向了同作用域中已有的另一个 `b` 对象

在 PR 模式下，它对比 base 分支和 HEAD 的每个修改文件，构建完整的 LEGB 作用域模型（函数、类、lambda、推导式、global/nonlocal、参数、海象运算符、星号导入），解析每个名称加载的绑定，然后比较。

### 3.3 调试器残留检测

使用 AST 而非正则表达式检测，避免注释中的 `# breakpoint()` 产生误报。扫描所有 `.py` 文件中的 `breakpoint()` 调用和 `pdb.set_trace()` / `ipdb.set_trace()` 调用。

---

## 4. 桌面版发布：release-desktop.yml

这是项目最复杂的发布工作流，负责跨平台构建、代码签名和自动更新通道管理。

### 4.1 发布流程

```mermaid
flowchart TD
    A[手动触发: 输入版本号] --> B[prepare-version]
    B --> B1[验证 SemVer 格式]
    B1 --> B2[解析 MIN_DESKTOP_BACKEND_VERSION]
    B2 --> B3[验证 PyPI 包已发布]
    B3 --> B4[验证 Studio stamp]
    B4 --> B5[防止更新通道降级]
    
    B5 --> C[build 矩阵]
    C --> C1[macOS Apple Silicon]
    C --> C2[Linux x64]
    C --> C3[Windows x64]
    
    C1 --> D1[Apple 证书导入 + 公证]
    C2 --> D2[Linux 依赖安装]
    C3 --> D3[Azure Trusted Signing]
    
    D1 & D2 & D3 --> E[tauri-action 构建]
    E --> F[publish-updater-channel]
    F --> F1[验证 latest.json]
    F1 --> F2[防止通道降级]
    F2 --> F3[上传 desktop-latest]
```

下图展示了桌面版发布的完整时序流程，从手动触发到更新通道发布的各阶段交互：

```mermaid
sequenceDiagram
    participant Dev as 开发者
    participant GH as GitHub Actions
    participant PV as prepare-version
    participant Build as build 矩阵
    participant Sign as 代码签名
    participant Pub as publish-updater-channel

    Dev->>GH: 手动触发 (输入版本号)
    GH->>PV: 启动版本验证
    PV->>PV: 校验 SemVer 格式
    PV->>PV: 解析 MIN_DESKTOP_BACKEND_VERSION
    PV->>PV: 轮询 PyPI 确认包已发布 (最多5次)
    PV->>PV: 验证 Studio stamp
    PV->>PV: 检查更新通道降级

    PV-->>Build: 验证通过，启动构建
    par 并行构建三平台
        Build->>Sign: macOS Apple Silicon
        Sign->>Sign: Apple 证书导入 + 公证
    and
        Build->>Sign: Linux x64
        Sign->>Sign: Tauri 签名密钥
    and
        Build->>Sign: Windows x64
        Sign->>Sign: Azure Trusted Signing
    end

    Sign-->>Pub: 构建签名完成
    Pub->>Pub: 下载 latest.json
    Pub->>Pub: 验证三平台完整性
    Pub->>Pub: 验证 URL 指向版本化 release
    Pub->>Pub: 再次降级保护检查
    Pub->>Pub: 上传至 desktop-latest 通道
    Pub-->>Dev: 发布完成通知
```

### 4.2 版本验证

`prepare-version` 作业执行严格的版本验证：

- **SemVer 格式校验**：拒绝日期格式版本号（如 `2026.5.3`），要求 `v0.1.39-beta` 格式
- **PyPI 包验证**：轮询 PyPI API 确认指定版本的 unsloth 已发布，最多重试 5 次
- **Studio stamp 验证**：调用 `scripts/stamp_studio_release.py --verify-dist` 确认 wheel/sdist 中嵌入了正确的版本标记
- **更新通道降级保护**：比较新版本与 `desktop-latest` 通道的当前版本，拒绝降级

### 4.3 跨平台代码签名

| 平台 | 签名方式 | 证书来源 |
|------|---------|---------|
| macOS | Apple Developer ID + 公证 | `APPLE_CERTIFICATE` secret + `security import` |
| Windows | Azure Trusted Signing | `AZURE_CLIENT_ID` / `AZURE_CLIENT_SECRET` 等 secrets |
| Linux | Tauri 签名密钥 | `TAURI_SIGNING_PRIVATE_KEY` secret |

### 4.4 更新通道管理

非草稿发布会推进 `desktop-latest` 更新通道：

1. 从版本化 release 下载 `latest.json`
2. 验证 `latest.json` 包含三个必需平台（`darwin-aarch64`、`linux-x86_64`、`windows-x86_64`）
3. 验证所有 URL 指向版本化 release（而非 `/releases/latest/`）
4. 再次执行降级保护
5. 上传 `latest.json` 到 `desktop-latest` release

---

## 5. Studio CI

### 5.1 后端 CI（studio-backend-ci.yml）

包含两个作业：

**pytest 矩阵**：在 Python 3.10/3.11/3.12/3.13 上运行 `studio/backend/tests/`，约 831 个测试通过。排除了需要真实 GPU 或 llama.cpp 进程的测试。

**Repo tests (CPU)**：自动发现 `tests/` 目录下的 CPU 可运行测试（约 760 个通过）。使用 `tests/conftest.py` 的 GPU 欺骗机制在 CPU runner 上模拟 CUDA 环境。关键设计：

- `--ignore=tests/qlora` / `tests/saving` / `tests/utils` / `tests/sh`：排除需要真实 GPU/权重的目录
- 硬件欺骗测试单独运行（`test_hardware_dispatch_matrix.py`、`test_is_mlx_dispatch_gate.py`），因为它们修改 `hardware.py` 的模块全局变量
- Shell 安装器测试运行 `tests/sh/` 下的 5 个子集

### 5.2 前端 CI（studio-frontend-ci.yml）

前端 CI 的检查链路：

```mermaid
flowchart LR
    A[assistant-ui 精确版本锁定] --> B[Lockfile 供应链审计]
    B --> C[npm ci]
    C --> D[工作树不变验证]
    D --> E[依赖移除安全检查]
    E --> F[TypeScript 类型检查]
    F --> G[Vite 构建]
    G --> H[unstable_Provider 检测]
    H --> I[包大小预算 75MB]
    I --> J[Biome 检查]
```

**关键防护**：

- **assistant-ui 精确版本锁定**：`@assistant-ui/*` 和 `assistant-stream` 必须精确版本（无 `^`/`~`），因为 0.x 版本的 minor 更新是 SemVer-major 破坏性变更——2026.5.1 的聊天历史 bug 正是 `^0.12.19` 静默解析到 `0.12.28` 导致的
- **unstable_Provider 检测**：在构建产物中搜索 `unstable_Provider:` 调用点，超过 3 个命中（assistant-ui 内部贡献的上限）即判定为 2026.5.1 回归
- **依赖移除安全检查**：`check_frontend_dep_removal.py` 对比 PR 的 `package.json` 变更，确认每个被移除的依赖不再被源码引用

---

## 6. 冒烟测试

项目为 Studio 桌面应用配置了 **8 个冒烟测试**工作流，按平台和功能维度划分：

| 工作流 | 平台 | 测试内容 |
|--------|------|---------|
| `studio-api-smoke.yml` | Linux | 后端 API 端点 |
| `studio-ui-smoke.yml` | Linux | UI 渲染 |
| `studio-update-smoke.yml` | Linux | 自动更新 |
| `studio-tauri-smoke.yml` | Linux | Tauri 框架 |
| `studio-inference-smoke.yml` | Linux | 推理功能 |
| `studio-mac-*.yml` (3个) | macOS | API/UI/更新/推理 |
| `studio-windows-*.yml` (3个) | Windows | API/UI/更新/推理 |

### 6.1 Wheel 冒烟测试（wheel-smoke.yml）

这是阻止 2026.5.1 有缺陷发布的关键工作流：

1. **构建前端**：`npm ci` + `npm run build`
2. **构建 wheel/sdist**：`python -m build`
3. **Wheel 内容健全性检查**：
   - ✅ `package-lock.json` 已包含
   - ✅ `studio/frontend/dist/index.html` 已包含
   - ✅ 无 `node_modules` 泄漏
   - ✅ 无 `bun.lock` 泄漏
   - ✅ 主 bundle 中 `unstable_Provider` 命中数 < 4
4. **后端导入冒烟**：在干净 venv 中安装 wheel，验证 `from studio.backend.main import app` 成功

### 6.2 MLX CI（mlx-ci.yml）

在 **macos-14**（M1 Apple Silicon）上运行，这是 CI 中唯一使用真实 Apple 硬件的工作流：

- 验证 `unsloth._IS_MLX` 在真实 Apple Silicon 上为 `True`
- 导入所有 MLX-only 模块（`mlx_loader`、`mlx_trainer`、`mlx_compile` 等）
- 运行 7 步真实 LoRA 训练 + 3 种格式导出（LoRA/merged_16bit/GGUF）+ 冷启动重载验证
- Studio 预构建 llama.cpp 安装 + GGUF 推理

---

## 7. 安全审计

### 7.1 综合安全审计（security-audit.yml）

这是项目最全面的安全工作流，包含 **6 个作业**：

```mermaid
flowchart TD
    subgraph advisory_audit[advisory-audit 作业]
        A1[pip-audit] --> A2[Lockfile 供应链审计]
        A2 --> A3[npm audit]
        A3 --> A4[cargo audit]
        A4 --> A5[OSV-Scanner]
        A5 --> A6[Semgrep]
        A6 --> A7[TruffleHog]
        A7 --> A8[CycloneDX SBOM]
        A8 --> A9[Actions pin 验证]
        A9 --> A10[Hash-pin 验证]
    end
    
    subgraph pip_scan[pip-scan-packages 3分片]
        B1[hf-stack] 
        B2[studio]
        B3[extras]
    end
    
    subgraph npm_scan[npm-scan-packages]
        C1[npm tarball 扫描]
    end
    
    subgraph trigger_lint[workflow-trigger-lint]
        D1[pull_request_target 检测]
        D2[缓存投毒检测]
    end
    
    subgraph sec_tests[tests-security]
        E1[安全回归测试]
    end
    
    subgraph npm_prov[npm-provenance]
        F1[签名审计]
        F2[新 install-script 检测]
    end
```

**advisory-audit 作业**的核心特点：

- **step-security/harden-runner**：使用 eBPF 出站防火墙，`egress-policy: block` 模式，仅允许白名单端点（PyPI、npmjs.org、crates.io 等）
- **Trivy 被故意排除**：litellm 1.82.7 事件中，攻击者重写了 `aquasecurity/trivy-action` 的 76/77 个标签指向恶意代码。OSV-Scanner 替代了 Trivy 的 CVE 覆盖
- **OSV-Scanner 二进制校验**：下载后验证 SHA-256，校验失败硬失败，下载失败软跳过
- **Semgrep**：使用 `p/supply-chain` + `p/python` + `p/javascript` + `p/security-audit` 规则包，捕获设计缺陷类漏洞
- **CycloneDX SBOM**：为每个 requirements 文件生成 SBOM，支持下游消费者审计

**pip-scan-packages 作业**：3 分片矩阵并行下载+扫描所有 PyPI 归档，不执行任何安装钩子。`scan_packages.py` 检测武器化 `.pth` 文件、凭据窃取器、混淆载荷、安装时投递器等模式。硬编码了已知恶意版本黑名单（如 `guardrails-ai==0.10.1`、`mistralai==2.4.6`、`lightning==2.6.2/2.6.3`）。

**npm-scan-packages 作业**：`scan_npm_packages.py` 直接从 `registry.npmjs.org` 下载 tarball（不经过 `npm install`），验证 lockfile integrity hash，在沙箱中解压并扫描：
- 生命周期脚本（preinstall/install/postinstall/prepare）中获取+执行外部代码
- C2/数据外泄主机
- 凭据窃取引用
- 已知 IOC 文件名（`router_init.js`、`tanstack_runner.js` 等）
- 混淆形状（Function/eval + base64 blob）

**workflow-trigger-lint 作业**：拒绝 `pull_request_target` 触发器和共享缓存键，防止 TanStack GHSA-g7cv-rxg3-hmpx 类攻击。

### 7.2 Lockfile 审计（lockfile-audit.yml）

轻量级（约 30 秒）的 lockfile 结构审计，与 `security-audit.yml` 分离以在每次 lockfile 变更时快速反馈：

- **npm lockfile**：验证 `resolved` URL 来源（必须为 `registry.npmjs.org`）、`integrity` 字段存在、已知 IOC 字符串
- **Cargo.lock**：验证 `source` 字段来源（必须为 `crates.io`）、已知 cargo IOC 字符串

下图展示了安全审计流水线从多维度扫描到最终报告的完整流程：

```mermaid
flowchart TD
    A[PR / 定时触发] --> B{安全审计流水线}

    B --> C[pip 扫描]
    C --> C1[pip-audit 漏洞检测]
    C --> C2[scan_packages.py<br/>3分片并行扫描]
    C2 --> C2a[hf-stack 分片]
    C2 --> C2b[studio 分片]
    C2 --> C2c[extras 分片]
    C2a & C2b & C2c --> C3[恶意模式检测<br/>.pth/凭据/混淆/投递器]

    B --> D[npm 扫描]
    D --> D1[npm audit]
    D --> D2[scan_npm_packages.py<br/>直接下载 tarball]
    D2 --> D3[SHA-512 integrity 验证]
    D3 --> D4[安全解压 + IOC 扫描]

    B --> E[Lockfile 审计]
    E --> E1[npm: resolved URL + integrity]
    E --> E2[Cargo: source 来源验证]
    E --> E3[IOC 字符串检测]

    B --> F[综合扫描]
    F --> F1[OSV-Scanner CVE 检测]
    F --> F2[Semgrep 代码分析]
    F --> F3[TruffleHog 密钥检测]
    F --> F4[CycloneDX SBOM 生成]

    C1 & C3 & D1 & D4 & E1 & E2 & E3 & F1 & F2 & F3 & F4 --> G{发现漏洞?}
    G -->|是| H[阻止合并 / 发出告警]
    G -->|否| I[审计通过]
```

---

## 8. 构建脚本

### 8.1 stamp_studio_release.py

Studio 版本标记与验证工具。核心功能：

- **版本解析优先级**：`UNSLOTH_STUDIO_RELEASE_VERSION` 环境变量 → `GITHUB_REF_NAME`（tag 触发）→ `git describe --exact-match` → 无版本（dev 模式）
- **原子写入**：`_atomic_write_text` 使用 `tempfile.mkstemp` + `os.fsync` + `os.replace`，确保崩溃后文件不会损坏
- **发布验证**：`--verify-dist` 模式检查 wheel/sdist 中的 `_studio_release_build.py` 是否包含正确版本
- **脏工作树保护**：`--require-release` 模式拒绝从脏的 tag checkout 发布

下图展示了 `stamp_studio_release.py` 的版本解析优先级与打标流程：

```mermaid
flowchart TD
    A[stamp_studio_release.py 启动] --> B{版本解析}

    B -->|优先级1| C{UNSLOTH_STUDIO_RELEASE_VERSION<br/>环境变量存在?}
    C -->|是| D[使用环境变量版本]
    C -->|否| E{GITHUB_REF_NAME<br/>为 tag?}
    E -->|是| F[提取 tag 版本]
    E -->|否| G{git describe<br/>--exact-match?}
    G -->|是| H[提取 git tag 版本]
    G -->|否| I[无版本 → dev 模式]

    D & F & H --> J{--require-release 模式?}
    J -->|是| K{工作树是否干净?}
    K -->|否| L[❌ 拒绝: 脏工作树保护]
    K -->|是| M[原子写入版本文件]
    J -->|否| M

    I --> N[跳过版本标记]

    M --> O[_atomic_write_text]
    O --> O1[tempfile.mkstemp 创建临时文件]
    O1 --> O2[写入版本内容]
    O2 --> O3[os.fsync 强制刷盘]
    O3 --> O4[os.replace 原子替换]

    O4 --> P{--verify-dist 模式?}
    P -->|是| Q[检查 wheel/sdist 中<br/>_studio_release_build.py]
    Q --> Q1{版本标记正确?}
    Q1 -->|是| R[✅ 验证通过]
    Q1 -->|否| S[❌ 验证失败]
    P -->|否| T[完成]
```

### 8.2 scan_packages.py

PyPI 包预安装扫描器，由 litellm 1.82.7 供应链攻击事件驱动开发：

- **不安装，只下载**：通过 PyPI JSON API 获取元数据，下载 sdist/wheel 归档并检查内容
- **`--with-deps` 传递扫描**：不仅扫描直接依赖，还扫描整个传递依赖树
- **恶意模式检测**：武器化 `.pth` 文件、凭据窃取、混淆载荷、安装时投递器
- **硬编码黑名单**：`BLOCKED_PYPI_VERSIONS` 字典记录已公开确认的恶意版本
- **纯标准库**：不引入第三方依赖，避免扫描器自身成为供应链风险

### 8.3 scan_npm_packages.py

npm 侧的内容扫描器，与 `scan_packages.py` 互补：

- **直接从 registry 下载**：绕过 `npm install`，不执行任何生命周期脚本
- **SHA-512 integrity 验证**：在解压前验证 lockfile 中的 integrity hash
- **安全解压**：拒绝符号链接、绝对路径、路径穿越、设备文件；单文件/总大小/成员数上限
- **IOC 扫描**：已知恶意文件名、C2 主机、凭据引用、混淆形状

### 8.4 lockfile_supply_chain_audit.py

Lockfile 结构审计，在 `npm ci` / `cargo fetch` **之前**运行：

- npm：验证 resolved URL 来源、integrity 字段、IOC 字符串
- Cargo：验证 source 字段来源、IOC 字符串
- 退出码 0/1/2 分别表示无发现/有发现/内部错误

### 8.5 enforce_kwargs_spacing.py

Python 代码格式化后处理器，处理 ruff 无法覆盖的格式化需求：

- 关键字参数 `=` 两侧加空格
- 修剪冗余 `pass` 语句
- 合并相邻同行字符串字面量
- 规范化函数签名尾随逗号（≥3 参数+默认值 → 每行一个参数）
- 折叠短多行 assert 到单行

### 8.6 run_ruff_format.py

三阶段格式化管道：预处理（`enforce_kwargs_spacing.py --pre`）→ `ruff format` → 后处理（`enforce_kwargs_spacing.py`）。确保 ruff 的格式化与自定义 kwarg 间距规则协调一致。

### 8.7 verify_import_hoist.py

作用域感知的导入提升/别名重命名验证器，构建完整的 LEGB 作用域模型检测悬空别名和重命名冲突。支持 `--self-test` 模式运行 8 个负面控制用例。

### 8.8 verify_comment_only_diff.py

确定性注释/docstring-only 验证器：对比两个 git ref 的文件，确认 diff 是否仅涉及注释和 docstring。对 `.py` 文件使用 AST 解析（剥离 docstring 后比较 `ast.unparse` 输出），对 `.yml` 文件使用 `yaml.safe_load` 比较。

### 8.9 check_frontend_dep_removal.py

前端依赖移除安全守卫：对比 `package.json` 变更，确认每个被移除的依赖不再被源码引用，且无法通过新 lockfile 的传递路径解析。

### 8.10 notebook_validator.py

Notebook 静态+轻量动态验证器，支持 6 个子命令（`drift`/`convert`/`lint`/`exceptions`/`api`/`all`），捕获 Colab 环境中的 torch/peft/transformers 版本兼容性问题。

### 8.11 notebook_to_python.py

Jupyter notebook 到 Python 脚本转换器，将 IPython 魔术命令转换为纯 Python（`!cmd` → `subprocess.run`，`%cd` → `os.chdir` 等）。仅允许从 `_ALLOWED_NOTEBOOK_HOSTS` 下载 notebook。

---

## 9. 预提交配置

### 9.1 .pre-commit-config.yaml

```yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.15.15
    hooks:
      - id: ruff
        args: [--fix, --exit-non-zero-on-fix]
        exclude: '\.ipynb$'
  - repo: local
    hooks:
      - id: ruff-format-with-kwargs
        name: Ruff format with kwarg spacing
        entry: scripts/run_ruff_format.py
        language: python
        types: [python]
        exclude: '(chat_templates|ollama_template_mappers|_auto_install|mapper)\.py$'
        additional_dependencies:
          - ruff==0.6.9
```

两个 hook 构成代码质量门禁：

1. **ruff**：使用 `--fix --exit-non-zero-on-fix` 自动修复并在有修复时失败，排除 `.ipynb` 文件
2. **ruff-format-with-kwargs**（本地 hook）：调用 `scripts/run_ruff_format.py` 三阶段管道，排除模板/映射器文件

### 9.2 .pre-commit-ci.yaml

```yaml
ci:
  autofix_prs: true
  autofix_prs_limit: 5
  autoupdate_schedule: monthly
  autoupdate_commit_msg: "chore: pre-commit autoupdate"
```

配置 pre-commit.ci 自动修复 PR（上限 5 个文件），每月自动更新 hook 版本。

---

## 10. 依赖管理

### 10.1 Dependabot 配置

项目配置了 **5 个依赖生态系统**的自动更新：

| 生态系统 | 目录 | 版本更新 | 安全更新 | 冷却期 |
|---------|------|---------|---------|--------|
| github-actions | `/` | 每周 | 是 | 7 天 |
| npm | `/studio/backend/core/data_recipe/oxc-validator` | 每周 | 是 | 7 天（minor/patch 3 天） |
| pip | `/` | 每周（上限 5 PR） | 是 | 7 天 |
| cargo | `/studio/src-tauri` | 每周 | 是 | 7 天（minor/patch 3 天） |
| npm | `/studio/frontend` | **禁止**（`open-pull-requests-limit: 0`） | 是 | 7 天 |

关键设计决策：

- **前端版本更新被禁止**：`open-pull-requests-limit: 0` 阻止 Dependabot 为前端依赖创建版本更新 PR。原因：前端依赖树庞大，lockfile 是权威固定源，且 `.npmrc` 中的 `min-release-age=7` 已在安装时阻止新鲜 tarball
- **安全更新始终流通**：`applies-to: security-updates` 的分组确保安全公告不受 `open-pull-requests-limit` 限制
- **分组策略**：每个生态系统分两个组（常规 + security），安全更新批量合并减少 PR 噪音
- **冷却期**：`default-days: 7` 确保不会立即拉取刚发布的版本（降低供应链攻击窗口）

### 10.2 build.sh 构建脚本

`build.sh` 是 PyPI/Studio 发布的入口脚本，执行以下流程：

1. **前端构建**：清理旧 dist → 处理 Tailwind v4 的 `.gitignore` 冲突 → bun/npm 安装 → Vite 构建 → CSS 大小验证（>100KB）
2. **清理旧产物**：删除 `build/`、`dist/`、`*.egg-info`
3. **版本标记**：调用 `stamp_studio_release.py`，`publish` 模式使用 `--require-release`
4. **构建 wheel/sdist**：`python -m build`
5. **发布验证**：`publish` 模式调用 `stamp_studio_release.py --verify-dist`
6. **上传 PyPI**：`publish` 模式调用 `twine upload dist/*`

CSS 大小验证（第 1 步）是一个实用的防护：如果 Tailwind 的 oxide 扫描器被 `.gitignore` 阻止扫描源文件，CSS 会异常小（<100KB），构建立即失败。

### 10.3 CODEOWNERS

代码所有者配置覆盖了关键模块的审查要求：

- **核心模型**：`/unsloth/models/loader.py` 由 `@danielhanchen` + `@mmathew23` 审查
- **RL 训练器**：`/unsloth/models/rl.py` 由 `@Datta0` + `@pluesclues` + `@danielhanchen` 审查
- **MoE 内核**：`/unsloth/kernels/moe/*.py` 由 `@Datta0` 审查
- **Studio 前端**：`/studio/frontend/` 由 `@Shine1i` + `@rolandtannous` + `@Manan17` 审查
- **Notebook 数据**：`/scripts/data/colab_*.txt` 由 `@danielhanchen` + `@shimmyshimmer` 审查（覆盖更宽泛的 `/scripts/` 规则）

---

## 总结

Unsloth 的 CI/CD 体系体现了从 2026 年多次供应链安全事件中汲取的深刻教训：

1. **litellm 1.82.7 事件**催生了 `scan_packages.py`、`scan_npm_packages.py`、`lockfile_supply_chain_audit.py` 等预安装扫描工具，以及 Trivy 的故意排除
2. **2026.5.1 发布事故**催生了 `wheel-smoke.yml` 的 wheel 内容健全性检查和 `unstable_Provider` 回归检测
3. **TanStack GHSA 事件**催生了 `lint_workflow_triggers.py` 对 `pull_request_target` 和缓存投毒的检测
4. **Trivy action 标签劫持**催生了全仓库的 SHA 固定策略和 Actions pin 验证器

整个体系形成了"快速反馈（Lint CI ~5min）→ 深度验证（Core CI ~35min）→ 安全审计（Security Audit ~25min）→ 发布门禁（Release Desktop）"的四层防御纵深，确保代码从提交到用户手中的每一步都有自动化守护。
