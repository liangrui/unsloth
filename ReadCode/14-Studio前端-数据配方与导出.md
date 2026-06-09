# Unsloth Studio 前端：数据配方与导出功能分析

## 目录

1. [数据配方页面（data-recipes）](#1-数据配方页面data-recipes)
2. [配方工作室（recipe-studio）](#2-配方工作室recipe-studio)
3. [导出功能（export）](#3-导出功能export)
4. [内置学习配方](#4-内置学习配方)

---

## 1. 数据配方页面（data-recipes）

### 1.1 模块概览

数据配方模块位于 `features/data-recipes/`，是用户管理本地配方工作流的入口。它提供了配方列表浏览、学习配方模板选择、以及配方编辑的页面级组件。

```mermaid
graph TD
    A[DataRecipesPage] -->|新建空配方| B[createRecipeDraft]
    A -->|选择学习配方| C[openLearningRecipe]
    A -->|打开已有配方| D[EditRecipePage]
    D --> E[RecipeStudioPage]
    B --> F[recipes-db Dexie]
    C --> F
    D --> F
    F -->|IndexedDB 持久化| G[unsloth-data-recipes]
```

### 1.2 类型定义

**文件**: `types.ts`

核心类型 `RecipeRecord` 定义了配方的持久化结构：

```typescript
type RecipeRecord = {
  id: string;
  name: string;
  payload: RecipePayload;        // 来自 recipe-studio 的完整配方数据
  createdAt: number;
  updatedAt: number;
  learningRecipeId?: string;     // 关联的学习配方 ID
  learningRecipeTitle?: string;  // 关联的学习配方标题
};
```

`SaveRecipeInput` 是写入操作的输入类型，`id` 为可选字段——当 `id` 为空时表示新建，否则为更新。

### 1.3 数据持久化层

**文件**: `data/recipes-db.ts`

使用 **Dexie**（IndexedDB 封装库）实现本地持久化：

- **数据库**: `unsloth-data-recipes`，版本 1，索引字段 `id, name, updatedAt, createdAt`
- **内存缓存**: `recentRecipeCache`（`Map<string, RecipeRecord>`），用于避免异步读取延迟

关键函数：

| 函数 | 作用 |
|------|------|
| `listRecipes()` | 按 `updatedAt` 降序返回所有配方 |
| `getRecipe(id)` | 按 ID 获取单个配方 |
| `saveRecipe(input)` | 创建或更新配方，自动生成 `id`（`crypto.randomUUID()`）和时间戳 |
| `deleteRecipe(id)` | 删除配方并清理缓存 |
| `createRecipeDraft()` | 创建名为 "Unnamed" 的空配方草稿 |
| `createRecipeFromLearningRecipe(input)` | 从学习配方模板创建新配方 |
| `useRecipes()` | React hook，通过 `liveQuery` 实时订阅配方列表变化 |
| `primeRecipeCache(record)` | 预填充缓存，用于页面跳转前的优化 |

`useRecipes()` hook 利用 Dexie 的 `liveQuery` 实现响应式数据订阅，当 IndexedDB 中的配方数据变化时自动更新 React 状态。

### 1.4 配方列表页面

**文件**: `pages/data-recipes-page.tsx`

`DataRecipesPage` 是主入口页面，核心功能：

1. **配方列表展示**: 使用 `useRecipes()` 获取配方列表，按更新时间降序显示，每条记录展示名称、学习配方标签、相对时间（`formatRelativeTime` 函数）
2. **新建配方**: 通过下拉菜单提供两种入口——"Start Empty"（空配方）和 "Start from Learning Recipe"（学习配方模板）
3. **学习配方选择**: `LearningRecipeCards` 组件以网格布局展示 7 个模板卡片，每个卡片包含标题、描述、难度等级（Easy/Starter/Intermediate/Advanced）和技能标签
4. **删除配方**: 每条记录右侧有删除按钮

`TEMPLATE_CARDS` 数组定义了 7 个模板卡片的 UI 元数据，每个卡片通过 `learningRecipeId` 关联到 `LEARNING_RECIPES` 中的具体配方定义。

### 1.5 配方编辑页面

**文件**: `pages/edit-recipe-page.tsx`

`EditRecipePage` 是配方编辑的路由页面，负责：

1. **加载配方**: 优先从 `getCachedRecipe` 读取缓存，否则异步从 IndexedDB 加载
2. **状态管理**: 使用 `LoadState` 联合类型（`loading | missing | ready`）跟踪加载状态
3. **持久化回调**: `handlePersist` 函数调用 `saveRecipe` 保存配方，并更新缓存
4. **渲染工作室**: 加载完成后，将 `RecipeStudioPage` 作为核心编辑器渲染，传入 `recipeId`、`initialRecipeName`、`initialPayload`、`initialSavedAt` 和 `onPersistRecipe` 回调

### 1.6 侧边栏 Hook

**文件**: `hooks/use-recipe-sidebar-items.ts`

`useRecipeSidebarItems(enabled)` 使用 `liveQuery` 订阅配方列表，供全局侧边栏显示配方快捷入口。

---

## 2. 配方工作室（recipe-studio）

### 2.1 架构概览

配方工作室是整个数据配方的核心编辑器，基于 **ReactFlow** 实现可视化图编辑。它采用 Zustand 管理全局状态，支持多种节点类型（采样器、LLM、验证器、表达式、种子数据、模型配置等）的添加、连接和配置。

以下是 ReactFlow 图编辑器的节点类型体系，展示三大类节点及其配置：

```mermaid
graph TD
    ROOT[ReactFlow 节点类型] --> INPUT[输入节点 InputNode]
    ROOT --> PROC[处理器节点 ProcessorNode]
    ROOT --> OUTPUT[输出节点 OutputNode]

    INPUT --> SEED[Seed 种子数据节点]
    SEED --> SEED_HF[HF 数据集来源]
    SEED --> SEED_LOCAL[本地文件来源]
    SEED --> SEED_UNSTRUCTURED[文档来源]
    SEED --> SEED_GITHUB[GitHub 仓库来源]

    PROC --> SAMPLER[Sampler 采样器节点]
    SAMPLER --> S_CAT[Category 分类采样]
    SAMPLER --> S_SUB[Subcategory 子分类采样]
    SAMPLER --> S_UNI[Uniform 均匀分布]
    SAMPLER --> S_GAU[Gaussian 高斯分布]
    SAMPLER --> S_BER[Bernoulli 伯努利]
    SAMPLER --> S_DT[Datetime 日期时间]
    SAMPLER --> S_TD[Timedelta 时间差]
    SAMPLER --> S_UUID[UUID 唯一标识]
    SAMPLER --> S_PERSON[Person 人物信息]

    PROC --> LLM[LLM 大模型节点]
    LLM --> LLM_TEXT[Text 文本生成]
    LLM --> LLM_STRUCT[Structured 结构化输出]
    LLM --> LLM_CODE[Code 代码生成]
    LLM --> LLM_JUDGE[Judge 评分]

    PROC --> EXPR[Expression 表达式节点]
    EXPR --> EXPR_JINJA[Jinja 表达式配置]

    PROC --> VALIDATOR[Validator 验证器节点]
    VALIDATOR --> VAL_CODE[Code 代码验证]
    VALIDATOR --> VAL_OXC[OXC 代码检查]

    OUTPUT --> MODEL[模型基础设施节点]
    MODEL --> MP[ModelProvider 提供者配置]
    MODEL --> MC[ModelConfig 模型预设配置]
    MODEL --> TC[ToolProfile MCP工具配置]

    OUTPUT --> NOTE[MarkdownNote 笔记节点]
```

```mermaid
graph TB
    subgraph 页面层
        RSP[RecipeStudioPage]
    end
    subgraph 状态层
        RSS[RecipeStudioStore - Zustand]
        RES[RecipeExecutionsStore]
    end
    subgraph Hooks层
        UPA[useRecipeStudioActions]
        UPE[useRecipePersistence]
        URE[useRecipeExecutions]
        UREG[useRecipeEditorGraph]
        URRV[useRecipeRuntimeVisuals]
    end
    subgraph 视图层
        RF[ReactFlow Canvas]
        BN[RecipeNode - builder]
        AN[RecipeGraphAuxNode - aux]
        DE[DataEdge / SemanticEdge]
        BS[BlockSheet]
        CD[ConfigDialog]
        ID[ImportDialog]
        PD[PreviewDialog]
        EV[ExecutionsView]
    end
    subgraph 工具层
        BP[buildRecipePayload]
        IMP[importRecipePayload]
        TRK[trackRecipeExecution]
        API[Recipe API]
    end

    RSP --> RSS
    RSP --> UPA
    UPA --> UPE
    UPA --> URE
    URE --> RES
    URE --> TRK
    TRK --> API
    RSP --> UREG
    RSP --> URRV
    RSP --> RF
    RF --> BN
    RF --> AN
    RF --> DE
    RSP --> BS
    RSP --> CD
    RSP --> ID
    RSP --> PD
    RSP --> EV
    UPE --> BP
```

### 2.2 类型系统

**文件**: `types/index.ts`

#### 节点数据类型

`RecipeNodeData` 定义了图节点的数据结构：

```typescript
type RecipeNodeData = {
  title: string;
  name: string;
  kind: "sampler" | "llm" | "validator" | "expression" | "seed" | "note"
      | "model_provider" | "model_config" | "tool_config";
  subtype: string;
  blockType: SamplerType | LlmType | "validator_python" | ... ;
  layoutDirection?: LayoutDirection;
  runtimeState?: "idle" | "running" | "done";
  executionLocked?: boolean;
};
```

#### 配置类型联合

`NodeConfig` 是所有节点配置的联合类型，包括：

- **SamplerConfig**: 采样器配置（category/subcategory/uniform/gaussian/bernoulli/datetime/timedelta/uuid/person）
- **LlmConfig**: LLM 配置（text/structured/code/judge），包含 prompt、system_prompt、model_alias、scores 等
- **ValidatorConfig**: 验证器配置（code/oxc），支持多种代码语言
- **ExpressionConfig**: 表达式配置，包含 Jinja 表达式和输出类型
- **SeedConfig**: 种子数据配置，支持 hf/local/unstructured/github_repo 四种来源
- **ModelProviderConfig**: 模型提供者配置
- **ModelConfig**: 模型预设配置
- **ToolProfileConfig**: 工具配置（MCP providers）
- **MarkdownNoteConfig**: Markdown 笔记配置

#### 执行类型

**文件**: `execution-types.ts`

`RecipeExecutionRecord` 是执行记录的完整类型，包含：
- 状态流转：`pending → running → active → completed/error/cancelled`
- 进度信息：`RecipeExecutionProgress`（done/total/percent/eta_sec/rate）
- 列级进度：`column_progress`
- 源数据进度：`RecipeSourceProgress`（GitHub 爬取专用）
- 数据集分页：`dataset/datasetTotal/datasetPage/datasetPageSize`
- 分析结果：`RecipeExecutionAnalysis`

### 2.3 块定义与注册

**文件**: `blocks/definitions.ts`、`blocks/registry.ts`

#### 块分组

`BLOCK_GROUPS` 定义了 6 个块分组：

| 分组 | 标题 | 说明 |
|------|------|------|
| sampler | Generated fields | 从列表、范围和可复用模式创建字段 |
| seed | Source data | 从现有数据集或文件开始 |
| llm | AI generation | 生成内容、连接模型和管理工具 |
| validator | Checks | 对生成的代码进行 lint 或过滤 |
| expression | Formulas | 从其他字段构建字段 |
| note | Notes | 添加 Markdown 笔记 |

#### 块定义

`BLOCK_DEFINITIONS` 数组注册了 22 种块类型，每个定义包含：

```typescript
type BlockDefinition = {
  kind: BlockKind;
  type: BlockType;
  title: string;
  description: string;
  icon: IconType;
  dialogKey: BlockDialogKey;       // 对应的配置对话框标识
  createConfig: (id: string, existing: NodeConfig[]) => NodeConfig;  // 工厂函数
};
```

例如，"Category" 采样器块的定义：

```typescript
{
  kind: "sampler",
  type: "category",
  title: "Category",
  description: "Generate values from a list you define, with optional weights or rules.",
  icon: Tag01Icon,
  dialogKey: "category",
  createConfig: (id, existing) => makeSamplerConfig(id, "category", existing),
}
```

#### 对话框路由

**文件**: `blocks/render-dialog.tsx`

`renderBlockDialog` 函数根据 `BlockDefinition.dialogKey` 路由到对应的对话框组件。它通过 `getBlockDefinitionForConfig` 从配置实例反查块定义，然后 switch 到对应的 Dialog 组件（如 `CategoryDialog`、`LlmDialog`、`SeedDialog` 等）。

### 2.4 可视化图编辑器

**文件**: `recipe-studio-page.tsx`

`RecipeStudioPage` 是配方工作室的主页面组件，核心架构：

#### 三种视图模式

```typescript
type RecipeStudioView = "easy" | "editor" | "executions";
```

- **easy**: 简易模式（仅 GitHub 爬虫配方支持），使用 `GithubCrawlerEasyView`
- **editor**: 图编辑器模式，使用 ReactFlow 画布
- **executions**: 执行记录视图，使用 `ExecutionsView`

视图模式持久化到 `localStorage`，键为 `recipe-studio:view-mode:${recipeId}`。

#### ReactFlow 画布

节点类型注册：

```typescript
const NODE_TYPES: NodeTypes = { builder: RecipeNode, aux: RecipeGraphAuxNode };
const EDGE_TYPES: EdgeTypes = { canvas: DataEdge, semantic: RecipeGraphSemanticEdge };
```

- **builder**: 主工作流节点（采样器、LLM、验证器等）
- **aux**: 辅助节点（LLM 的 prompt/system_prompt 输入展示）
- **canvas**: 数据流边（smoothstep 路径）
- **semantic**: 语义关系边（模型配置→LLM、Provider→ModelConfig 等）

#### FitView 机制

页面实现了复杂的自动适配视图机制：

1. `scheduleFitView()` 使用 `requestAnimationFrame` 轮询等待节点尺寸测量完成
2. 最多重试 `MAX_FIT_VIEW_RETRIES`（20）次
3. 测量稳定后等待 `FIT_VIEW_STABLE_FRAMES`（3）帧再执行
4. 切换到 editor 标签页时自动触发 fitView
5. `fitViewTick` 变化时（如加载配方后）触发 fitView

### 2.5 图节点组件

**文件**: `components/recipe-graph-node.tsx`

`RecipeNode` 是核心图节点组件（`memo` 包装），根据 `config.kind` 渲染不同外观：

1. **Markdown 笔记节点**: 特殊样式，支持自定义颜色和透明度，使用 `MarkdownPreview` 渲染内容
2. **普通节点**: 使用 `BaseNode` 布局，包含：
   - **Header**: 图标（按 kind/blockType 映射）+ 名称 + 子类型 + "Configure" 按钮
   - **Body**: 根据配置类型渲染内联编辑器或摘要文本
   - **Handles**: 数据流 handle（4 方向）和语义 handle（按需显示）

节点运行时视觉状态：
- `running`: 蓝色边框 + 旋转加载指示器
- `done`: 绿色边框
- `idle` + 连接问题: 琥珀色虚线边框 + 降低透明度

内联编辑策略（`isInlineConfig` 判断）：
- 采样器 → `InlineSampler`
- LLM → `InlineLlm`
- 表达式 → `InlineExpression`
- 种子数据 → `InlineSeed`
- 模型配置 → `InlineModel`

### 2.6 显示图推导

**文件**: `utils/graph/derive-display-graph.ts`

`deriveDisplayGraph` 函数将存储层的原始节点/边数据转换为 ReactFlow 可渲染的显示图：

1. **运行时状态注入**: 将 `runtimeState`（idle/running/done）和 `executionLocked` 注入节点 data
2. **辅助节点生成**: 为可见的 LLM 节点生成 system_prompt、prompt、judge score 的辅助节点
3. **辅助节点定位**: 使用 `findNonOverlappingPosition` 算法避免节点重叠，支持水平和垂直堆叠
4. **边归一化**: `normalizeEdge` 函数处理语义/数据边的 handle 映射、运行时动画、方向反转（运行时回溯边）

### 2.7 状态管理

**文件**: `stores/recipe-studio.ts`

使用 **Zustand** 管理配方工作室的全局状态：

```typescript
type RecipeStudioState = {
  nodes: RecipeNode[];
  edges: Edge[];
  configs: Record<string, NodeConfig>;
  processors: RecipeProcessorConfig[];
  sheetOpen: boolean;
  sheetView: SheetView;
  activeConfigId: string | null;
  dialogOpen: boolean;
  layoutDirection: LayoutDirection;
  executionLocked: boolean;
  // ... actions
};
```

关键 action 实现：

#### 添加节点

`buildAddedNodeState` 是通用节点添加逻辑：
1. 生成自增 ID（`n${state.nextId}`）
2. 调用 `BlockDefinition.createConfig` 创建配置
3. 调用 `buildNodeUpdate` 创建节点并更新状态

特殊逻辑：
- **addSeedNode**: 如果已有 seed 节点，则切换其 `seed_source_type` 而非创建新节点
- **addLlmNode**: 自动连接到唯一的 model_config 节点
- **addModelProviderNode**: 自动连接到未绑定 provider 的 model_config
- **addModelConfigNode**: 自动连接到唯一的 provider 和未绑定 alias 的 LLM
- **addToolProfileNode**: 自动连接到未绑定 tool_alias 的 LLM

#### 更新配置

`updateConfig` 处理配置变更的级联效果：
1. 合并 patch 到当前配置
2. 更新节点 data（`updateNodeData`）
3. 同步边（`syncEdgesForConfigPatch`）：重命名时更新边的 source/target
4. 同步子类别配置（`syncSubcategoryConfigsForCategoryUpdate`）
5. 全局重命名传播（`applyRenameToConfigs`）
6. Provider 本地/远程切换时重置关联的 model_config

#### 连接验证

`isValidConnection` 委托给 `isValidRecipeConnection`，确保：
- 数据流连接：source 必须有数据输出，target 必须有数据输入
- 语义连接：遵循模型基础设施的层级关系（provider → config → llm）

### 2.8 配置对话框

配方工作室包含丰富的配置对话框系统：

| 对话框 | 文件路径 | 用途 |
|--------|----------|------|
| ConfigDialog | `dialogs/config-dialog.tsx` | 通用配置对话框壳，路由到具体对话框 |
| SeedDialog | `dialogs/seed/seed-dialog.tsx` | 种子数据源配置（HF/本地/文档/GitHub） |
| LlmDialog | `dialogs/llm/llm-dialog.tsx` | LLM 配置（General + Scores 两个标签页） |
| ExpressionDialog | `dialogs/expression/expression-dialog.tsx` | Jinja 表达式编辑 |
| ValidatorDialog | `dialogs/validators/validator-dialog.tsx` | 代码验证器配置 |
| ModelProviderDialog | `dialogs/models/model-provider-dialog.tsx` | 模型提供者配置 |
| ModelConfigDialog | `dialogs/models/model-config-dialog.tsx` | 模型预设配置 |
| ToolProfileDialog | `dialogs/tool-profile/tool-profile-dialog.tsx` | MCP 工具配置 |
| MarkdownNoteDialog | `dialogs/markdown-note/markdown-note-dialog.tsx` | Markdown 笔记编辑 |
| 采样器对话框 | `dialogs/samplers/*.tsx` | 8 种采样器的独立配置对话框 |

所有对话框共享 `dialog-shell.tsx` 提供的统一布局（标题、关闭按钮、滚动区域）。

### 2.9 导入功能

**文件**: `utils/import/`

导入流程：

```mermaid
sequenceDiagram
    participant User
    participant ImportDialog
    participant Importer as importRecipePayload
    participant Parsers as Parsers (expression/llm/model/sampler/seed/validator)
    participant Store as RecipeStudioStore

    User->>ImportDialog: 粘贴 JSON
    ImportDialog->>Importer: importRecipePayload(jsonString)
    Importer->>Parsers: 解析 recipe/run/ui 各部分
    Parsers-->>Importer: RecipeSnapshot
    Importer-->>ImportDialog: {snapshot, errors}
    ImportDialog->>Store: loadRecipe(snapshot)
```

解析器模块：
- `expression-parser.ts`: 解析表达式列
- `llm-parser.ts`: 解析 LLM 列（text/structured/code/judge）
- `model-parser.ts`: 解析 model_providers 和 model_configs
- `sampler-parser.ts`: 解析各类采样器列
- `seed-config-parser.ts`: 解析 seed_config
- `validator-parser.ts`: 解析验证器列

### 2.10 Payload 构建

**文件**: `utils/payload/build-payload.ts`

`buildRecipePayload` 将 Zustand store 中的配置/节点/边数据转换为后端 API 所需的 `RecipePayload` 格式：

1. **遍历节点**: 按节点类型调用对应的 builder（`buildSamplerColumn`、`buildLlmColumn` 等）
2. **收集模型基础设施**: model_providers、model_configs、tool_configs
3. **验证**: 调用多个验证函数（`validateSubcategoryConfigs`、`validateModelAliasLinks` 等）
4. **构建 UI 数据**: 节点位置、边关系、辅助节点位置、种子元数据
5. **构建处理器**: schema_transform 和 seed_drop 处理器

`RecipePayload` 的三层结构：

```typescript
type RecipePayload = {
  recipe: {                    // 后端配方定义
    model_providers, mcp_providers, model_configs,
    seed_config, tool_configs, columns, processors
  };
  run: {                       // 运行配置
    rows, preview, output_formats, execution_type, ...
  };
  ui: {                        // 前端 UI 状态
    nodes, edges, layout_direction, seed_source_type, ...
  };
};
```

### 2.11 执行追踪

**文件**: `executions/tracker.ts`

`trackRecipeExecution` 是执行追踪的核心函数，采用 **SSE 事件流 + 轮询** 双通道策略：

```mermaid
sequenceDiagram
    participant UI as useRecipeExecutions
    participant TRK as trackRecipeExecution
    participant SSE as streamRecipeJobEvents
    participant POLL as getRecipeJobStatus
    participant API as Backend API

    UI->>TRK: 开始追踪
    par SSE 事件流
        TRK->>SSE: 订阅 /jobs/{id}/events
        SSE->>API: GET SSE stream
        API-->>SSE: job.started / job.completed / job.error
        SSE-->>TRK: 实时事件
    and 轮询备份
        loop 每 1200ms
            TRK->>POLL: GET /jobs/{id}/status
            POLL->>API: 请求状态
            API-->>POLL: 状态快照
            POLL-->>TRK: 更新进度
        end
    end
    TRK->>API: 获取 analysis + dataset
    TRK-->>UI: 最终结果
```

事件处理：
- `job.started` → 状态变为 `active`
- `job.completed` → 获取分析结果和数据集
- `job.error` → 记录错误信息
- `job.cancelling` / `job.cancelled` → 取消流程

完成后操作：
1. 重试获取最终状态（最多 3 次）
2. 并行获取 `analysis` 和 `dataset`
3. 归一化进度为 100%
4. 通知用户（toast）

### 2.12 持久化 Hook

**文件**: `hooks/use-recipe-persistence.ts`

`useRecipePersistence` 管理配方的保存/加载/复制/导入：

- **自动保存**: 当配方签名（`currentSignature`）与已保存签名不同时，800ms 防抖后自动保存
- **签名计算**: `buildSignature(normalizedWorkflowName, currentPayload)` 基于名称和 payload 内容
- **复制配方**: `copyRecipe` 使用 `stripApiKeys` 移除敏感信息（api_key）和 `sanitizeSeedForShare` 清理种子数据后复制到剪贴板
- **导入配方**: `importRecipe` 调用 `importRecipePayload` 解析 JSON 并加载到 store

### 2.13 运行时视觉 Hook

**文件**: `hooks/use-recipe-runtime-visuals.ts`

`useRecipeRuntimeVisuals` 计算运行时的视觉状态：

1. `activeExecution`: 从执行列表中选取最新的活跃执行
2. `runtimeVisualState`: 调用 `deriveGraphRuntimeVisualState` 计算运行中/已完成节点和活跃边
3. `displayGraph`: 调用 `deriveDisplayGraph` 生成包含运行时状态的显示图
4. `currentColumnIcon`: 根据当前执行列的配置类型解析图标

### 2.14 API 层

**文件**: `api/index.ts`

配方 API 基础路径：`/api/data-recipe`（可通过 `VITE_DATA_DESIGNER_API` 环境变量覆盖）

| API | 方法 | 路径 | 用途 |
|-----|------|------|------|
| `validateRecipe` | POST | `/validate` | 验证配方 |
| `createRecipeJob` | POST | `/jobs` | 创建执行任务 |
| `getRecipeJobStatus` | GET | `/jobs/{id}/status` | 获取任务状态 |
| `getRecipeJobAnalysis` | GET | `/jobs/{id}/analysis` | 获取分析结果 |
| `getRecipeJobDataset` | GET | `/jobs/{id}/dataset` | 获取数据集 |
| `cancelRecipeJob` | POST | `/jobs/{id}/cancel` | 取消任务 |
| `publishRecipeJob` | POST | `/jobs/{id}/publish` | 发布到 HF Hub |
| `inspectSeedDataset` | POST | `/seed/inspect` | 检查 HF 数据集 |
| `inspectSeedUpload` | POST | `/seed/inspect-upload` | 检查上传文件 |
| `streamRecipeJobEvents` | GET | `/jobs/{id}/events` | SSE 事件流 |
| `listMcpTools` | POST | `/mcp/tools` | 列出 MCP 工具 |
| `uploadUnstructuredFile` | POST | `/seed/upload-unstructured-file` | 上传文档文件 |

---

## 3. 导出功能（export）

### 3.1 模块概览

导出模块位于 `features/export/`，提供模型导出的完整工作流：选择源模型/检查点 → 选择导出方法 → 选择量化级别 → 配置目标 → 执行导出。

以下是导出页面的用户操作流程，展示从选择模型到最终下载的完整步骤：

```mermaid
flowchart TD
    A[进入导出页面] --> B[选择源模式]
    B --> B1{源模式?}
    B1 -->|checkpoint| C1[选择训练运行]
    C1 --> C2[选择检查点<br/>查看 loss 值]
    B1 -->|model| C3[选择模型来源]
    C3 --> C4{模型来源?}
    C4 -->|HuggingFace| C5[搜索 HF 模型]
    C4 -->|本地| C6[浏览本地模型列表]
    C2 --> D[选择导出方法]
    C5 --> D
    C6 --> D

    D --> D1{导出方法?}
    D1 -->|merged| E1[Merged Model<br/>完整 16-bit 模型]
    D1 -->|lora| E2[LoRA Only<br/>轻量适配器文件]
    D1 -->|gguf| E3[GGUF / Llama.cpp<br/>量化格式]

    E1 --> F[配置导出目标]
    E2 --> F
    E3 --> E3Q[选择量化级别<br/>Q2_K_L / Q3_K_M / Q4_K_M<br/>Q5_K_M / Q6_K / Q8_0 / BF16 / F16]
    E3Q --> F

    F --> F1{目标类型?}
    F1 -->|本地保存| G1[设置本地路径]
    F1 -->|推送到 Hub| G2[配置 Hub 信息<br/>用户名/组织/模型名/Token/私有]

    G1 --> H[开始导出]
    G2 --> H

    H --> I[查看实时日志<br/>SSE 日志流]
    I --> J{导出结果?}
    J -->|成功| K[查看输出路径<br/>或 Hub 推送成功信息]
    J -->|失败| L[查看错误日志]
    K --> M[下载导出文件]
```

```mermaid
graph TD
    EP[ExportPage] -->|选择源| SM{sourceMode}
    SM -->|checkpoint| CP[训练检查点选择]
    SM -->|model| MS{modelSource}
    MS -->|hf| HF[HuggingFace 模型搜索]
    MS -->|local| LM[本地模型列表]
    EP --> MP[MethodPicker]
    MP -->|gguf| QP[QuantPicker]
    EP --> ED[ExportDialog]
    ED -->|执行导出| API[Export API]
    ED -->|日志流| SSE[streamExportLogs]
    API --> LC[loadCheckpoint]
    API --> EM[exportMerged]
    API --> EG[exportGGUF]
    API --> EL[exportLoRA]
    API --> EB[exportBase]
```

### 3.2 导出页面

**文件**: `export-page.tsx`

`ExportPage` 是导出功能的主页面，管理大量本地状态：

#### 源模式

支持两种源模式（`sourceMode`）：

1. **checkpoint**: 从训练检查点导出
   - 选择训练运行（`fetchCheckpoints` API 获取）
   - 选择具体检查点（显示 loss 值）
   - 显示训练信息（基础模型、方法、LoRA Rank 等）

2. **model**: 直接从模型导出（仅支持 GGUF）
   - HuggingFace 模型搜索（`useHfModelSearch` hook，支持搜索和 Token 验证）
   - 本地模型列表（`listLocalModels` API，过滤掉 GGUF 文件）
   - Trust Remote Code 开关
   - HF Token 输入

#### 导出方法兼容性

- **LoRA 适配器**: 可选 merged / lora / gguf
- **全量微调**: 仅可选 gguf
- **预量化模型（非 LoRA）**: 所有方法禁用
- **直接模型导出**: 仅可选 gguf

#### 导出执行

`handleExport` 函数的执行流程：

1. 加载检查点/模型（`loadCheckpoint`）
2. 根据导出方法调用对应 API：
   - `merged` + adapter → `exportMerged`
   - `merged` + 非adapter → `exportBase`
   - `gguf` → 循环调用 `exportGGUF`（每个量化级别一次）
   - `lora` → `exportLoRA`
3. 清理（`cleanupExport`）
4. 记录输出路径（`exportOutputPath`）

### 3.3 导出 API

**文件**: `api/export-api.ts`

| API | 方法 | 路径 | 用途 |
|-----|------|------|------|
| `fetchCheckpoints` | GET | `/api/models/checkpoints` | 获取训练检查点列表 |
| `loadCheckpoint` | POST | `/api/export/load-checkpoint` | 加载检查点到内存 |
| `exportMerged` | POST | `/api/export/export/merged` | 导出合并模型 |
| `exportBase` | POST | `/api/export/export/base` | 导出基础模型 |
| `exportGGUF` | POST | `/api/export/export/gguf` | 导出 GGUF 格式 |
| `exportLoRA` | POST | `/api/export/export/lora` | 导出 LoRA 适配器 |
| `cleanupExport` | POST | `/api/export/cleanup` | 清理导出资源 |
| `streamExportLogs` | GET | `/api/export/logs/stream` | SSE 日志流 |

`streamExportLogs` 实现了带自动重连的 SSE 日志流：
- 支持 `Last-Event-ID` 断点续传
- 指数退避重连（500ms → 5000ms，带随机抖动）
- 事件类型：`log`（日志行）、`heartbeat`（心跳）、`complete`（完成）、`error`（错误）

### 3.4 方法选择器

**文件**: `components/method-picker.tsx`

`MethodPicker` 组件以三列网格展示导出方法：

| 方法 | 标题 | 描述 |
|------|------|------|
| merged | Merged Model | 完整 16-bit 模型，可直接部署 |
| lora | LoRA Only | 轻量适配器文件（~100 MB），需基础模型 |
| gguf | GGUF / Llama.cpp | 量化格式，适用于本地 AI 运行器 |

支持 `disabledMethods` 和 `disabledReason` 参数，禁用的方法灰显并在 tooltip 中显示原因。

### 3.5 量化选择器

**文件**: `components/quant-picker.tsx`

`QuantPicker` 以可切换的药丸按钮组展示量化选项：

| 值 | 标签 | 估算大小 | 推荐 |
|----|------|----------|------|
| q2_k_l | Q2_K_L | ~2.9 GB | |
| q3_k_m | Q3_K_M | ~3.5 GB | |
| q4_k_m | Q4_K_M | ~4.8 GB | ✓ |
| q5_k_m | Q5_K_M | ~5.6 GB | |
| q6_k | Q6_K | ~6.6 GB | |
| q8_0 | Q8_0 | ~8.2 GB | |
| bf16 | BF16 | ~14.2 GB | |
| f16 | F16 | ~14.2 GB | |

支持多选，选中的量化级别会在导出时逐个执行 GGUF 转换。

### 3.6 导出对话框

**文件**: `components/export-dialog.tsx`

`ExportDialog` 提供导出确认和进度展示：

1. **目标选择**: 本地保存 / 推送到 Hub
2. **Hub 配置**: 用户名/组织、模型名、HF Token、私有仓库开关
3. **实时日志面板**: 使用 `useExportLogs` hook 订阅 SSE 日志流
   - 最多保留 4000 行日志
   - 自动滚动到底部（用户手动上滚时暂停）
   - 连接状态指示器（绿点 = streaming）
   - 经过时间计时器（`useElapsedSeconds`）
4. **完成界面**: 显示输出路径或 Hub 推送成功信息

### 3.7 常量与动画

**文件**: `constants.ts`

定义了导出方法元数据（`EXPORT_METHODS`）、量化选项（`QUANT_OPTIONS`）、估算大小计算（`getEstimatedSize`）和引导步骤（`GUIDE_STEPS`）。

**文件**: `anim.ts`

`collapseAnim` 是 Framer Motion 的折叠动画配置，用于量化选择器和 Hub 配置区域的展开/收起。

---

## 4. 内置学习配方

### 4.1 学习配方系统

**文件**: `learning-recipes/index.ts`

学习配方系统采用**懒加载**策略：每个配方的 JSON 文件通过 `new URL('./xxx.json', import.meta.url).href` 构建URL，仅在用户选择时才 `fetch` 加载。

```typescript
type LearningRecipeDef = {
  id: string;
  title: string;
  description: string;
  loadPayload: () => Promise<RecipePayload>;  // 懒加载
};
```

`coerceRecipePayload` 函数负责将原始 JSON 转换为 `RecipePayload` 格式，处理两种情况：
1. 完整格式（包含 `recipe`/`run`/`ui` 顶层键）→ 直接使用
2. 简化格式（只有 recipe 字段）→ 自动补充 `run` 和 `ui` 默认值

### 4.2 配方列表

| ID | 标题 | 难度 | 核心技术 |
|----|------|------|----------|
| instruction-from-answer | Instruction from Answer | Easy | Seed Dataset + LLM Text + Prompting |
| pdf-grounded-qa | PDF Document QA | Easy | Unstructured + LLM Text |
| ocr-document-extraction | OCR Document Extraction | Starter | Vision + LLM Text + Image Context |
| text-to-python | Text to Python | Intermediate | LLM Judge + LLM Code + Subcategory + Category |
| text-to-sql | Text to SQL | Intermediate | LLM Code + Prompting + Drop Columns |
| structured-outputs-jinja | Structured Outputs + Jinja | Advanced | Structured LLM + Expression + Jinja |
| github-support-bot | GitHub Crawler | Intermediate | GitHub + LLM Text + Structured LLM |

### 4.3 典型配方流程分析

#### Instruction from Answer

最简单的入门配方，流程为：

```mermaid
graph LR
    SEED[Seed: HF Dataset] -->|数据流| CAT[Category: Topic]
    CAT -->|数据流| LLM[LLM Text: Generate Instruction]
```

用户从 HuggingFace 数据集加载种子答案，通过 Category 采样器选择主题，然后使用 LLM 根据答案生成匹配的用户指令，形成 SFT 训练对。

#### Text to Python

中等复杂度配方，展示了多步骤流水线：

```mermaid
graph LR
    CAT[Category: Programming Topic] --> SUB[Subcategory: Specific Area]
    SUB --> LLM_CODE[LLM Code: Generate Python]
    LLM_CODE --> JUDGE[LLM Judge: Score Quality]
    JUDGE --> VAL[Validator: Python Lint]
```

包含 Category → Subcategory 层级采样、LLM 代码生成、LLM 评分和 Python 代码验证四个阶段。

#### GitHub Crawler

支持 Easy 模式的特殊配方，使用 GitHub API 爬取 issues/PRs/commits，将每个线程转换为 {User, Assistant} 训练对。Easy 模式通过 `GithubCrawlerEasyView` 提供简化的表单界面。

---

## 总结

Unloth Studio 的数据配方与导出功能构成了一个完整的"数据生成→模型导出"工作流：

1. **数据配方**提供了基于可视化图编辑器的合成数据生成能力，支持多种数据源（HF 数据集、本地文件、文档、GitHub）、多种生成方式（采样器、LLM、表达式）和质量控制（验证器、评分）
2. **配方工作室**采用 ReactFlow + Zustand 架构，实现了复杂的图编辑、节点配置、执行追踪和持久化功能
3. **导出功能**提供了从训练检查点或模型直接导出为 Merged/LoRA/GGUF 格式的完整工作流，支持实时日志流和 Hub 推送
4. **学习配方**系统通过懒加载的 JSON 模板降低了入门门槛，覆盖了从简单到高级的多种数据生成模式
