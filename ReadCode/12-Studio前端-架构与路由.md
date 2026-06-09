# Unsloth Studio 前端架构与路由分析

## 1. 应用入口与启动链路

### 1.1 main.tsx — 应用启动入口

`src/main.tsx` 是整个前端应用的启动入口，其启动链路如下：

```
main.tsx
  ├─ polyfill: crypto.randomUUID 兼容性补丁
  ├─ initializeLocale() — 初始化国际化
  ├─ fetchDeviceType() — 获取设备类型（异步）
  └─ createRoot().render(<StrictMode><App /></StrictMode>)
```

**关键细节：**

1. **UUID Polyfill**（第12-30行）：检测 `globalThis.crypto.randomUUID` 是否可用，若不可用则基于 `getRandomValues` 提供一个 v4 UUID 的兼容实现。这确保了在旧版浏览器或特殊运行时中，依赖 UUID 的功能（如会话标识）仍可正常工作。

2. **异步启动**（第39-44行）：应用渲染被推迟到 `fetchDeviceType()` 完成之后。这是一个关键设计——设备类型（mac/windows/linux）决定了 `chatOnly` 模式，而 `chatOnly` 又影响路由守卫的行为。如果不在渲染前获取设备信息，用户可能在首帧看到错误的路由跳转。

3. **StrictMode 包裹**：React 19 的 StrictMode 在开发模式下会双重挂载组件，`useTauriBackend` 等 hook 通过 `mountedRef` 来防止重复初始化。

**应用启动时序图：**

```mermaid
sequenceDiagram
    participant Main as main.tsx
    participant Polyfill as UUID Polyfill
    participant I18n as initializeLocale()
    participant Device as fetchDeviceType()
    participant Store as usePlatformStore
    participant React as React Render

    Main->>Polyfill: 检测 crypto.randomUUID
    alt 不可用
        Polyfill->>Polyfill: 注入 v4 UUID 兼容实现
    end
    Main->>I18n: 初始化国际化
    I18n->>I18n: 读取 localStorage 语言设置
    I18n->>I18n: 设置 document.documentElement.lang
    Main->>Device: 获取设备类型（异步）
    Device->>Store: 写入 deviceType + chatOnly
    Device->>Store: 设置 fetched = true
    Main->>React: createRoot().render()
    React->>React: <StrictMode><App /></StrictMode>
```

### 1.2 app.tsx — 顶层组件

`src/app/app.tsx` 极其精简，仅做一件事：

```tsx
export function App() {
  return <RouterProvider router={router} />;
}
```

它将路由实例 `router` 注入 TanStack Router 的 `RouterProvider`。所有全局状态、Provider、布局逻辑都下沉到路由树的 `__root.tsx` 和 `provider.tsx` 中，保持了入口组件的纯粹性。

### 1.3 TanStack Router 路由定义

`src/app/router.tsx` 使用 TanStack Router 的文件式路由组织方式，将各路由文件导入后构建路由树：

```mermaid
graph TD
    Root["__root.tsx<br/>(RootLayout)"]
    Index["/ → index.tsx<br/>(重定向)"]
    Chat["/chat → chat.tsx<br/>(ChatPage)"]
    Studio["/studio → studio.tsx<br/>(StudioPage, lazy)"]
    Export["/export → export.tsx<br/>(ExportPage, lazy)"]
    DataRecipes["/data-recipes → data-recipes.tsx<br/>(DataRecipesPage, lazy)"]
    DataRecipeId["/data-recipes/$recipeId → data-recipes.$recipeId.tsx<br/>(EditRecipePage, lazy)"]
    Settings["/settings → settings.tsx<br/>(重定向+打开对话框)"]
    Projects["/projects → projects.tsx<br/>(ProjectsPage, lazy)"]
    Login["/login → login.tsx<br/>(LoginPage, lazy)"]
    Onboarding["/onboarding → onboarding.tsx<br/>(WizardLayout, lazy)"]
    ChangePwd["/change-password → change-password.tsx<br/>(ChangePasswordPage, lazy)"]
    GridTest["/grid-test → grid-test.tsx<br/>(GridTestPage)"]

    Root --> Index
    Root --> Chat
    Root --> Studio
    Root --> Export
    Root --> DataRecipes
    Root --> DataRecipeId
    Root --> Settings
    Root --> Projects
    Root --> Login
    Root --> Onboarding
    Root --> ChangePwd
    Root --> GridTest
```

**路由设计要点：**

| 路由 | 守卫 | 加载方式 | 特殊行为 |
|------|------|----------|----------|
| `/` | `requireAuth` | 无组件 | 认证后重定向到 `getPostAuthRoute()` |
| `/chat` | `requireAuth` | 直接导入 | 支持 `thread`/`compare`/`new`/`project` 搜索参数 |
| `/studio` | `requireAuth` | `lazy()` | 训练向导主页面 |
| `/export` | `requireAuth` | `lazy()` | 模型导出 |
| `/data-recipes` | `requireAuth` | `lazy()` | 数据配方列表 |
| `/data-recipes/$recipeId` | `requireAuth` | `lazy()` | 动态路由参数 `recipeId` |
| `/settings` | `requireAuth` | 无组件 | 打开设置对话框后重定向 |
| `/projects` | `requireAuth` | `lazy()` | 项目管理 |
| `/login` | `requireGuest` | `lazy()` | 仅未登录可访问 |
| `/onboarding` | `requireAuth` | `lazy()` | 支持 `redirectTo` 搜索参数 |
| `/change-password` | `requirePasswordChangeFlow` | `lazy()` | 密码修改流程专用 |
| `/grid-test` | `requireAuth` | 直接导入 | 开发/测试用布局网格 |

**懒加载策略**：除 `chat.tsx` 和 `grid-test.tsx` 外，所有路由页面均使用 `React.lazy()` 动态导入，减小首屏包体积。`__root.tsx` 中的 `Suspense` 提供统一的加载回退。

**404 处理**：`router.tsx` 注册了 `defaultNotFoundComponent: DefaultNotFound`，显示树懒吉祥物图片、当前路径和返回 Chat 的按钮，使用 i18n 翻译。

### 1.4 认证守卫体系

`src/app/auth-guards.ts` 实现了三种路由守卫，构成完整的认证状态机：

```mermaid
stateDiagram-v2
    [*] --> 检查会话
    检查会话 --> 有活跃会话: hasAuthToken() || refreshSession()
    检查会话 --> 无活跃会话: 无token

    有活跃会话 --> 检查密码修改要求
    检查密码修改要求 --> /change-password: requires_password_change
    检查密码修改要求 --> 通过: 无需修改密码

    无活跃会话 --> fetchAuthStatus
    fetchAuthStatus --> /login: initialized=true, 无需改密码
    fetchAuthStatus --> /change-password: initialized=false 或 需改密码
```

**三个守卫函数：**

1. **`requireAuth()`**（第45-63行）：保护需要登录的页面。流程：
   - Tauri 桌面端直接放行（认证由 `AppProvider` 中的 `tauriAutoAuth` 处理）
   - Web 端：先检查 `hasActiveSession()`（auth token 或 refresh token），再通过 `fetchAuthStatus()` 同步服务端的密码修改要求
   - 若需改密码则重定向到 `/change-password`，否则重定向到 `/login`

2. **`requireGuest()`**（第65-73行）：保护仅限未登录用户访问的页面（如 `/login`）。Tauri 端直接重定向到 `/chat`；Web 端若已有活跃会话则重定向到 `getPostAuthRoute()`。

3. **`requirePasswordChangeFlow()`**（第75-86行）：保护密码修改流程页面。仅在确实需要修改密码时允许访问，否则根据会话状态重定向。

**`fetchAuthStatus()`** 函数（第26-39行）调用 `/api/auth/status` 获取服务端权威状态，并同步 `localStorage` 中的 `mustChangePassword` 标记。服务端数据优先于本地缓存。

### 1.5 __root.tsx — 根布局与 Chat-Only 守卫

`src/app/routes/__root.tsx` 是路由树的根节点，承担了多项核心职责：

**Chat-Only 模式守卫**（第41-54行）：macOS 设备仅支持 Chat 功能，`CHAT_ONLY_ALLOWED` 白名单定义了允许的路由路径，包括 `/`、`/chat`、`/projects`、`/login`、`/change-password` 以及所有 `/data-recipes` 路径。非白名单路径会被重定向到 `/chat`。

**布局结构**：根据当前路由切换两种布局模式：
- **隐藏导航栏路由**（`/onboarding`、`/login`、`/change-password`）：仅渲染 `<Outlet />`
- **标准布局**：`SidebarProvider` + `AppSidebar` + `SidebarInset` + `Navbar` + 动画过渡的 `<Outlet />`

**文档标题管理**（第83-101行）：通过 `useMatches` 从路由的 `staticData` 中提取 `title` 或 `titleKey`，结合 i18n 翻译后设置为 `document.title`，格式为 `{页面标题} - Unsloth Studio`。

**快捷键**（第103-113行）：`Ctrl/Cmd + ,` 全局快捷键打开设置对话框。

**Chat 状态清理**（第115-120行）：离开 `/chat` 路由时，清除 `activeProjectId` 和 `activeThreadId`。

**路由过渡动画**：使用 `motion/react` 的 `AnimatePresence` + `motion.div` 实现页面切换的淡入淡出效果（150ms）。

## 2. 全局 Provider 体系

### 2.1 AppProvider — 主题与 Tauri 包装

`src/app/provider.tsx` 的 `AppProvider` 组件是全局 Provider 的入口：

```tsx
export function AppProvider({ children }: AppProviderProps) {
  return (
    <ThemeProvider attribute="class" defaultTheme="light">
      <TauriWrapper>
        {children}
      </TauriWrapper>
      <Toaster position="top-right" visibleToasts={2} expand={true} closeButton={true} />
    </ThemeProvider>
  );
}
```

- **ThemeProvider**（`next-themes`）：使用 `class` 策略切换主题，默认浅色模式
- **TauriWrapper**：根据运行环境（Tauri 桌面 vs Web）提供不同的包装逻辑
- **Toaster**（`sonner`）：全局 Toast 通知，右上角定位，最多显示2条

### 2.2 TauriWrapper — 桌面端生命周期管理

`TauriWrapper` 是整个桌面端体验的核心，管理从安装到运行的完整生命周期：

```mermaid
stateDiagram-v2
    [*] --> checking
    checking --> not_installed: 未安装
    checking --> installing: 开始安装
    checking --> installing: managed_stale + can_auto_repair
    installing --> needs_elevation: 需要系统权限
    installing --> install_error: 安装失败
    needs_elevation --> installing: 批准权限
    installing --> starting: 安装完成
    starting --> running: 后端就绪
    running --> stopped: 用户停止
    running --> error: 崩溃
    stopped --> starting: 重试

    checking --> attached_ready: 附加到外部服务器
    checking --> owned_ready: 自有后端已运行
    checking --> external_conflict: 端口冲突
    checking --> managed_ready: 托管安装就绪
```

**窗口管理**（第32-100行）：
- **Setup 窗口**（`showSetupWindow`）：居中显示，用于安装/修复流程
- **App 窗口**（`applyAppWindowLayout`）：首次启动时按显示器尺寸 75% 宽度、黄金比例高度设置，后续启动恢复上次窗口状态（通过 `tauri-plugin-window-state`），最小尺寸 900×600
- **防闪烁**：窗口在布局就绪前保持隐藏，通过 `windowLayoutGenerationRef` 防止竞态条件

**桌面认证**（第227-254行）：后端进入 `running` 状态后，调用 `tauriAutoAuth({ force: true })` 进行自动认证。若认证失败且无明确错误，500ms 后自动重试。

**UI 渲染逻辑**（第265-307行）：
- 后端未就绪时显示 `StartupScreen`（安装进度、日志、错误信息）
- 后端就绪后渲染 `TauriUpdateLayer` + `NativeIntentDrain` + 子路由
- 需要自定义标题栏时（Linux/Windows），包裹 `WindowTitlebar` 组件

**TauriUpdateLayer**（第125-161行）：管理应用更新流程，更新中显示 `UpdateScreen`（进度、日志、错误），有可用更新时显示 `UpdateBanner`。

## 3. 配置系统

### 3.1 环境变量与平台检测

`src/config/env.ts` 实现了平台检测和 `chatOnly` 模式管理：

```typescript
export const env = {
  MODE: import.meta.env.MODE,
  DEV: import.meta.env.DEV,
  PROD: import.meta.env.PROD,
  BASE_URL: import.meta.env.BASE_URL,
} as const;
```

**平台检测链路**：

1. **客户端检测**（`detectLocalPlatform()`，第26-33行）：基于 `navigator.platform` 和 `navigator.userAgent` 判断 Mac/Windows/Linux，作为后端未就绪时的降级方案
2. **服务端确认**（`fetchDeviceType()`，第44-68行）：调用 `/api/health` 获取权威的 `device_type` 和 `chat_only` 信息
3. **Zustand Store**（`usePlatformStore`，第37-42行）：缓存设备类型和 `chatOnly` 状态，`fetched` 标记避免重复请求

**关键设计**：macOS 设备默认被标记为 `chatOnly: true`（因为 Mac 使用 MLX 而非 CUDA，不支持完整的训练功能），后端可以覆盖此默认值。

### 3.2 训练配置

`src/config/training.ts` 定义了训练流程的所有常量和默认值：

**训练步骤**（`STEPS`，第7-38行）：5步向导流程——模型类型 → 模型选择 → 数据集 → 参数配置 → 摘要确认

**模型类型**（`MODEL_TYPES`，第40-65行）：支持 text、vision、audio、embeddings 四种类型

**超参数默认值**（`DEFAULT_HYPERPARAMS`，第108-144行）：
- `epochs: 3`、`contextLength: 2048`、`learningRate: 2e-4`（LoRA 默认）
- `loraRank: 16`、`loraAlpha: 32`、`loraDropout: 0.05`
- `batchSize: 4`、`gradientAccumulation: 8`
- `gradientCheckpointing: "unsloth"`（Unsloth 优化的检查点策略）
- `randomSeed: 3407`（Unsloth 推荐的固定种子）

**学习率策略**（第104-106行）：根据训练方法不同使用不同默认学习率——LoRA: `2e-4`、Full: `2e-5`、CPT: `5e-5`

**优先模型排序**（`applyPriorityOrdering()`，第172-178行）：将 `PRIORITY_TRAINING_MODELS` 列表中的模型置顶，包含 Unsloth 优化版本的 Gemma、Qwen、Llama 等热门模型。

**HF 任务映射**（`MODEL_TYPE_TO_HF_TASK`，第146-151行）：将模型类型映射到 HuggingFace PipelineType，用于模型搜索过滤。

## 4. Hooks 体系

`src/hooks/` 目录包含 17 个自定义 hooks，按功能可分为以下几类：

**Hooks 分类体系：**

```mermaid
graph TD
    Hooks["src/hooks/<br/>17个自定义Hooks"]

    Hooks --> HW["硬件信息"]
    Hooks --> HF["HF搜索"]
    Hooks --> Tauri["Tauri桌面端"]
    Hooks --> UI["UI辅助"]

    HW --> HW1["useGpuInfo<br/>GPU名称/显存"]
    HW --> HW2["useHardwareInfo<br/>硬件+软件版本"]
    HW --> HW3["useGpuUtilization<br/>训练时GPU监控"]

    HF --> HF1["useHfPaginatedSearch<br/>通用分页搜索基础"]
    HF --> HF2["useHfModelSearch<br/>模型搜索+优先排序"]
    HF --> HF3["useHfDatasetSearch<br/>数据集搜索+相关性排序"]
    HF --> HF4["useHfDatasetSplits<br/>数据集子集/分割"]
    HF --> HF5["useHfTokenValidation<br/>HF Token验证"]
    HF --> HF6["useRecommendedModelVram<br/>推荐模型VRAM"]

    Tauri --> T1["useTauriBackend<br/>后端生命周期管理"]
    Tauri --> T2["useTauriUpdate<br/>应用更新管理"]

    UI --> UI1["useDebouncedValue<br/>输入防抖"]
    UI --> UI2["useInfiniteScroll<br/>无限滚动"]
    UI --> UI3["useIsMobile<br/>响应式断点"]
    UI --> UI4["useSidebarPin<br/>侧边栏固定"]
    UI --> UI5["useCollapseScrollLock<br/>滚动锁定"]
    UI --> UI6["useWebUpdateCheck<br/>Web版本检查"]
```

### 4.1 硬件信息 Hooks

| Hook | 数据源 | 缓存策略 | 用途 |
|------|--------|----------|------|
| `useGpuInfo` | `/api/system` | 模块级单例缓存 | GPU 名称、显存总量、系统可用内存 |
| `useHardwareInfo` | `/api/system/hardware` | 模块级单例缓存 | GPU + 软件版本（torch/cuda/transformers/unsloth） |
| `useGpuUtilization` | `/api/train/hardware` | 轮询（10s） | 训练时实时 GPU 利用率、温度、功耗 |

**缓存设计**：`useGpuInfo` 和 `useHardwareInfo` 都使用模块级变量（`cachedGpu`/`cached`）+ `fetchPromise` 实现跨组件共享的单次请求。失败时重置 `fetchPromise` 以允许重试。

**`useGpuUtilization`** 仅在 `enabled=true`（训练进行中）时轮询，停止训练时重置为默认值。

### 4.2 HuggingFace 搜索 Hooks

```mermaid
graph LR
    A[useHfPaginatedSearch] --> B[useHfModelSearch]
    A --> C[useHfDatasetSearch]
    D[useHfDatasetSplits] --> E[datasets-server API]
    F[useHfTokenValidation] --> G[whoAmI API]
    H[useRecommendedModelVram] --> I[cachedModelInfo]
```

**`useHfPaginatedSearch<T>`**（通用分页搜索基础 hook）：
- 接受 `createIter`（创建 AsyncGenerator）和 `mapItem`（映射原始数据）两个工厂函数
- 以 20 条为一批拉取数据，支持 `fetchMore()` 无限滚动
- 使用 `versionRef` 防止过期请求覆盖新结果

**`useHfModelSearch`**（模型搜索）：
- **双阶段迭代器**（`mergedModelIterator`）：先拉取 unsloth 优化模型（前20条），再拉取通用结果并去重
- **发布者检测**：识别 `owner/repo` 格式的查询，将原始发布者的模型钉在 unsloth 结果之后
- **优先模型**（`priorityThenListingIterator`）：空查询时先并行获取优先模型的完整元数据，再展示通用列表
- **平台感知过滤**：Mac 设备排除 GPTQ/AWQ 等 GPU 专用格式；GPU 设备排除 MLX 格式
- **大小估算**：根据 safetensors 的 dtype 分布估算模型体积

**`useHfDatasetSearch`**（数据集搜索）：
- **相关性排序**（`rankDatasetRelevance`）：将数据集分为 boosted/neutral/incompatible 三级
- **模型类型感知**：根据模型类型（text/vision/audio/embeddings）提升相关任务类别的排名
- **预训练数据集过滤**：自动排除预训练标签或大尺寸类别的数据集
- **OCR 过滤**：非 vision 模型排除 OCR/视觉文本数据集
- **精选数据集**（`CURATED_EMPTY_QUERY_DATASET_IDS`）：空查询时按模型类型展示精选数据集列表

**`useHfDatasetSplits`**：调用 HuggingFace datasets-server API 获取数据集的子集和分割信息，支持 gated 数据集的 token 认证，错误消息人性化处理。

**`useHfTokenValidation`**：通过 `whoAmI` API 验证 HF token 有效性，使用 `useDebouncedValue` 做 500ms 防抖。

**`useRecommendedModelVram`**：批量获取推荐模型的参数量，用于在 Chat 模型下拉中显示 VRAM 适配状态。

### 4.3 Tauri 桌面端 Hooks

**`useTauriBackend`**（625行，最复杂的 hook）：
- 管理 11 种后端状态（checking → not-installed → installing → ... → running）
- 监听 12 种 Tauri 事件（install-progress、install-step、server-port 等）
- 实现安装、修复、权限提升、启动、停止等完整生命周期
- 支持附加到外部服务器（`attached_ready`）并定期健康检查
- 使用 `authFailureRef` 处理桌面认证失败

**`useTauriUpdate`**：
- 两阶段更新：先更新后端（backend），再下载安装 Shell（桌面应用本身）
- 支持手动更新模式（`manual_linux_package`），打开 GitHub Release 页面
- Shell 更新失败时尝试恢复后端并提示用户
- 保留最近一次失败详情（`RetainedUpdateFailure`）用于诊断

### 4.4 UI 辅助 Hooks

| Hook | 实现方式 | 用途 |
|------|----------|------|
| `useDebouncedValue` | `setTimeout` | 输入防抖（默认300ms） |
| `useInfiniteScroll` | `IntersectionObserver` | 无限滚动加载触发 |
| `useIsMobile` | `useSyncExternalStore` + `matchMedia` | 响应式断点检测（768px） |
| `useSidebarPin` | `useSyncExternalStore` + localStorage | 侧边栏固定状态 |
| `useCollapseScrollLock` | `scroll` 事件锁定 | 折叠动画期间防止滚动跳动 |
| `useWebUpdateCheck` | `setTimeout` + fetch | Web 端版本更新检查 |

**`useSidebarPin`** 的设计值得注意：它使用 `useSyncExternalStore` + 全局 `listeners` Set 实现跨组件的状态同步，同时监听 `storage` 事件实现多标签页同步。

## 5. 状态管理

### 5.1 Zustand Store 设计

项目使用 Zustand 作为状态管理库，`src/stores/` 目录结构精简：

```
stores/
  index.ts       — 全局 store 导出（当前为空）
  training.ts    — 训练配置 store 别名
```

**`stores/training.ts`** 仅做了一层别名导出：

```typescript
export const useWizardStore = useTrainingConfigStore;
export { useTrainingConfigStore };
```

实际的 store 定义在 `@/features/training` 中，`stores/` 目录作为全局 store 的统一入口。这种设计暗示了 feature-based 的代码组织策略——状态定义靠近使用它的 feature，而 `stores/` 提供跨 feature 的访问点。

### 5.2 平台状态 Store

`src/config/env.ts` 中的 `usePlatformStore` 是另一个 Zustand store：

```typescript
export const usePlatformStore = create<PlatformState>()((_, get) => ({
  deviceType: localDeviceType,
  chatOnly: localDeviceType === "mac",
  fetched: false,
  isChatOnly: () => get().chatOnly,
}));
```

它管理设备类型和 `chatOnly` 状态，`isChatOnly()` 作为派生方法暴露。

### 5.3 外部 Store 模式

多个 hooks 使用 `useSyncExternalStore` 实现非 Zustand 的外部状态管理：
- **`useSidebarPin`**：侧边栏固定状态，基于 localStorage
- **`useIsMobile`**：响应式断点，基于 `matchMedia`
- **`useLocale`**：国际化语言，基于自定义订阅机制

这种模式避免了不必要的重渲染，因为 `useSyncExternalStore` 只在外部状态实际变化时触发更新。

## 6. 类型系统

### 6.1 训练类型定义

`src/types/training.ts` 定义了训练流程的核心类型：

```typescript
export type ModelType = "vision" | "audio" | "embeddings" | "text";
export type TrainingMethod = "qlora" | "lora" | "full" | "cpt";
export type StepNumber = 1 | 2 | 3 | 4 | 5;
export type DatasetSource = "huggingface" | "upload";
export type DatasetFormat = "auto" | "alpaca" | "chatml" | "sharegpt" | "raw";
export type GradientCheckpointing = "none" | "true" | "unsloth" | "mlx";
```

**`WizardState`** 接口（第15-55行）包含 30+ 个字段，覆盖训练向导的完整状态：模型选择、数据集配置、超参数、LoRA 配置、监控设置等。

**`WizardActions`** 接口（第57-101行）为每个状态字段提供 setter 方法，加上 `canProceed()` 和 `reset()` 两个操作方法。

**类型守卫**：`isAdapterMethod()` 判断训练方法是否使用适配器（LoRA/QLoRA/CPT），用于 UI 条件渲染。

### 6.2 类型组织策略

`src/types/index.ts` 当前为空（`export type {}`），表明项目倾向于在 feature 目录内定义类型，而非集中管理。`training.ts` 是少数放在全局 types 目录的类型定义，因为训练配置跨多个 feature 使用。

## 7. 工具库

### 7.1 API 客户端 — api-base.ts

`src/lib/api-base.ts` 实现了 API 基础 URL 管理：

```mermaid
graph TD
    A[detectTauri] -->|是| B[apiBase = 'http://127.0.0.1:8888']
    A -->|否| C[apiBase = '' 空字符串]
    C -->|Vite Dev Proxy| D["/api → http://127.0.0.1:8888"]
    D -->|"/v1 → http://127.0.0.1:8888"| E[后端API]
    D -->|"/seed/*, /preview/*, /validate/*, /tools/*"| F["数据服务 :8004"]
    B --> G[setApiBase 动态设置端口]
```

**关键函数：**
- `detectTauri()`：检测 `__TAURI__` / `__TAURI_INTERNALS__` / `tauri:` 协议
- `setApiBase(port)`：Tauri 后端启动后动态设置端口
- `apiUrl(path)`：拼接完整 URL，已是绝对路径则直接返回
- `resetApiBase()`：重置为初始值

**API 请求流程：**

```mermaid
flowchart LR
    A["调用 API 函数"] --> B["apiUrl(path)<br/>构建完整URL"]
    B --> C{"isTauri?"}
    C -->|是| D["http://127.0.0.1:PORT/api/..."]
    C -->|否| E["/api/...<br/>Vite代理转发"]
    D --> F["添加认证头<br/>Authorization: Bearer token"]
    E --> F
    F --> G["发送 fetch 请求"]
    G --> H{"响应状态"}
    H -->|2xx| I["解析 JSON 响应"]
    H -->|401| J["认证失败<br/>清除会话 → /login"]
    H -->|4xx/5xx| K["错误处理<br/>formatFastapiError"]
    I --> L["返回数据"]
    J --> M["重定向到登录页"]
    K --> N["Toast 提示错误"]
```

### 7.2 VRAM 估算 — vram.ts

`src/lib/vram.ts` 实现了模型 VRAM 需求估算，核心公式：

```
VRAM(GB) = totalParams × bytesPerParam + 1.4 GB
```

| 训练方法 | bytesPerParam | 说明 |
|----------|---------------|------|
| QLoRA | 0.90 | 4-bit 量化，校准值 |
| LoRA | 2.0 | fp16，理论值 |
| Full | 2.0 | fp16，理论值 |
| CPT | 2.0 | fp16 LoRA，理论值 |

**`checkVramFit()`** 将适配结果分为三档：
- `fits`：使用 ≤75% 可用显存
- `tight`：使用 75%-100%
- `exceeds`：超过 100%

**`buildModelVramMap()`** 批量构建模型 ID → VRAM 估算 + 适配状态的映射表。

### 7.3 HF 缓存 — hf-cache.ts

`src/lib/hf-cache.ts` 为 `@huggingface/hub` 的 `modelInfo()` 提供了三层优化：

1. **TTL 缓存**（5分钟）：避免短时间内重复请求同一模型
2. **In-flight 去重**：并发请求同一模型共享一个 Promise
3. **并发限制**（信号量模式，最大3并发）：防止触发 HF API 速率限制

**缓存键设计**（`cacheKey()`，第75-82行）：`{name}::{token后8位}` 或 `{name}::anon`，使用 token 后8位作为指纹而非存储完整密钥。

**匿名缓存填充**（第146-153行）：对于公开模型，认证请求获取的结果会同时写入匿名缓存槽，使无凭证的 VRAM 查询也能命中缓存。

**`primeCacheFromListing()`**：从 `listModels` 结果预填充缓存，仅在不新鲜时写入，避免用列表数据覆盖详情数据。

### 7.4 其他工具

| 模块 | 功能 |
|------|------|
| `toast.ts` | `sonner` 的 re-export |
| `utils.ts` | `cn()` (clsx + twMerge)、`formatCompact()` (数字缩写) |
| `audio-utils.ts` | 音频处理工具 |
| `copy-to-clipboard.ts` | 剪贴板操作 |
| `format-fastapi-error.ts` | FastAPI 错误格式化 |
| `latex.ts` | LaTeX 渲染 |
| `native-notifications.ts` | 原生通知 |
| `open-link.ts` | 链接打开 |
| `tauri-diagnostics.ts` | 诊断信息收集 |

## 8. 国际化系统

### 8.1 架构概览

```mermaid
graph TD
    A[locale-store.ts] -->|subscribe/getSnapshot| B[useLocale hook]
    B --> C[useT hook]
    C --> D[translate 函数]
    D --> E[messages.ts]
    E --> F[locales/en.ts]
    E --> G[locales/zh-CN.ts]
    E --> H[types.ts: MessageKey 类型推导]
```

### 8.2 类型安全的翻译键

`src/i18n/types.ts` 定义了核心类型工具：

- **`MessageTree`**：递归的字符串/嵌套对象结构
- **`MessageKey<T>`**：从消息树自动推导所有可用的点分隔键路径（如 `"shell.notFound.title"`）
- **`DeepPartialMessageTree<T>`**：允许部分翻译的类型

`TranslationKey` 类型（`messages.ts` 第15行）从英文消息树推导：`export type TranslationKey = MessageKey<typeof en>`，确保所有翻译键都有编译时验证。

### 8.3 翻译流程

`translate()` 函数（`messages.ts` 第55-69行）：
1. 先查找当前 locale 的消息
2. 回退到英文消息
3. 英文也不存在时返回键本身（开发模式下打印警告）
4. 使用 `{placeholder}` 模式进行插值替换

### 8.4 Locale Store

`locale-store.ts` 使用手动实现的发布-订阅模式（而非 Zustand），原因是可以与 `useSyncExternalStore` 无缝集成：

- **`initializeLocale()`**：从 localStorage 读取初始语言，设置 `document.documentElement.lang`
- **`setLocale()`**：更新语言并持久化到 localStorage
- **`subscribeLocale()`**：注册订阅者，首个订阅者时启动 `storage` 事件监听（跨标签页同步）
- **`useLocale()`**：基于 `useSyncExternalStore` 的 React hook

支持的语言：`en`（English）和 `zh-CN`（简体中文）。

## 9. 构建配置

### 9.1 Vite 配置

`vite.config.ts` 的关键配置：

```typescript
plugins: [react(), tailwindcss()],
```

**开发代理**（第15-47行）：

| 代理路径 | 目标 | 用途 |
|----------|------|------|
| `/api` | `http://127.0.0.1:8888` | 后端主 API |
| `/v1` | `http://127.0.0.1:8888` | OpenAI 兼容 API |
| `/seed/inspect`、`/seed/preview` | `http://127.0.0.1:8004` | 数据种子服务 |
| `/preview`、`/validate`、`/tools` | `http://127.0.0.1:8004` | 数据预览/验证服务 |

**路径别名**（第49-56行）：`@` → `./src`，以及 `@dagrejs/dagre` 的 CJS 构建产物别名（解决 ESM 兼容问题）。

**构建优化**（第58-62行）：`commonjsOptions.include` 确保 dagre/graphlib 的 CJS 模块正确转换。

### 9.2 依赖分析

**核心框架**：
- React 19.2 + React DOM 19.2
- TanStack Router 1.169.2（类型安全的文件式路由）
- Zustand 5.0.11（轻量状态管理）

**桌面端**：
- `@tauri-apps/api` 2.10 + 6 个 Tauri 插件（clipboard/notification/opener/process/updater/window-state）

**AI/ML 交互**：
- `@assistant-ui/react` 0.12 + `@assistant-ui/core` 0.1 + `assistant-stream` 0.3（Chat UI 框架）
- `@huggingface/hub` 2.9（HF Hub API）

**UI 组件**：
- Radix UI（checkbox/label/select/separator/slot）+ Base UI
- `shadcn` 4.2（组件生成器）
- `lucide-react` + `@hugeicons/react`（图标）
- `motion` 12.34（动画）
- `cmdk` 1.1（命令面板）
- `sonner` 2.0（Toast 通知）
- `react-resizable-panels` 4.6（可调整面板）

**数据可视化**：
- `recharts` 3.7（图表）
- `@xyflow/react` 12.10（流程图/节点编辑器）
- `@dagrejs/dagre` 2.0 + `@dagrejs/graphlib` 3.0（图布局）

**内容渲染**：
- `streamdown` 2.5 + `@streamdown/code` / `math` / `mermaid`（Markdown 流式渲染）
- `katex` 0.16（数学公式）
- `unpdf` 1.4 + `mammoth` 1.11（PDF/DOCX 解析）

**工具库**：
- `dexie` 4.3（IndexedDB）
- `fflate` 0.8（压缩）
- `js-yaml` 4.1（YAML 解析）
- `node-forge` 1.4（加密）
- `canvas-confetti` 1.9（庆祝动画）
- `next-themes` 0.4（主题切换）

**开发工具**：
- TypeScript 5.9、Vite 8.0、ESLint 9、Biome 1.9
- Node.js 要求：`^20.19.0 || >=22.12.0`

## 10. 架构总结

### 10.1 整体架构图

```mermaid
graph TB
    subgraph 入口层
        M[main.tsx] --> AP[App]
        AP --> RP[RouterProvider]
    end

    subgraph 路由层
        RP --> RT[router.tsx: 路由树]
        RT --> Root[__root.tsx: RootLayout]
        Root --> AuthG[auth-guards.ts: 认证守卫]
        Root --> ChatR[/chat]
        Root --> StudioR[/studio]
        Root --> OtherR[其他路由...]
    end

    subgraph Provider层
        Root --> AppProv[AppProvider]
        AppProv --> Theme[ThemeProvider]
        AppProv --> TW[TauriWrapper]
        AppProv --> Toast[Toaster]
        TW --> TUB[useTauriBackend]
        TW --> TUU[useTauriUpdate]
    end

    subgraph 基础设施层
        Config[config/env.ts + training.ts]
        Hooks[hooks/: 17个自定义hooks]
        Stores[stores/: Zustand]
        Types[types/: TypeScript类型]
        Lib[lib/: 工具库]
        I18n[i18n/: 国际化]
    end

    ChatR --> Hooks
    StudioR --> Config
    StudioR --> Hooks
    TW --> Config
    AuthG --> Lib
```

### 10.2 设计特点

1. **双平台架构**：通过 `isTauri` 标志在 Web 和桌面端之间切换行为——认证流程、API 基础 URL、窗口管理、更新机制均不同，但共享同一套 UI 代码。

2. **认证状态机**：三层守卫（`requireAuth`/`requireGuest`/`requirePasswordChangeFlow`）覆盖所有认证场景，服务端状态优先于本地缓存。

3. **渐进式加载**：设备信息在渲染前获取，路由页面懒加载，HF 模型数据分批拉取，VRAM 估算异步计算——处处体现"先展示可用内容，再逐步增强"的理念。

4. **缓存一致性**：HF 缓存使用 TTL + in-flight 去重 + 并发限制的三层策略；平台信息使用 Zustand store + `fetched` 标记；认证状态使用 localStorage + 服务端同步。

5. **类型安全**：TanStack Router 的类型注册（`declare module`）、i18n 的 `MessageKey` 自动推导、训练配置的完整 TypeScript 类型——从路由参数到翻译键到状态字段，全链路类型安全。
