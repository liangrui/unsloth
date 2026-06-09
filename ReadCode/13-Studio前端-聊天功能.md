# Unsloth Studio 前端 - 聊天功能代码分析

## 1. 聊天页面架构

### 1.1 ChatPage 主页面组件

`chat-page.tsx` 是聊天功能的核心入口，导出 `ChatPage` 函数组件。该组件负责整个聊天界面的布局、视图路由和模型管理。

**视图模式（ChatView）**：页面支持三种视图模式，通过 URL 搜索参数驱动：

```typescript
export type ChatView =
  | { mode: "project"; projectId: string }
  | { mode: "single"; threadId?: string; newThreadNonce?: string; projectId?: string | null }
  | { mode: "compare"; pairId: string; projectId?: string | null };
```

- **single 模式**：单线程聊天，支持 Artifacts 侧面板
- **compare 模式**：双模型对比，分为 LoRA 对比（同模型+适配器开关）和通用对比（任意两模型）
- **project 模式**：项目落地页，展示项目内所有对话

**核心数据流**：

```mermaid
graph TD
    A[URL Search Params] --> B[ChatPage]
    B --> C{view.mode?}
    C -->|single| D[SingleContent]
    C -->|compare| E[CompareContent]
    C -->|project| F[ProjectLanding]
    D --> G[ChatRuntimeProvider]
    E --> H[CompareShell + ComparePane x2]
    F --> I[ChatRuntimeProvider + ProjectComposer]
    G --> J[Thread + ArtifactSurface]
    H --> K[SharedComposer]
    B --> L[ChatSettingsPanel]
    B --> M[ModelSelector]
    B --> N[ContextUsageBar]
```

**ChatPage 组件层次结构**：

```mermaid
graph TD
    A[ChatPage] --> B[ChatRuntimeProvider]
    A --> C[ModelSelector]
    A --> D[ChatSettingsPanel]
    A --> E[ContextUsageBar]
    A --> F[ThreadSidebar]

    B --> G{视图模式}
    G -->|single| H[SingleContent]
    G -->|compare| I[CompareContent]
    G -->|project| J[ProjectLanding]

    H --> K[Thread 消息列表]
    H --> L[ArtifactSurface]
    H --> M[SharedComposer]

    I --> N[CompareShell]
    N --> O[ComparePane 左]
    N --> P[ComparePane 右]
    N --> Q[SharedComposer]

    J --> R[ProjectComposer]
    J --> S[项目对话列表]

    K --> T[AssistantMessage]
    K --> U[UserMessage]
    T --> V[ReasoningBlock]
    T --> W[ToolCallBlock]
```

**SingleContent 组件**（`chat-page.tsx:193-350`）：使用 `ResizablePanelGroup` 实现聊天线程与 Artifact 面板的可调整布局。Artifact 面板默认占 38%，通过 `requestAnimationFrame` 实现平滑的展开/收起动画，动画时长 260ms。

**CompareContent 组件**（`chat-page.tsx:382-795`）：根据是否为 LoRA 对比分为两条路径：
- `LoraCompareContent`：快速路径，同一模型同时生成 base/lora 两条流
- `GeneralCompareContent`：通用路径，任意两模型顺序加载后生成

**模型选择逻辑**（`handleCheckpointChange`，`chat-page.tsx:1554-1766`）：当用户切换模型时，区分本地模型和外部提供商模型，分别处理推理能力（reasoning capabilities）、工具支持（web search / code execution / image generation）等状态更新。

### 1.2 ChatRuntimeProvider 运行时 Provider

`runtime-provider.tsx` 是聊天运行时的核心 Provider，基于 `@assistant-ui/react` 的 `useRemoteThreadListRuntime` 构建。

**架构层次**：

```mermaid
graph TD
    A[ChatRuntimeProvider] --> B[AssistantRuntimeProvider]
    B --> C[ActiveThreadSync]
    B --> D[ThreadBackendAutosave]
    B --> E[CancelRegistrar]
    B --> F[ThreadAutoSwitch / ThreadNewChatSwitch]
    B --> G[children]
    A --> H[useRemoteThreadListRuntime]
    H --> I[createStudioDbAdapter]
    H --> J[useRuntimeHook]
    J --> K[useLocalRuntime]
    K --> L[createOpenAIStreamAdapter]
    K --> M[useStudioRuntimeAdapters]
```

**createStudioDbAdapter**（`runtime-provider.tsx:600-753`）：实现了 `unstable_RemoteThreadListAdapter` 接口，提供线程的 CRUD 操作和自动标题生成。关键方法：
- `fetch(remoteId)` → 从存储获取线程
- `list()` → 按条件列出线程
- `generateTitle(remoteId, messages)` → 使用当前模型生成对话标题，带去重保护（`inflightTitleByKey`）

**附件适配器体系**（`runtime-provider.tsx:82-406`）：通过 `CompositeAttachmentAdapter` 组合六种附件处理器：

| 适配器 | 支持格式 | 处理方式 |
|--------|---------|---------|
| `VisionImageAdapter` | JPEG/PNG/WebP/GIF | Base64 DataURL 编码，20MB 上限 |
| `PDFAttachmentAdapter` | application/pdf | unpdf 提取文本 |
| `TextAttachmentAdapter` | .txt/.py/.json 等 80+ 扩展名 | 原文包裹在 `<attachment>` 标签 |
| `HtmlAttachmentAdapter` | text/html | DOMParser 剥离 script/style 提取文本 |
| `DocxAttachmentAdapter` | .docx | mammoth 提取原始文本 |
| `OpenDocumentAttachmentAdapter` | .ods/.odt | 异步进度式读取 |

**ThreadBackendAutosave**（`runtime-provider.tsx:1129-1228`）：监听 `thread.runStart` 和 `thread.runEnd` 事件，将线程数据自动同步到后端存储。使用 `saveChainRef` 串行化写入操作避免竞态条件。

## 2. 消息编辑器

### 2.1 SharedComposer 实现

`shared-composer.tsx` 实现了聊天消息编辑器，同时服务于单聊和对比模式。

**核心状态**：

```typescript
const [text, setText] = useState("");           // 输入文本
const [running, setRunning] = useState(false);   // 是否正在生成
const [comparing, setComparing] = useState(false); // 是否正在对比
const [pendingImages, setPendingImages] = useState<PendingImage[]>([]); // 待发送图片
const [pendingAudio, setPendingAudio] = useState<{name: string; base64: string} | null>(null); // 待发送音频
const [isComposing, setIsComposing] = useState(false); // IME 输入法状态
```

**IME 输入法处理**（`shared-composer.tsx:148-156`）：针对 CJK 输入法做了特殊处理，设置 `IME_STUCK_TIMEOUT_MS = 2500` 的看门狗定时器，解决 Chrome on WSL 不触发 `compositionend` 的问题。

**Pill 按钮系统**：编辑器底部提供多种功能切换按钮：

```mermaid
graph LR
    A[+ 菜单] --> B[Add photos & files]
    A --> C[Web search]
    A --> D[Code]
    A --> E[Images]
    A --> F[Canvas]
    A --> G[MCP]
    A --> H[Compare chat]
    A --> I[Projects]
    
    J[Think 按钮] --> K[reasoning_effort 模式: 下拉选择级别]
    J --> L[enable_thinking 模式: 开关切换]
```

**Kimi 互斥逻辑**（`shared-composer.tsx:551-555`）：Kimi 的 `$web_search` 内置工具要求 `thinking=disabled`，因此 Search 和 Think 按钮互斥——开启一个自动关闭另一个。

**发送流程**（`send()` 函数，`shared-composer.tsx:745-973`）：

1. 检查 IME 状态和输入有效性
2. 对比模式验证两个面板都有模型
3. 组装消息内容（图片 Base64 + 音频 + 文本）
4. 通用对比模式：顺序加载每个模型 → 生成 → 等待完成
5. LoRA 对比模式：同时向两个 handle 发送

**CompareHandle 接口**（`shared-composer.tsx:90-100`）：

```typescript
export interface CompareHandle {
  append: (content: CompareMessagePart[]) => void;
  appendMessage: (content: CompareMessagePart[]) => void;
  startRun: () => void;
  cancel: () => void;
  isRunning: () => boolean;
  waitForRunEnd: () => Promise<void>;
}
```

通过 `CompareHandlesContext` 在对比面板间共享 handle 引用，`RegisterCompareHandle` 组件在挂载时注册 handle、卸载时清除。

## 3. 对话管理

### 3.1 ThreadSidebar 侧边栏

`thread-sidebar.tsx` 实现了左侧对话列表侧边栏，使用 shadcn/ui 的 Sidebar 组件体系。

**核心功能**：
- `useChatSidebarItems` hook 获取侧边栏项目列表
- `deleteChatItem` 处理删除操作，自动切换到新对话
- 支持三种视图的导航：single / compare / project

### 3.2 ProjectsPage 项目管理

`projects-page.tsx` 提供项目列表页面，支持：
- 搜索过滤（`query` 状态）
- 排序模式切换（activity / name）
- 创建项目（`createChatProject`）
- 重命名项目（`renameChatProject`）
- 删除项目（`deleteChatProject`）

**ProjectRecord 数据结构**（`types.ts:19-28`）：

```typescript
export interface ProjectRecord {
  id: string;
  name: string;
  instructions?: string;
  rootPath?: string | null;
  sandboxPath?: string | null;
  archived: boolean;
  createdAt: number;
  updatedAt: number;
}
```

## 4. API 层

### 4.1 chat-api.ts API 调用

`chat-api.ts` 封装了所有与后端通信的 API 函数，统一使用 `authFetch` 进行鉴权请求。

**核心 API 函数**：

| 函数 | 端点 | 功能 |
|------|------|------|
| `listModels()` | `/api/models/list` | 列出可用模型 |
| `loadModel(payload)` | `/api/inference/load` | 加载模型 |
| `validateModel(payload)` | `/api/inference/validate` | 验证模型 |
| `unloadModel(payload)` | `/api/inference/unload` | 卸载模型 |
| `streamChatCompletions(payload, signal)` | `/v1/chat/completions` | SSE 流式聊天 |
| `listChatThreads(args)` | `/api/chat/threads` | 列出对话线程 |
| `saveChatThread(thread)` | `/api/chat/threads` | 保存线程 |
| `saveChatMessage(message)` | `/api/chat/threads/:id/messages/:id` | 保存消息 |
| `batchListChatMessages(threadIds)` | `/api/chat/messages:batch` | 批量获取消息 |

**SSE 流式解析**（`streamChatCompletions`，`chat-api.ts:668-744`）：手动解析 SSE 事件流，支持三种自定义事件类型：
- 标准 OpenAI chat chunk
- `tool_status`：工具执行状态更新
- `tool_start` / `tool_end`：工具调用开始/结束事件

**错误处理**（`parseJsonOrThrow`）：统一解析 FastAPI 的 `detail` 字段和通用 `message` 字段，通过 `formatFastApiDetail` 格式化错误信息。

**聊天消息完整请求时序**：

```mermaid
sequenceDiagram
    participant 用户 as 用户输入
    participant SC as SharedComposer
    participant RP as ChatRuntimeProvider
    participant CA as chat-adapter
    participant API as chat-api.ts
    participant 后端 as /v1/chat/completions
    participant Store as chat-runtime-store
    participant UI as 消息列表UI

    用户->>SC: 输入消息 + 点击发送
    SC->>SC: 校验IME状态与输入有效性
    SC->>RP: append() 提交消息内容
    RP->>CA: run({messages, abortSignal})
    CA->>CA: 解析本地/外部模型类型
    CA->>CA: 构建OpenAI请求体(参数+工具+推理配置)
    CA->>API: streamChatCompletions(payload, signal)
    API->>后端: POST /v1/chat/completions (SSE)
    后端-->>API: SSE事件流开始
    API-->>CA: 逐块返回SSE chunks
    CA->>CA: 解析reasoning_content / tool_status / tool_start&end
    CA->>Store: 更新contextUsage / runningByThreadId
    CA-->>RP: assistant-stream 内容流
    RP-->>UI: 响应式渲染消息
    后端-->>API: SSE事件流结束 [DONE]
    API-->>CA: 流结束
    CA-->>RP: run完成
    RP->>RP: 触发thread.runEnd事件
    RP->>RP: ThreadBackendAutosave自动保存
```

### 4.2 chat-adapter.ts 适配器模式

`chat-adapter.ts` 实现了 `@assistant-ui/react` 的 `ChatModelAdapter` 接口，是连接 UI 层和 API 层的桥梁。

**createOpenAIStreamAdapter** 函数创建适配器，核心 `run` 方法流程：

```mermaid
sequenceDiagram
    participant UI as assistant-ui
    participant Adapter as chat-adapter
    participant API as /v1/chat/completions
    participant Store as chat-runtime-store

    UI->>Adapter: run({messages, abortSignal})
    Adapter->>Adapter: 解析外部/本地模型
    Adapter->>Adapter: 构建 OpenAI 请求体
    Adapter->>API: streamChatCompletions(payload, signal)
    API-->>Adapter: SSE chunks
    Adapter->>Adapter: 解析 reasoning_content / tool calls
    Adapter->>Store: 更新 contextUsage / runningByThreadId
    Adapter-->>UI: assistant-stream 内容
```

**请求构建**：适配器根据模型类型（本地 vs 外部提供商）构建不同的请求体，包括：
- 推理参数（temperature, top_p, max_tokens 等）
- 工具配置（web_search, code_execution, image_generation）
- 推理模式（enable_thinking / reasoning_effort）
- 提示缓存配置（prompt caching, cache TTL）

## 5. Artifacts 系统

Artifacts 系统用于展示代码执行结果和 HTML 渲染，支持两种展示面：

- **panel**：聊天区域右侧的可调整面板（`SingleContent` 中的 `ResizablePanel`）
- **overlay**：全屏覆盖层（用于对比模式）

**ArtifactSurface 组件**（`artifacts/artifact-surface.tsx`）：根据 artifact 类型渲染不同内容：
- 代码执行结果
- HTML 内容渲染（iframe sandbox）
- 图片展示

**状态管理**（`artifacts/store.ts`）：使用 `useChatArtifactsStore` 管理：
- `openArtifact(artifact, options)` - 打开 artifact
- `closeArtifactSurface()` - 关闭展示面
- `resetArtifacts()` - 重置所有 artifacts
- `useSelectedChatArtifact()` - 获取当前选中的 artifact

## 6. 外部提供商

### 6.1 external-providers.ts 提供商管理

`external-providers.ts` 定义了外部提供商的完整管理体系。

**ExternalProviderConfig 接口**（`external-providers.ts:5-38`）：

```typescript
export interface ExternalProviderConfig {
  id: string;
  providerType: string;        // openai, anthropic, gemini 等
  name: string;                // 显示名称
  baseUrl: string;             // 提供商 API 基础 URL
  models: string[];            // 用户启用的模型 ID
  availableModels?: string[];  // 缓存的可用模型列表
  enablePromptCaching?: boolean;
  promptCacheTtl?: "5m" | "1h";
  isReasoningModel?: boolean;  // vLLM 推理模型标记
  openaiContainerTtlMinutes?: number;
  createdAt: number;
  updatedAt: number;
}
```

**模型 ID 编码**：外部模型使用 `external::<providerId>::<modelId>` 格式编码到 `checkpoint` 字段，通过 `buildExternalModelId` / `parseExternalModelId` 进行编解码。

**自定义提供商预设**（`CUSTOM_PROVIDER_PRESETS`）：

| 预设 | providerType | 默认 Base URL |
|------|-------------|---------------|
| llama.cpp | `llama_cpp` | `http://localhost:8080/v1` |
| vLLM | `vllm` | `https://my-vllm-server.com/v1` |
| Ollama | `ollama` | `http://localhost:11434/v1` |

**API Key 存储**：使用 localStorage 存储提供商 API Key（`unsloth_chat_external_provider_keys`），键为 provider ID。支持自动清理已删除提供商的 Key。

**连接启用控制**：`connectionsEnabled` 开关（存储在 `unsloth_chat_connections_enabled`）控制是否启用所有外部连接。关闭时自动切换回本地模型。

### 6.2 provider-capabilities.ts 能力检测

`provider-capabilities.ts` 实现了精细的提供商能力矩阵，用于动态调整 UI 展示。

**ProviderCapabilities 接口**：

```typescript
export interface ProviderCapabilities {
  temperature: boolean;
  topP: boolean;
  topK: boolean;
  minP: boolean;
  repetitionPenalty: boolean;
  presencePenalty: boolean;
}
```

**提供商能力矩阵**（部分）：

| 提供商 | temperature | topP | topK | minP | repetitionPenalty | presencePenalty |
|--------|:-----------:|:----:|:----:|:----:|:-----------------:|:--------------:|
| openai | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |
| anthropic | ✓ | ✓ | ✓ | ✗ | ✗ | ✗ |
| gemini | ✓ | ✓ | ✓ | ✗ | ✗ | ✓ |
| kimi | ✗ | ✗ | ✗ | ✗ | ✗ | ✓ |
| openrouter | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| custom/vllm/ollama | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

**推理能力检测**（`getExternalReasoningCapabilities`）：根据提供商类型和模型 ID 解析推理能力，返回 `ExternalReasoningCapabilities`：

```typescript
export interface ExternalReasoningCapabilities {
  supportsReasoning: boolean;
  reasoningStyle: "enable_thinking" | "reasoning_effort";
  reasoningAlwaysOn: boolean;
  supportsReasoningOff: boolean;
  reasoningEffortLevels: readonly ("none"|"minimal"|"low"|"medium"|"high"|"max"|"xhigh")[];
}
```

**内置工具能力检测**：

- `providerSupportsBuiltinWebSearch(providerType, modelId, baseUrl)` — OpenAI / Anthropic / OpenRouter / Kimi / Gemini
- `providerSupportsBuiltinCodeExecution(providerType, modelId, baseUrl)` — Anthropic Claude 4.x / OpenAI gpt-5.5 / Gemini
- `providerSupportsBuiltinImageGeneration(providerType, modelId, baseUrl)` — OpenAI gpt-5.x / Gemini Nano Banana
- `providerSupportsBuiltinWebFetch(providerType)` — 仅 Anthropic

**提供商能力检测流程**：

```mermaid
flowchart LR
    A[检测模型ID] --> B{本地 or 外部?}
    B -->|本地| C[默认能力集]
    B -->|外部| D[解析providerType]

    D --> E[推理能力检测]
    E --> E1{providerType?}
    E1 -->|openai| E2[reasoning_effort 风格]
    E1 -->|anthropic| E3[enable_thinking 风格]
    E1 -->|gemini| E4[reasoning_effort 风格]
    E1 -->|其他| E5[不支持推理]

    D --> F[内置工具检测]
    F --> F1{providerType + modelId}
    F1 -->|openai + gpt-5.x| F2[Web搜索 + 图片生成]
    F1 -->|anthropic + claude-4.x| F3[代码执行 + Web获取]
    F1 -->|gemini| F4[Web搜索 + 代码执行 + 图片生成]
    F1 -->|kimi| F5[仅Web搜索]
    F1 -->|其他| F6[无内置工具]

    D --> G[最大Token限制]
    G --> G1{模型前缀匹配}
    G1 -->|deepseek| G2[384000 tokens]
    G1 -->|gpt-5.5-pro| G3[128000 tokens]
    G1 -->|默认| G4[按提供商默认值]

    E & F & G --> H[合并为完整能力配置]
    H --> I[更新UI展示与请求参数]
```

**最大输出 Token 限制**（`getExternalMaxOutputTokens`）：按提供商和模型前缀匹配，如 DeepSeek 系列上限 384000，OpenAI gpt-5.5-pro 上限 128000。

## 7. 状态管理

### 7.1 chat-runtime-store.ts

使用 Zustand 创建的核心运行时状态 store，管理聊天功能的全部运行时状态。

**关键状态字段**：

```typescript
interface ChatRuntimeState {
  // 模型相关
  params: InferenceParams;           // 推理参数
  models: ChatModelSummary[];        // 可用模型列表
  loras: ChatLoraSummary[];          // LoRA 列表
  modelLoading: boolean;             // 模型加载状态
  activeGgufVariant: string | null;  // GGUF 变体
  
  // 线程相关
  activeThreadId: string | null;     // 当前活跃线程
  runningByThreadId: Record<string, boolean>; // 各线程运行状态
  
  // 推理控制
  supportsReasoning: boolean;
  reasoningEnabled: boolean;
  reasoningStyle: ReasoningStyle;
  reasoningEffort: ReasoningEffort;
  reasoningEffortLevels: readonly ReasoningEffort[];
  
  // 工具控制
  supportsTools: boolean;
  supportsBuiltinWebSearch: boolean;
  supportsBuiltinCodeExecution: boolean;
  supportsBuiltinImageGeneration: boolean;
  toolsEnabled: boolean;
  codeToolsEnabled: boolean;
  imageToolsEnabled: boolean;
  
  // 上下文使用
  contextUsage: ContextUsage | null;
  ggufContextLength: number | null;
  
  // 设置面板
  settingsPanelOpen: boolean;
  settingsHydrated: boolean;
}
```

**设置持久化**：通过 `loadChatSettingsWithLegacyImport` / `savePersistedChatSettingsPatch` 将设置持久化到 localStorage，支持从旧版 Dexie 数据库迁移。

### 7.2 external-providers-store.ts

简洁的 Zustand store，管理外部提供商列表和连接开关：

```typescript
interface ExternalProvidersState {
  providers: ExternalProviderConfig[];
  connectionsEnabled: boolean;
  setProviders: (providers: ExternalProviderConfig[]) => void;
  setConnectionsEnabled: (enabled: boolean) => void;
}
```

每次 `setProviders` 调用时自动通过 `saveExternalProviders` 同步到 localStorage。

### 7.3 db.ts IndexedDB 数据库

使用 Dexie.js 管理 IndexedDB，作为旧版浏览器端聊天存储（已被 `studio.db` 后端存储取代，保留只读用于一次性导入）。

**数据库结构**：

```typescript
db.version(1).stores({
  threads: "id, modelType, pairId, archived, createdAt",
  messages: "id, threadId, createdAt",
});
```

**useLiveQuery Hook**（`db.ts:52-70`）：封装 Dexie 的 `liveQuery` 为 React 响应式状态，使用 `querierRef` 避免内联函数导致的重复订阅。

## 8. MCP 集成

### 8.1 chat-mcp-servers-dialog.tsx

MCP（Model Context Protocol）服务器配置对话框，支持注册远程（HTTP）和本地（stdio 命令）MCP 服务器。

**McpServerConfig 类型**（来自 `api/mcp-servers-api.ts`）：

```typescript
type McpServerConfig = {
  id: string;
  display_name: string;
  url: string;
  headers?: Record<string, string>;
  use_oauth?: boolean;
  is_enabled: boolean;
};
```

**视图状态机**：

```mermaid
stateDiagram-v2
    [*] --> list: 打开对话框
    list --> create: 点击 Add server
    list --> edit: 点击编辑按钮
    create --> list: 保存/取消
    edit --> list: 保存/取消
```

**地址验证**（`isValidAddress`，`chat-mcp-servers-dialog.tsx:76-92`）：
- HTTP(S) URL：验证协议和 URL 有效性
- stdio 命令：任何非 URL 文本视为本地命令

**HeadersEditor 组件**（`chat-mcp-servers-dialog.tsx:94-176`）：动态键值对编辑器，根据地址类型切换：
- HTTP 服务器 → "Custom headers"（如 Authorization）
- stdio 服务器 → "Environment variables"（环境变量）

**核心操作**：
- `testConnection()` → `testMcpServer()` — 测试连接并返回工具数量
- `submitForm()` → `createMcpServer()` / `updateMcpServer()` — 创建或更新
- `toggleEnabled()` — 乐观更新开关状态，失败时回滚
- `refreshTools()` → `refreshMcpServerTools()` — 刷新服务器工具列表

### 8.2 MCP API 层

`api/mcp-servers-api.ts` 提供 MCP 服务器的 CRUD API：

| 函数 | 功能 |
|------|------|
| `listMcpServers()` | 列出所有 MCP 服务器 |
| `createMcpServer(config)` | 创建新服务器 |
| `updateMcpServer(id, config)` | 更新服务器配置 |
| `deleteMcpServer(id)` | 删除服务器 |
| `testMcpServer(config)` | 测试连接 |
| `refreshMcpServerTools(id)` | 刷新工具列表 |

## 9. 聊天设置面板

### 9.1 ChatSettingsPanel

`chat-settings-sheet.tsx` 实现了右侧设置面板，使用可折叠分区（`CollapsibleSection`）组织各项设置。

**分区结构**：

```mermaid
graph TD
    A[ChatSettingsPanel] --> B[Model 分区]
    A --> C[Preset 分区]
    A --> D[Provider 分区]
    A --> E[Code Execution 分区]
    A --> F[System Prompt 分区]
    A --> G[Sampling 分区]
    A --> H[Tools 分区]
    
    B --> B1[Context Length 滑块]
    B --> B2[KV Cache Dtype 选择]
    B --> B3[Speculative Decoding 选择]
    B --> B4[Chat Template 编辑器]
    
    C --> C1[Preset 下拉选择]
    C --> C2[保存/删除按钮]
    
    G --> G1[Temperature 滑块]
    G --> G2[Top P 滑块]
    G --> G3[Top K 滑块]
    G --> G4[Min P 滑块]
    G --> G5[Max Tokens 滑块]
```

**NumericValueInput 组件**（`chat-settings-sheet.tsx:161-233`）：可点击编辑的数值输入框，默认外观像文本，聚焦时切换为原始数值并全选。提交时通过 `snapToStep` 对齐步长，支持 Escape 回滚。

**Preset 系统**：支持内置预设和自定义预设，通过 `preset-policy.ts` 管理预设的增删改查。预设修改状态通过 `activePresetSource` 追踪（`builtin-default` / `custom` / `modified`）。

**提供商特定 UI**：
- Anthropic：显示 Prompt caching 开关和 Cache TTL 选择（5分钟/1小时）
- OpenAI：显示 Code Execution 配置和 Fast mode 开关
- 本地 GGUF 模型：显示 Context Length、KV Cache Dtype、Speculative Decoding

## 10. 提供商连接管理

### 10.1 ChatProvidersDialog

`chat-providers-dialog.tsx` 实现了提供商连接管理对话框，支持添加、编辑、测试和删除连接。

**两页式布局**：列表页 → 表单页，使用 `AnimatePresence` + `motion.div` 实现平滑过渡动画。

**模型加载模式**：

| 模式 | 说明 | 提供商 |
|------|------|--------|
| `curated` | 精选模型列表 + 手动输入 | Anthropic, OpenAI |
| 远程目录 | 从 `/v1/models` 加载 + 可选手动输入 | Ollama, vLLM, OpenRouter |
| 纯手动 | 仅手动输入模型 ID | llama.cpp |

**模型过滤**（`pruneProviderModelIds`）：按提供商类型过滤模型 ID：
- Anthropic：移除带日期后缀的快照 ID
- OpenAI：移除已弃用模型（gpt-5.3）
- OpenRouter：移除排除列表中的模型

**后端同步**（`syncFromBackend`）：打开对话框时自动同步后端提供商配置，监听 `focus` 和 `visibilitychange` 事件实现跨标签页同步。

## 11. 类型系统

### 11.1 核心类型定义

`types.ts` 定义了聊天功能的核心数据类型：

```typescript
export type ModelType = "base" | "lora" | "model1" | "model2";

export interface ThreadRecord {
  id: string;
  title: string;
  modelType: ModelType;
  modelId?: string;
  pairId?: string;
  projectId?: string | null;
  archived: boolean;
  createdAt: number;
  openaiCodeExecContainerId?: string | null;     // OpenAI 代码执行容器
  anthropicCodeExecContainerId?: string | null;   // Anthropic 代码执行容器
}

export interface MessageRecord {
  id: string;
  threadId: string;
  parentId?: string | null;  // 支持分支对话
  role: ThreadMessage["role"];
  content: ThreadMessage["content"];
  attachments?: ThreadMessage["attachments"];
  metadata?: Record<string, unknown>;
  createdAt: number;
}
```

**容器 ID 持久化**：`ThreadRecord` 中的 `openaiCodeExecContainerId` 和 `anthropicCodeExecContainerId` 用于跨轮次复用代码执行容器，避免每次对话都创建新容器。当容器过期时，后端发送 `container_invalidated` 事件，前端清除对应字段。

## 12. 整体架构总结

```mermaid
graph TB
    subgraph UI层
        CP[ChatPage]
        TS[ThreadSidebar]
        SC[SharedComposer]
        CSP[ChatSettingsPanel]
        CPD[ChatProvidersDialog]
        CMD[ChatMcpServersDialog]
        PP[ProjectsPage]
    end
    
    subgraph 运行时层
        CRP[ChatRuntimeProvider]
        CA[chat-adapter.ts]
        ASA[assistant-stream]
    end
    
    subgraph API层
        CAPI[chat-api.ts]
        PAI[providers-api.ts]
        MSA[mcp-servers-api.ts]
        CSA[chat-settings-api.ts]
        OCA[openai-containers.ts]
    end
    
    subgraph 状态层
        CRS[chat-runtime-store]
        EPS[external-providers-store]
        DB[db.ts - Dexie]
    end
    
    subgraph 能力层
        EP[external-providers.ts]
        PC[provider-capabilities.ts]
    end
    
    subgraph 存储层
        CHS[chat-history-storage.ts]
        CSS[chat-settings-storage.ts]
        LS[localStorage]
    end
    
    CP --> CRP
    CP --> SC
    CP --> CSP
    CP --> EP
    CP --> PC
    
    CRP --> CA
    CRP --> CRS
    CA --> CAPI
    CA --> EP
    CA --> PC
    
    CPD --> PAI
    CPD --> EPS
    CMD --> MSA
    
    CRS --> CSS
    CRS --> CHS
    EPS --> EP
    EP --> LS
    
    CAPI --> CHS
    CHS --> DB
```

**数据流核心路径**：用户输入 → SharedComposer → CompareHandle.append() → ChatRuntimeProvider → chat-adapter 构建 OpenAI 请求 → streamChatCompletions SSE 流 → assistant-stream 解析 → UI 渲染 → ThreadBackendAutosave 持久化。

**设计亮点**：
1. **提供商能力矩阵**：通过 `provider-capabilities.ts` 精细控制 UI 展示，避免向不支持某参数的提供商发送无效请求
2. **IME 兼容**：SharedComposer 的看门狗定时器机制解决了 WSL+Chrome 的 IME 卡死问题
3. **乐观更新**：MCP 服务器开关使用乐观更新策略，失败时自动回滚
4. **容器复用**：代码执行容器 ID 持久化到 ThreadRecord，跨轮次复用减少资源消耗
5. **跨标签同步**：提供商对话框监听 `visibilitychange` 事件，实现多标签页间的配置同步
