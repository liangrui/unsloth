# Unsloth Studio 前端 UI 组件库分析

## 1. 组件体系概览

Unsloth Studio 前端采用 **shadcn/ui 基础 + 自定义扩展** 的分层组件架构。shadcn/ui 提供原子级 UI 原语，项目在此基础上构建了三层扩展：

```mermaid
graph TB
    subgraph "基础层"
        A[shadcn/ui<br/>Radix UI + CVA + Tailwind]
    end
    subgraph "领域扩展层"
        B[assistant-ui<br/>对话/AI交互组件]
        C[tauri<br/>桌面原生集成组件]
    end
    subgraph "应用层"
        D[app-sidebar<br/>全局侧边栏]
        E[navbar<br/>导航栏]
        F[layout<br/>页面布局]
    end
    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
```

### 配置基础

`components.json` 定义了 shadcn/ui 的核心配置：

```json
{
  "style": "radix-maia",
  "rsc": false,
  "tsx": true,
  "tailwind": {
    "baseColor": "neutral",
    "cssVariables": true
  },
  "iconLibrary": "hugeicons",
  "menuColor": "default",
  "menuAccent": "subtle"
}
```

关键设计决策：
- **样式风格**：`radix-maia` — shadcn/ui 的最新风格变体，强调圆角（`rounded-4xl`）和柔和阴影
- **图标库**：`hugeicons` 替代默认的 Lucide，提供更丰富的图标选择
- **CSS 变量**：启用 CSS 变量模式，支持主题切换
- **RSC 关闭**：不使用 React Server Components，适配 Tauri 桌面端场景

### 组件目录结构

```
src/components/
├── ui/                    # shadcn/ui 基础组件（~40+）
│   ├── button.tsx         # 按钮
│   ├── dialog.tsx         # 对话框
│   ├── sidebar.tsx        # 侧边栏
│   ├── tabs.tsx           # 标签页
│   ├── card.tsx           # 卡片
│   ├── input.tsx          # 输入框
│   ├── select.tsx         # 选择器
│   ├── sheet.tsx          # 抽屉面板
│   ├── tooltip.tsx        # 提示框
│   ├── command.tsx        # 命令面板
│   ├── data-table.tsx     # 数据表格
│   ├── terminal.tsx       # 终端动画
│   ├── confetti.tsx       # 彩纸特效
│   ├── shimmer-button.tsx # 微光按钮
│   └── animated-shiny-text.tsx # 闪光文字
├── assistant-ui/          # AI 对话组件（~25+）
│   ├── thread.tsx         # 对话线程
│   ├── markdown-text.tsx  # Markdown 渲染
│   ├── model-selector.tsx # 模型选择器
│   ├── reasoning.tsx      # 推理展示
│   ├── tool-group.tsx     # 工具调用分组
│   ├── tool-fallback.tsx  # 工具调用回退
│   ├── attachment.tsx     # 附件
│   ├── image.tsx          # 图片展示
│   ├── audio-player.tsx   # 音频播放器
│   └── badge.tsx          # 徽章
├── layout/                # 布局组件
│   ├── dashboard-layout.tsx
│   └── dashboard-grid.tsx
├── tauri/                 # Tauri 桌面集成
│   ├── startup-screen.tsx
│   ├── update-banner.tsx
│   └── window-titlebar.tsx
├── app-sidebar.tsx        # 应用侧边栏
└── navbar.tsx             # 导航栏
```

---

## 2. 基础 UI 组件

### 2.1 Button — 多变体按钮系统

Button 是整个组件库的基础构件，使用 `class-variance-authority`（CVA）实现变体管理：

```typescript
export const buttonVariants = cva(
  "focus-visible:border-ring focus-visible:ring-ring/50 rounded-4xl border ...",
  {
    variants: {
      variant: {
        default: "bg-primary text-primary-foreground hover:bg-primary/80",
        dark: "bg-foreground text-background hover:bg-foreground/85",
        outline: "border-border bg-input/30 hover:bg-input/50",
        secondary: "bg-secondary text-secondary-foreground hover:bg-secondary/80",
        ghost: "hover:bg-muted hover:text-foreground",
        destructive: "bg-destructive/10 hover:bg-destructive/20 text-destructive",
        link: "text-primary underline-offset-4 hover:underline",
      },
      size: {
        default: "h-9 gap-1.5 px-3",
        xs: "h-6 gap-1 px-2.5 text-xs",
        sm: "h-8 gap-1 px-3",
        lg: "h-10 gap-1.5 px-4",
        icon: "size-9",
        "icon-xs": "size-6",
        "icon-sm": "size-8",
        "icon-lg": "size-10",
      },
    },
  },
);
```

**设计特点**：
- **7 种视觉变体** + **8 种尺寸**，覆盖从 xs 到 icon-lg 的全场景
- **`asChild` 模式**：通过 Radix UI 的 `Slot.Root` 实现多态渲染，允许 Button 作为其他组件的样式壳
- **全局圆角**：`rounded-4xl`（约 2rem），体现 Maia 风格的柔和美学
- **焦点可见性**：`focus-visible:border-ring focus-visible:ring-ring/50` 确保键盘导航可访问性
- **ARIA 无效状态**：`aria-invalid:ring-destructive/20` 支持表单验证反馈

### 2.2 Dialog — 增强对话框

Dialog 在 Radix UI Dialog 基础上增加了多项定制：

```typescript
function DialogContent({
  showCloseButton = true,
  container,
  position = "fixed",
  overlayClassName,
  overlayPosition,
  ...props
}) { ... }
```

**关键扩展**：
- **`DialogPortalContainerContext`**：通过 Context 传递 Portal 容器，解决 Dialog 内嵌 Select 等组件的 Portal 层级问题。Select 组件消费此 Context：`useDialogPortalContainer()`
- **`showCloseButton`**：可控制是否显示右上角关闭按钮（默认显示）
- **`position` 属性**：支持 `"fixed"` 和 `"absolute"` 两种定位模式，适配不同布局场景
- **Maia 圆角**：`rounded-4xl` 与 Button 保持一致
- **Hugeicons 图标**：关闭按钮使用 `Cancel01Icon`，与项目图标体系统一

Dialog 的子组件体系：

```mermaid
graph LR
    Dialog --> DialogTrigger
    Dialog --> DialogPortal
    Dialog --> DialogClose
    DialogPortal --> DialogOverlay
    DialogPortal --> DialogContent
    DialogContent --> DialogHeader
    DialogContent --> DialogFooter
    DialogContent --> DialogTitle
    DialogContent --> DialogDescription
```

### 2.3 Sidebar — 复合侧边栏系统

Sidebar 是最复杂的 UI 基础组件（~770 行），实现了完整的侧边栏交互模式：

**核心状态管理**：

```typescript
type SidebarContextProps = {
  state: "expanded" | "collapsed"
  open: boolean
  setOpen: (open: boolean) => void
  openMobile: boolean
  setOpenMobile: (open: boolean) => void
  isMobile: boolean
  toggleSidebar: () => void
  hasPinMode: boolean
  pinned: boolean
  setPinned: (value: boolean) => void
  togglePinned: () => void
}
```

**Pin 模式**：这是 Unsloth 对标准 shadcn/ui Sidebar 的核心扩展。Pin 模式下，侧边栏的展开/收起完全由 `pinned` 状态驱动，而非传统的 `open` 状态：

```typescript
// Pin 模式：open 完全由 pinned 驱动
const open = hasPinMode ? !!pinnedProp : (openProp ?? _open)
```

**三种折叠模式**：
- `offcanvas`：侧边栏滑出视口外（默认）
- `icon`：侧边栏收缩为图标栏（3rem 宽）
- `none`：侧边栏始终展开

**移动端适配**：移动端自动切换为 Sheet 组件（抽屉面板），宽度限制为 `max-w-[18rem]`

**键盘快捷键**：`Ctrl/Cmd + B` 全局切换侧边栏

**组件树**：

```mermaid
graph TB
    SidebarProvider --> Sidebar
    Sidebar --> SidebarHeader
    Sidebar --> SidebarContent
    Sidebar --> SidebarFooter
    SidebarContent --> SidebarGroup
    SidebarGroup --> SidebarGroupLabel
    SidebarGroup --> SidebarGroupAction
    SidebarGroup --> SidebarGroupContent
    SidebarGroupContent --> SidebarMenu
    SidebarMenu --> SidebarMenuItem
    SidebarMenuItem --> SidebarMenuButton
    SidebarMenuItem --> SidebarMenuAction
    SidebarMenuItem --> SidebarMenuBadge
    SidebarMenuButton --> Tooltip["Tooltip (collapsed时)"]
```

### 2.4 Tabs — 动画标签页

Tabs 组件引入了 Framer Motion 的 `layoutId` 动画，实现标签切换时的滑动指示器效果：

```typescript
export function TabsTrigger({ value, children, ...props }) {
  const ctx = React.useContext(TabsContext);
  const isActive = ctx.value === value;

  return (
    <TabsPrimitive.Trigger ...>
      {isActive && (
        <motion.span
          layoutId={`tab-bg-${ctx.id}`}
          className="absolute inset-0 rounded-xl bg-background ..."
          transition={{
            type: "spring",
            stiffness: 500,
            damping: 35,
            mass: 0.5,
          }}
        />
      )}
      <span className="relative z-10">{children}</span>
    </TabsPrimitive.Trigger>
  );
}
```

**两种列表变体**：
- `default`：药丸式标签（`bg-muted` 背景 + 滑动高亮）
- `line`：线条式标签（无背景 + 下划线指示器）

**Spring 动画参数**：`stiffness: 500, damping: 35, mass: 0.5` — 快速响应但不过弹，适合频繁切换的 UI

### 2.5 Card — 卡片容器

Card 组件支持 `size` 变体和子组件组合模式：

```typescript
function Card({ size = "default", ...props }) {
  return (
    <div data-slot="card" data-size={size}
      className="ring-foreground/10 bg-card corner-squircle ..." />
  );
}
```

**设计特色**：
- **`corner-squircle`**：自定义 CSS 类，实现超椭圆（Squircle）圆角效果
- **`size` 变体**：`default` 和 `sm`，通过 `data-size` 属性和 `group-data-[size=sm]/card` 选择器驱动子组件间距调整
- **`CardAction`**：利用 CSS Grid 实现右上角操作区域（`grid-cols-[1fr_auto]`），无需绝对定位

### 2.6 Select — 增强选择器

Select 组件在 Radix Select 基础上增加了多项 UX 增强：

```typescript
function SelectTrigger({
  size = "default",
  icon,
  animateRadius = true,
  ...props
}) {
  const isOpen = useContext(SelectOpenContext);
  // 打开时圆角从 rounded-4xl 动画过渡到 12px
  style={animateRadius ? {
    borderRadius: isOpen ? "12px" : undefined,
    transition: isOpen ? "border-radius 0ms" : "border-radius 150ms cubic-bezier(...)"
  } : undefined}
}
```

**`SelectOpenContext`**：自定义 Context 追踪 Select 的打开状态，用于驱动圆角动画

**Portal 容器继承**：`SelectContent` 通过 `useDialogPortalContainer()` 获取 Dialog 的 Portal 容器，确保 Select 在 Dialog 内正确渲染

### 2.7 Tooltip — 多变体提示框

Tooltip 实现了三种变体和点击切换功能：

```typescript
type TooltipVariant = "default" | "rich" | "none";

function TooltipContent({ variant = "default", ...props }) {
  return (
    <TooltipPrimitive.Content
      className={cn(
        variant === "default" && "tooltip-compact",
        variant === "rich" && "tooltip-rich",
        className,
      )}
    />
  );
}
```

- **`default`**：紧凑型黑色药丸，用于图标标签
- **`rich`**：大型多行弹出面板，用于计时/上下文分解
- **`none`**：无样式逃逸口，消费者自定义表面

**即时显示**：`delayDuration = 0`，Tooltip 无延迟显示，保证操作反馈的即时性

**点击切换**：通过 `TooltipToggleCtx` 实现点击触发 Tooltip 开关，补充了 Radix 默认的悬停行为

### 2.8 Command — 命令面板

Command 基于 `cmdk` 库构建，与 Dialog 组合实现命令面板：

```typescript
function CommandDialog({ title, description, children, ...props }) {
  return (
    <Dialog {...props}>
      <DialogContent className="rounded-4xl! top-1/3 overflow-hidden p-0">
        {children}
      </DialogContent>
    </Dialog>
  );
}
```

**InputGroup 集成**：`CommandInput` 使用自定义的 `InputGroup` + `InputGroupAddon` 组件，在输入框右侧放置搜索图标

**选中指示器**：`CommandItem` 内置 `Tick02Icon`，选中时显示对勾

### 2.9 DataTable — 数据表格

DataTable 基于 `@tanstack/react-table` 构建，提供排序和行交互：

```typescript
export function DataTable<TData, TValue>({
  columns,
  data,
  onRowClick,
  getRowClassName,
}: DataTableProps<TData, TValue>) {
  const [sorting, setSorting] = useState<SortingState[]>([]);
  const table = useReactTable({
    data, columns,
    getCoreRowModel: getCoreRowModel(),
    getSortedRowModel: getSortedRowModel(),
    onSortingChange: setSorting,
    state: { sorting },
  });
}
```

**斑马纹**：偶数行 `bg-background`，奇数行 `bg-muted/20`，悬停 `hover:bg-primary/[0.03]`

### 2.10 Terminal — 终端动画

Terminal 组件实现了逐行打字和淡入的终端动画效果：

```typescript
export function Terminal({
  children,
  sequence = true,
  startOnView = true,
  instant = false,
}: TerminalProps) { ... }
```

**三种子组件**：
- `AnimatedSpan`：延迟淡入的文本块
- `TypingAnimation`：逐字打字效果，可配置速度（`duration`）和延迟
- `Terminal`：容器，管理子组件的序列播放

**IntersectionObserver**：`useStartOnView` 钩子确保终端进入视口后才开始动画

**`instant` 模式**：跳过所有动画，用于已播放过的终端重新挂载场景

### 2.11 Confetti — 彩纸特效

Confetti 封装了 `canvas-confetti` 库，适配 Tauri 的 CSP 限制：

```typescript
const DEFAULT_GLOBAL_OPTIONS: ConfettiGlobalOptions = {
  resize: true,
  useWorker: false,  // Studio CSP 阻止 blob: worker
};
```

**CSP 适配**：强制 `useWorker: false`，因为 Tauri 的内容安全策略阻止 `blob:` URL 的 Worker

**命令式 API**：通过 `ref` 暴露 `fire()` 方法，允许父组件按需触发

### 2.12 ShimmerButton — 微光按钮

ShimmerButton 是一个纯 CSS 动画的特效按钮，使用 `conic-gradient` 实现旋转微光：

```typescript
<button style={{
  "--spread": "90deg",
  "--shimmer-color": shimmerColor,
  "--radius": borderRadius,
  "--speed": shimmerDuration,
  "--bg": background,
} as CSSProperties}>
  {/* spark container - 旋转的锥形渐变 */}
  <div className="animate-shimmer-slide ...">
    <div className="animate-spin-around [background:conic-gradient(...)]" />
  </div>
  {children}
  {/* Highlight - 内阴影 */}
  <div className="shadow-[inset_0_-8px_10px_#ffffff1f] ..." />
  {/* backdrop - 内层背景 */}
  <div className="[background:var(--bg)]" />
</button>
```

**三层结构**：外层旋转微光 → 高光内阴影 → 内层背景，形成立体微光效果

### 2.13 AnimatedShinyText — 闪光文字

```typescript
export const AnimatedShinyText = ({ shimmerWidth = 100, ...props }) => (
  <span
    style={{ "--shiny-width": `${shimmerWidth}px` } as CSSProperties}
    className="animate-shiny-text bg-gradient-to-r from-transparent via-black/80 via-50% to-transparent ..."
  />
);
```

通过 `background-position` 动画实现文字上的光泽扫过效果，`shimmerWidth` 控制光泽宽度。

---

## 3. Assistant UI 组件

Assistant UI 组件是 Unsloth Studio 的核心差异化组件，构建在 `@assistant-ui/react` 框架之上，实现了完整的 AI 对话交互。

### Assistant UI 组件层次结构

```mermaid
graph TD
    Thread --> MarkdownText["MarkdownText<br/>Markdown渲染引擎"]
    Thread --> Reasoning["Reasoning<br/>推理过程展示"]
    Thread --> ToolGroup["ToolGroup<br/>工具调用分组"]
    ToolGroup --> ToolFallback["ToolFallback<br/>工具调用回退"]
    Thread --> Attachment["Attachment<br/>附件系统"]
    Thread --> Image["Image<br/>图片消息"]
    MarkdownText --> AudioPlayer["AudioPlayer<br/>音频播放器"]
    Thread --> ModelSelector["ModelSelector<br/>模型选择器"]
    ModelSelector --> HubModelPicker["Hub模型选择"]
    ModelSelector --> LoraModelPicker["LoRA模型选择"]
    ModelSelector --> ExternalModelPicker["外部提供商选择"]
    Thread --> Badge["Badge<br/>徽章"]
```

### 3.1 Thread — 对话线程

Thread 是最复杂的组件（~2450 行），实现了完整的对话界面：

```mermaid
graph TB
    Thread --> ThreadPrimitive.Root
    ThreadPrimitive.Root --> IntentAwareScrollProvider
    IntentAwareScrollProvider --> ThreadPrimitive.Viewport
    ThreadPrimitive.Viewport --> ThreadWelcome["ThreadWelcome<br/>空状态欢迎"]
    ThreadPrimitive.Viewport --> Messages["ThreadPrimitive.Messages"]
    Messages --> UserMessage
    Messages --> AssistantMessage
    Messages --> EditComposer
    ThreadPrimitive.Viewport --> Spacer["底部间距<br/>动态高度"]
    ThreadPrimitive.Viewport --> ScrollToBottom["ThreadScrollToBottom"]
    Thread --> GeneratedImageViewportOverlay
    Thread --> ThreadComposerDock["ThreadComposerDock<br/>浮动输入框"]
```

**核心交互机制**：

1. **意图感知自动滚动**（`useIntentAwareAutoScroll`）：替代 assistant-ui 内置的自动滚动，解决流式响应期间用户向上滚动时视口被强制拉回底部的问题

2. **浮动 Composer 停靠**：Composer 固定在视口底部，通过 `ResizeObserver` 测量高度并动态调整底部间距

3. **间距延迟收缩**：当 Composer 缩小（如删除附件）时，延迟收缩底部间距直到用户滚动到安全位置，避免内容跳动

4. **页面级拖放**：整个聊天页面支持文件拖放，通过 `PageDragContext` 和 `dragDepth` 计数器处理嵌套拖放事件

5. **IME 输入法兼容**：`useImeComposerInputHandlers` 钩子处理中文/日文输入法的合成事件，包括 WSL+Chrome 下 `compositionend` 不触发的 bug 的 2.5 秒看门狗超时

**欢迎界面**：

```typescript
function buildWelcome(hour: number, name: string): Welcome {
  // 根据时间段选择不同的问候语和树懒吉祥物图片
  // 4-9: 早安 + drink sloth
  // 17-23: 晚安 + glasses/shy sloth
  // 23-4: 夜猫子 + heart/yay sloth
}
```

**Composer 工具栏**：

Composer 集成了丰富的工具切换按钮（Pill），包括：
- **Thinking**（推理开关）：支持 effort 级别选择和 preserve-thinking 模式
- **Search**（网络搜索）：与 Kimi 的 `$web_search` 互斥
- **Code**（代码执行）：支持本地和 Anthropic 服务端代码执行
- **Images**（图片生成）：OpenAI 服务端图片生成
- **Canvas**（画布）：HTML artifact 渲染
- **MCP**（模型上下文协议）：外部工具集成

### 3.2 MarkdownText — Markdown 渲染引擎

MarkdownText 是对话消息的核心渲染组件，基于 `streamdown` 库构建：

```typescript
const MarkdownTextImpl = () => {
  const { text, status } = useMessagePartText();
  const displayText = useRafCoalescedText(text, status.type === "running");
  const processedText = useMemo(() => preprocessLaTeX(displayText), [displayText]);

  return (
    <Streamdown
      mode="streaming"
      isAnimating={status.type === "running"}
      plugins={{ code, math, mermaid }}
      components={STREAMDOWN_COMPONENTS}
      BlockComponent={StreamdownBlock}
    >
      {processedText}
    </Streamdown>
  );
};
```

**三大插件**：
- **`code`**：代码高亮，使用自定义的 `unslothLightTheme` / `unslothDarkTheme` Shiki 主题
- **`math`**：LaTeX 数学公式渲染（`createMathPlugin({ singleDollarTextMath: true })`）
- **`mermaid`**：Mermaid 图表渲染

**性能优化 — RAF 合并**：

```typescript
function useRafCoalescedText(text: string, isStreaming: boolean): string {
  // 流式传输时，将多个 token 更新合并到一帧一次重渲染
  // 非流式时直接返回最新文本，避免最终文本延迟
}
```

**LaTeX 预处理**：`preprocessLaTeX` 在传入 Streamdown 前处理 LaTeX 语法，避免与 Markdown 解析冲突

**代码块增强**（`StreamdownBlock`）：
- SVG 预览：自动检测 SVG 代码块并渲染为图片
- HTML Artifact：检测完整 HTML 文档并渲染为交互式卡片
- Mermaid 图表：加载中显示占位符，完成后渲染图表
- 代码操作：复制和下载按钮

**音频播放器嵌入**：通过 `<audio-player src="..."/>` 标签语法在 Markdown 中嵌入音频播放器

### 3.3 ModelSelector — 模型选择器

ModelSelector 是一个 Popover 驱动的复合选择器，支持三种模型来源：

```mermaid
graph TB
    ModelSelector --> Popover
    Popover --> ModelSelectorTrigger
    Popover --> ModelSelectorContent
    ModelSelectorContent --> Tabs
    Tabs --> HubModelPicker["Hub models<br/>云端模型"]
    Tabs --> LoraModelPicker["Fine-tuned<br/>LoRA模型"]
    Tabs --> ExternalModelPicker["Connected<br/>外部提供商"]
```

**触发器设计**：

```typescript
function ModelSelectorTrigger({ currentModel, isLoaded, variant, size }) {
  return (
    <button className={cn(
      variant === "outline" && "rounded-[10px] border border-border/60",
      variant === "ghost" && "rounded-[10px] hover:bg-[#ececec]",
      variant === "muted" && "rounded-[10px] bg-muted",
    )}>
      {isLoaded && <span className="size-2 rounded-full bg-emerald-500" />}
      <span className="font-heading text-[16px] font-medium">
        {currentModel?.name ?? "Select model"}
      </span>
      {currentModel?.description && <span className="text-xs text-muted-foreground">...</span>}
    </button>
  );
}
```

**外部提供商 Logo**：通过 `PROVIDER_LOGO_EXT` 映射表为每个提供商加载 Logo 图片，OpenAI 的 Logo 在暗色模式下自动反色（`dark:invert`）

**平台适配**：Chat-only 模式下隐藏 LoRA 标签页，Studio 模式显示完整三标签页

### 3.4 Reasoning — 推理展示

Reasoning 组件实现了可折叠的推理过程展示，类似 ChatGPT 的 "Thought for X seconds" 交互：

```typescript
const ReasoningGroupImpl: ReasoningGroupComponent = ({
  children, startIndex, endIndex,
}) => {
  const isReasoningStreaming = useAuiState(({ message }) => {
    // 检查当前分组是否包含正在流式传输的推理部分
    // 且后续部分都是 tool-call（推理尚未结束）
  });

  const isOpen = (isReasoningStreaming && !dismissedWhileStreaming) || manualOpen;
  const variant = isOpen ? "outline" : "ghost";

  return (
    <ReasoningRoot open={isOpen} onOpenChange={handleOpenChange} variant={variant}>
      <ReasoningTrigger active={isReasoningStreaming} duration={duration} />
      <ReasoningContent streaming={isReasoningStreaming}>
        <ReasoningText streaming={isReasoningStreaming}>{children}</ReasoningText>
      </ReasoningContent>
    </ReasoningRoot>
  );
};
```

**流式自动展开**：推理进行中自动展开，用户可手动关闭（`dismissedWhileStreaming`）

**持续时间追踪**：通过 `startTimeRef` 计算推理耗时，流式结束后持久化到 `message.metadata.custom.reasoningDuration`

**滚动锁定**：`useCollapseScrollLock` 钩子在折叠时锁定滚动位置，防止内容跳动

**推理文本自动滚动**：`ReasoningText` 在流式传输时通过 `MutationObserver` 监听内容变化并自动滚动到底部，用户向上滚动时暂停

### 3.5 ToolGroup & ToolFallback — 工具调用 UI

**ToolGroup** 将多个连续的工具调用分组为可折叠区域：

```typescript
const ToolGroupImpl = ({ children, startIndex, endIndex }) => {
  const toolCount = endIndex - startIndex + 1;
  // 单个工具调用和 artifact 工具直接渲染，不折叠
  if (toolCount <= 1 || containsArtifactTool) return <>{children}</>;

  return (
    <ToolGroupRoot>
      <ToolGroupTrigger count={toolCount} active={...} />
      <ToolGroupContent>{children}</ToolGroupContent>
    </ToolGroupRoot>
  );
};
```

**ToolFallback** 为未注册专用 UI 的工具提供通用展示：

```typescript
const ToolFallbackImpl = ({ toolName, argsText, result, status }) => (
  <ToolFallbackRoot>
    <ToolFallbackTrigger toolName={toolName} status={status} />
    <ToolFallbackContent>
      <ToolFallbackError status={status} />
      <ToolFallbackArgs argsText={argsText} />
      <ToolFallbackResult result={result} />
    </ToolFallbackContent>
  </ToolFallbackRoot>
);
```

**MCP 工具名格式化**：`mcp__serverName__toolName` → `serverName · toolName`

**状态图标映射**：

```typescript
const statusIconMap: Record<ToolStatus, ElementType> = {
  running: LoaderIcon,     // 旋转加载
  complete: CheckIcon,     // 对勾
  incomplete: XCircleIcon, // 叉号
  "requires-action": AlertCircleIcon, // 警告
};
```

### 3.6 Attachment — 附件系统

Attachment 组件处理图片和文件附件的预览、上传和删除：

```typescript
const AttachmentUI = () => {
  const isComposer = aui.attachment.source === "composer";
  return (
    <Tooltip>
      <AttachmentPrimitive.Root>
        <AttachmentPreviewDialog>  {/* 点击放大 */}
          <TooltipTrigger>
            <button className="size-14 rounded-[14px] border bg-muted">
              <AttachmentThumb />  {/* 缩略图 */}
            </button>
          </TooltipTrigger>
        </AttachmentPreviewDialog>
        {isComposer && <AttachmentRemove />}  {/* 删除按钮 */}
      </AttachmentPrimitive.Root>
    </Tooltip>
  );
};
```

**图片预览 Dialog**：点击缩略图打开 Dialog 查看大图，最大宽度 `sm:max-w-3xl`

**ObjectURL 管理**：`useFileSrc` 钩子自动创建和清理 `URL.createObjectURL`，防止内存泄漏

### 3.7 Image — 图片消息组件

Image 组件实现了完整的图片消息渲染，包含缩放、下载、复制和重新生成：

```typescript
const ImageImpl: ImageMessagePartComponent = (props) => {
  const { image, filename, status } = props;

  if (status?.type === "running") return <ImageRoot><ImageGenerating /></ImageRoot>;
  if (status?.type === "incomplete" && status.reason === "content-filter")
    return <ImageRoot><ImageContentFilterError /></ImageRoot>;

  return (
    <ImageRoot>
      <ImageZoom src={image} alt={alt}>
        <ImagePreview src={image} alt={alt} />
      </ImageZoom>
      <ImageFilename>{filename}</ImageFilename>
    </ImageRoot>
  );
};
```

**ImageZoom**：点击图片通过 `createPortal` 在 `document.body` 上创建全屏遮罩层，支持 ESC 关闭和点击关闭

**CVA 变体**：`variant`（outline/ghost/muted）和 `size`（sm/default/lg/full）

**Data URI 处理**：`dataUriToBlob` 和 `downloadImagePart` 工具函数处理 base64 图片的下载和复制

### 3.8 AudioPlayer — 音频播放器

AudioPlayer 是一个轻量级音频播放组件：

```typescript
export const AudioPlayer = ({ src }: { src: string }) => {
  const audioRef = useRef<HTMLAudioElement>(null);
  const [isPlaying, setIsPlaying] = useState(false);
  const [progress, setProgress] = useState(0);
  // 播放/暂停、进度条拖拽、时间格式化、下载
};
```

**UI 结构**：播放按钮 + 进度条 + 时间显示 + 下载按钮，最大宽度 `max-w-md`

### 3.9 Badge — 徽章组件

Badge 使用 CVA 实现 8 种语义变体：

```typescript
const badgeVariants = cva("...", {
  variants: {
    variant: {
      outline, secondary, muted, ghost,
      info: "bg-blue-100 text-blue-700 dark:bg-blue-900/50",
      warning: "bg-amber-100 text-amber-700 dark:bg-amber-900/50",
      success: "bg-emerald-100 text-emerald-700 dark:bg-emerald-900/50",
      destructive: "bg-red-100 text-red-700 dark:bg-red-900/50",
    },
    size: { sm, default, lg },
  },
});
```

语义色变体（info/warning/success/destructive）使用硬编码颜色而非 CSS 变量，确保在亮暗模式下都有正确的视觉表现。

---

## 4. 布局组件

### 4.1 DashboardLayout

```typescript
function DashboardLayout({ className, children, ...props }) {
  return (
    <div className="min-h-screen w-full bg-background flex justify-center">
      <div className="w-full max-w-7xl px-6 py-8 lg:px-8">{children}</div>
    </div>
  );
}
```

简洁的居中布局容器，`max-w-7xl`（80rem）限制最大宽度，响应式内边距。

### 4.2 DashboardGrid

```typescript
const colsVariants = { 3: "lg:grid-cols-3", 4: "lg:grid-cols-4" };

function DashboardGrid({ cols = 3, ...props }) {
  return (
    <div className="grid grid-cols-1 gap-6 md:grid-cols-2 lg:grid-cols-3" />
  );
}
```

响应式网格：移动端 1 列 → 平板 2 列 → 桌面 3/4 列，间距 `gap-6`（1.5rem）。

---

## 5. Tauri 组件

### 5.1 StartupScreen — 启动画面

StartupScreen 是 Tauri 桌面应用启动时的全屏状态界面，根据后端状态渲染不同内容：

```mermaid
stateDiagram-v2
    [*] --> checking
    checking --> not_installed
    checking --> starting
    checking --> running
    not_installed --> installing
    installing --> install_error
    installing --> needs_elevation
    needs_elevation --> installing
    install_error --> installing
    installing --> repairing
    repairing --> repair_error
    repair_error --> repairing
    starting --> running
    starting --> error
    starting --> stopped
    stopped --> starting
    error --> starting
    running --> [*]
```

**9 种状态**，每种状态对应独立的渲染组件：
- `CheckingContent`：Logo + 旋转指示器
- `NotInstalledContent`：Logo + ShimmerButton "Get Started"
- `InstallingContent`：7 步安装进度（"Detecting your system" → "Finalizing setup"）
- `InstallErrorContent` / `RepairErrorContent`：错误信息 + 诊断复制 + 重试
- `NeedsElevationContent`：权限提升请求，显示需要安装的系统包
- `StartingContent`：服务器启动中
- `StoppedContent`：服务器已停止，手动启动按钮
- `ErrorContent`：通用错误

**AnimatePresence 过渡**：状态切换时使用 Framer Motion 的 `AnimatePresence mode="wait"` 实现淡入淡出

**诊断复制**：`DiagnosticsCopyActions` 组件支持将诊断信息复制到剪贴板，失败时降级为手动选择复制

### 5.2 UpdateBanner — 更新横幅

UpdateBanner 是固定在右上角的更新通知卡片：

```typescript
export function UpdateBanner({ status, info, dismissed, lastFailure, ... }) {
  const show = showFailure || (showAvailable && Boolean(info));
  return (
    <AnimatePresence>
      {show && (
        <motion.div
          className="fixed top-4 right-4 z-[9999] w-[380px]"
          initial={{ opacity: 0, y: -12, scale: 0.96 }}
          animate={{ opacity: 1, y: 0, scale: 1 }}
          exit={{ opacity: 0, y: -8, scale: 0.97 }}
        >
          <div className="corner-squircle border bg-background/95 backdrop-blur-md">
            {/* 树懒 emoji + 版本号 + 操作按钮 */}
          </div>
        </motion.div>
      )}
    </AnimatePresence>
  );
}
```

**两种场景**：
- 新版本可用：显示版本号 + "Update Now" 按钮
- 更新失败：显示错误信息 + "Copy Diagnostics" + "Retry Update"

**Linux 包管理适配**：`manual_linux_package` 模式下，更新按钮变为 "Open Release Page"，引导用户手动下载

### 5.3 WindowTitlebar — 自定义窗口标题栏

WindowTitlebar 为 Windows/Linux 实现自定义窗口装饰（macOS 使用原生标题栏）：

```typescript
export function shouldUseCustomWindowTitlebar(): boolean {
  if (!isTauri) return false;
  const platform = getClientPlatform();
  if (!platform || platform.includes("mac")) return false;
  return CUSTOM_TITLEBAR_PLATFORMS.some(token => platform.includes(token));
}
```

**窗口控制按钮**：最小化、最大化/还原、关闭，使用纯 CSS 绘制的图标（`MinimizeGlyph`、`MaximizeGlyph`、`RestoreGlyph`、`CloseGlyph`）

**拖拽移动**：标题栏区域 `onMouseDown` 调用 `appWindow.startDragging()`

**双击最大化**：`onDoubleClick` 调用 `appWindow.toggleMaximize()`

**边缘拖拽调整大小**：8 个方向的隐形拖拽区域（4 边 + 4 角），通过 `appWindow.startResizeDragging(direction)` 实现

**侧边栏表面**：`showSidebarSurface` 属性在标题栏左侧渲染与侧边栏等宽的区域，根据 pinned 状态动态调整宽度

---

## 6. 全局组件

### 6.1 AppSidebar — 应用侧边栏

AppSidebar 是整个应用的导航中枢（~1310 行），组合了 Sidebar UI 组件和多个业务模块：

```mermaid
graph TB
    AppSidebar --> SidebarHeader["SidebarHeader<br/>Logo + 折叠按钮"]
    AppSidebar --> QuickActions["快速操作<br/>New Chat + Search"]
    AppSidebar --> SidebarContent
    SidebarContent --> ProjectsNav["Projects 导航"]
    SidebarContent --> TrainSection["Train 分组<br/>Train + Recipes + Export"]
    SidebarContent --> ChatRecents["Recents 分组<br/>最近对话列表"]
    SidebarContent --> RunHistory["Runs 分组<br/>训练运行历史"]
    AppSidebar --> SidebarFooter["SidebarFooter<br/>用户菜单"]
    SidebarFooter --> UserMenu["用户下拉菜单<br/>Settings/API/Theme/Tour/Logout/Shutdown"]
```

**导航项组件**：

```typescript
function NavItem({ icon, label, active, disabled, onClick, dataTour }) {
  return (
    <SidebarMenuItem>
      <SidebarMenuButton
        tooltip={label}
        isActive={active}
        className="sidebar-nav-btn h-[33px] rounded-[11px] gap-[8.5px] px-2.5 font-medium"
      >
        <HugeiconsIcon icon={icon} strokeWidth={1.75} className="size-icon!" />
        <span className="text-[14.5px] tracking-nav">{label}</span>
      </SidebarMenuButton>
    </SidebarMenuItem>
  );
}
```

**训练运行状态指示器**：

```typescript
function runStatusDotClass(status) {
  switch (status) {
    case "running":  return "bg-blue-500 animate-pulse";
    case "completed": return "bg-emerald-500";
    case "stopped":  return "bg-amber-500";
    case "error":    return "bg-red-500";
  }
}
```

**上下文菜单**：对话项支持重命名、移动到项目、删除；训练运行支持重命名和删除

**删除确认对话框**：项目删除支持可选的"删除文件和沙盒文件夹"开关

**底部渐变遮罩**：列表可滚动时在 Footer 上方显示渐变遮罩，到达底部时隐藏（Gemini 风格）

**国际化**：所有用户可见文本通过 `useT()` 钩子获取翻译

### 6.2 Navbar — 导航栏

Navbar 是一个极简的顶部导航栏，仅在移动端显示侧边栏触发按钮：

```typescript
export function Navbar() {
  const { isMobile } = useSidebar();
  if (!isMobile) return <header className="absolute top-0 inset-x-0 z-40 h-[48px] pointer-events-none" />;
  return (
    <header className="absolute top-0 inset-x-0 z-40 h-[48px] pointer-events-none">
      <SidebarTrigger className="pointer-events-auto !size-[34px]" />
    </header>
  );
}
```

桌面端渲染一个透明的 48px 占位 header（为浮动 Composer 提供顶部间距），移动端显示侧边栏切换按钮。

---

## 7. 设计系统

### 7.1 主题系统

项目使用 CSS 变量驱动的主题系统，支持亮色/暗色模式切换：

- **基础色**：`neutral`（shadcn/ui 配置）
- **语义色**：`primary`、`secondary`、`destructive`、`muted`、`accent` 等
- **组件色**：`sidebar-*`、`popover-*`、`card-*` 等

**暗色模式**：通过 `dark:` Tailwind 变体实现，部分组件使用 `dark:invert`（如 OpenAI Logo）或独立的暗色样式

#### 主题系统工作原理

```mermaid
flowchart TD
    A["CSS 变量定义<br/>globals.css"] --> B{"主题切换"}
    B -->|亮色| C["亮色变量集<br/>:root"]
    B -->|暗色| D["暗色变量集<br/>.dark"]
    C --> E["语义色映射<br/>--primary / --secondary / ..."]
    D --> E
    E --> F["Tailwind 引用<br/>bg-primary / text-muted-foreground"]
    F --> G["组件样式<br/>Button / Dialog / Card / ..."]
    G --> H["运行时切换<br/>class 切换 dark 类名"]
    H --> B
```

### 7.2 样式约定

| 约定 | 实现 | 示例 |
|------|------|------|
| **圆角** | `rounded-4xl`（~2rem）或 `corner-squircle` | Button、Dialog、Card |
| **图标** | Hugeicons（`@hugeicons/react`） | `HugeiconsIcon icon={XxxIcon} strokeWidth={1.75}` |
| **间距** | 4px 基数 | `gap-2`（8px）、`px-3`（12px）、`py-2`（8px） |
| **字体** | `font-heading`（品牌标题）、`font-mono`（代码） | 侧边栏标题、终端 |
| **字重** | `font-medium`（500）或 `font-[450]` | 导航项、消息文本 |
| **data-slot** | 每个组件根元素标注 | `data-slot="button"`、`data-slot="sidebar"` |
| **data-variant** | 变体通过 data 属性传递 | `data-variant="outline"`、`data-size="sm"` |
| **组选择器** | `group/name` + `group-data-[...]` | `group/sidebar-wrapper`、`group-data-[collapsible=icon]` |

### 7.3 组件组合模式

**1. CVA + data 属性模式**：

```typescript
// 定义变体
const buttonVariants = cva("base classes", { variants: { variant: {...}, size: {...} } });
// 渲染时设置 data 属性
<div data-slot="button" data-variant={variant} data-size={size}
  className={cn(buttonVariants({ variant, size }), className)} />
// 子组件通过 group-data 选择器响应
"group-data-[collapsible=icon]:w-[32px]"
```

**2. Context + Compound 组件模式**：

```typescript
// 父组件提供 Context
const SidebarContext = createContext<SidebarContextProps | null>(null);
// 子组件消费 Context
function useSidebar() { return useContext(SidebarContext); }
// 导出复合组件
export { Sidebar, SidebarContent, SidebarHeader, SidebarFooter, ... }
```

**3. 受控/非受控双模式**：

```typescript
const isControlled = controlledOpen !== undefined;
const isOpen = isControlled ? controlledOpen : uncontrolledOpen;
const handleOpenChange = (open) => {
  if (!isControlled) setUncontrolledOpen(open);
  controlledOnOpenChange?.(open);
};
```

**4. Portal 容器继承**：

```typescript
// Dialog 提供 Portal 容器
<DialogPortalContainerContext.Provider value={container}>
// Sheet 继承并重新提供
<DialogPortalContainerContext.Provider value={contentEl}>
// Select 消费
const dialogContainer = useDialogPortalContainer();
<SelectPrimitive.Portal container={container ?? dialogContainer ?? undefined} />
```

这种模式确保嵌套在 Dialog/Sheet 中的 Select 等组件的弹出层正确渲染在父容器内。

**5. 滚动锁定模式**：

`useCollapseScrollLock` 钩子在折叠动画期间锁定视口滚动位置，防止折叠内容导致页面跳动。Reasoning、ToolGroup、ToolFallback 三个组件共享此模式。

### 7.4 组件依赖关系图

```mermaid
graph TB
    subgraph "基础 UI"
        Button
        Dialog
        Sheet
        Tooltip
        Tabs
        Card
        Input
        Select
        Command
    end

    subgraph "Assistant UI"
        Thread
        MarkdownText
        ModelSelector
        Reasoning
        ToolGroup
        ToolFallback
        Attachment
        Image
        AudioPlayer
    end

    subgraph "应用层"
        AppSidebar
        Navbar
        StartupScreen
        UpdateBanner
        WindowTitlebar
    end

    Dialog --> Button
    Sheet --> Button
    Sheet --> Dialog
    Command --> Dialog
    Command --> Input
    Select --> Dialog

    Thread --> MarkdownText
    Thread --> Reasoning
    Thread --> ToolGroup
    Thread --> ToolFallback
    Thread --> Attachment
    Thread --> Image
    Thread --> Button
    Thread --> Tooltip
    Thread --> Dialog
    Thread --> Tabs
    MarkdownText --> AudioPlayer

    ModelSelector --> Popover
    ModelSelector --> Tabs
    ModelSelector --> Input

    AppSidebar --> Sidebar
    AppSidebar --> Button
    AppSidebar --> Dialog
    AppSidebar --> Input
    AppSidebar --> Tooltip
    AppSidebar --> DropdownMenu

    StartupScreen --> ShimmerButton
    UpdateBanner --> Button
    WindowTitlebar --> Sidebar
```

---

## 总结

Unsloth Studio 的 UI 组件库体现了以下设计哲学：

1. **shadcn/ui 为基，深度定制**：不满足于 shadcn/ui 的默认样式，在圆角（`rounded-4xl`/`corner-squircle`）、动画（Spring/Framer Motion）、交互（Pin 模式/IME 兼容）等方面进行了大量定制

2. **复合组件优先**：Sidebar、Thread、AppSidebar 等组件都是复合组件，通过 Context + Compound 模式提供灵活的组合能力

3. **性能意识**：RAF 合并（MarkdownText）、IntersectionObserver（Terminal）、延迟收缩（Thread Spacer）等优化确保流畅的用户体验

4. **平台适配**：Tauri CSP 适配（Confetti）、自定义标题栏（WindowTitlebar）、移动端 Sheet 化（Sidebar）等确保跨平台一致性

5. **可访问性**：`data-slot` 标注、`aria-label`、`sr-only` 文本、焦点可见性、键盘快捷键等贯穿所有组件
