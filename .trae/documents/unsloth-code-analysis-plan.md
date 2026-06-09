# Unsloth 项目代码深度分析计划

## 项目概述

Unsloth 是一个开源的大语言模型（LLM）高效微调与推理框架，由两大部分组成：
1. **核心 Python 库** (`/workspace/unsloth/`)：提供模型加载、LoRA 微调、GGUF 导出、自定义 Triton/CUDA 内核等核心能力
2. **Studio 桌面应用** (`/workspace/studio/`)：基于 Tauri + React + FastAPI 构建的全功能 GUI，覆盖训练、推理、数据配方、导出等完整工作流

---

## 分析文档结构

最终输出将保存在 `/workspace/ReadCode/` 文件夹中，包含以下文档：

```
ReadCode/
├── 01-项目总览与架构.md          # 项目全局架构、技术栈、模块关系
├── 02-核心库-模型加载与注册.md    # unsloth/models/ + unsloth/registry/
├── 03-核心库-自定义内核.md        # unsloth/kernels/ 全部内核详解
├── 04-核心库-训练与优化器.md      # unsloth/trainer.py + optimizers/
├── 05-核心库-保存与导出.md        # unsloth/save.py + chat_templates.py + tokenizer_utils.py
├── 06-核心库-数据处理.md          # unsloth/dataprep/ + utils/
├── 07-Studio后端-架构与路由.md    # studio/backend/ 整体架构
├── 08-Studio后端-推理引擎.md      # inference/ + orchestrator/ + providers
├── 09-Studio后端-训练引擎.md      # training/ + worker/
├── 10-Studio后端-数据配方与导出.md # data_recipe/ + export/
├── 11-Studio后端-认证与基础设施.md # auth/ + storage/ + utils/
├── 12-Studio前端-架构与路由.md    # 前端整体架构、路由、状态管理
├── 13-Studio前端-聊天功能.md      # features/chat/ 详解
├── 14-Studio前端-数据配方与导出.md # features/data-recipes/ + recipe-studio/ + export/
├── 15-Studio前端-UI组件库.md      # components/ui/ + assistant-ui/
├── 16-Tauri桌面应用.md            # src-tauri/ Rust 代码详解
├── 17-测试体系.md                 # tests/ 全部测试结构与策略
├── 18-CI-CD与构建系统.md          # .github/workflows/ + 构建脚本
```

---

## 各文档详细分析内容

### 01-项目总览与架构.md

**目标**：建立对整个项目的宏观理解

**分析内容**：
- 项目定位与核心价值主张（2x 更快的微调速度、内存优化）
- 技术栈全景图：Python (PyTorch + Triton) + FastAPI + React/TypeScript + Tauri/Rust
- 顶层目录结构与各模块职责
- 核心库与 Studio 的关系图
- 数据流：从数据准备 → 模型加载 → 训练 → 推理 → 导出
- 关键配置文件分析：`pyproject.toml`（1344行，包含完整依赖与构建配置）
- 安装与部署流程：`install.sh`、`setup.sh`、Colab 支持
- 许可证与贡献指南

**涉及文件**：
- `/workspace/README.md`
- `/workspace/pyproject.toml`
- `/workspace/install.sh`
- `/workspace/cli.py`
- `/workspace/unsloth/__init__.py`
- `/workspace/unsloth/_auto_install.py`
- `/workspace/unsloth/_gpu_init.py`
- `/workspace/unsloth/device_type.py`
- `/workspace/unsloth/import_fixes.py`

---

### 02-核心库-模型加载与注册.md

**目标**：深入理解 Unsloth 如何加载、注册、适配不同 LLM 架构

**分析内容**：
- **模型注册表** (`unsloth/registry/`)：
  - `registry.py`：注册机制原理，如何将模型名映射到实现类
  - `_llama.py`、`_mistral.py`、`_qwen.py`、`_gemma.py`、`_phi.py`、`_deepseek.py`：各厂商模型的注册逻辑
  - `REGISTRY.md`：注册表文档
- **模型加载器** (`unsloth/models/loader.py`)：
  - `FastLanguageModel.from_pretrained`：主入口，800+ 行核心逻辑
  - 量化支持：4-bit (bitsandbytes)、8-bit、FP8 量化的加载路径
  - LoRA 适配器加载与合并
  - 模型分发：如何根据架构类型路由到对应实现
- **模型加载工具** (`unsloth/models/loader_utils.py`)：
  - Tokenizer 处理、量化配置
- **各模型实现**：
  - `llama.py`：LLaMA 系列的基础实现，RoPE 缩放、注意力机制
  - `mistral.py`：Mistral 架构特化
  - `qwen2.py`、`qwen3.py`、`qwen3_moe.py`：Qwen 系列及 MoE 变体
  - `gemma.py`、`gemma2.py`：Google Gemma 系列
  - `llama4.py`、`glm4_moe.py`：LLaMA 4 和 GLM4 MoE
  - `cohere.py`、`falcon_h1.py`、`granite.py`：其他架构
  - `vision.py`：视觉语言模型支持
  - `dpo.py`、`rl.py`、`rl_replacements.py`：DPO 和 RL 训练适配
  - `sentence_transformer.py`：句子嵌入模型
  - `mapper.py`：模型架构映射工具
  - `_utils.py`：版本控制、量化工具、注意力机制集成点

**涉及文件**：
- `/workspace/unsloth/registry/` 全部文件
- `/workspace/unsloth/models/` 全部文件

---

### 03-核心库-自定义内核.md

**目标**：深入理解 Unsloth 性能优化的核心——自定义 Triton/CUDA 内核

**分析内容**：
- **Fast LoRA 内核** (`kernels/fast_lora.py`，735行)：
  - 自定义 autograd Function 实现前向/反向传播
  - MLP 层和注意力投影的 LoRA 优化
  - 融合 LoRA A/B 矩阵计算，减少 kernel launch 开销
- **RoPE 嵌入内核** (`kernels/rope_embedding.py`，439行)：
  - Triton 实现的旋转位置编码
  - 优化的位置编码应用方式
- **交叉熵损失内核** (`kernels/cross_entropy_loss.py`，464行)：
  - Triton 优化的交叉熵计算
  - 融合 log_softmax + nll_loss，避免中间张量
- **MoE 内核** (`kernels/moe/`)：
  - `grouped_gemm/`：分组 GEMM 内核（前向 + 反向）
  - `kernels/autotuning.py`、`tuning.py`：自动调优机制
  - `reference/`：参考实现（llama4_moe、qwen3_moe）
  - `benchmark/`：性能基准测试
- **其他内核**：
  - `flex_attention.py`：灵活注意力机制
  - `fp8.py`：FP8 量化工具
  - `geglu.py`、`swiglu.py`：GLU 激活函数优化
  - `layernorm.py`、`rms_layernorm.py`：归一化层优化
  - `utils.py`：内核工具函数（设备管理、CUDA 设置）
- **内核设计理念**：
  - 为什么选择 Triton 而非纯 CUDA
  - 融合内核（fused kernel）策略
  - 自动调优（autotuning）机制
  - 内存访问优化模式

**涉及文件**：
- `/workspace/unsloth/kernels/` 全部文件

---

### 04-核心库-训练与优化器.md

**目标**：理解 Unsloth 的训练流程与优化器实现

**分析内容**：
- **UnslothTrainer** (`unsloth/trainer.py`，602行)：
  - 继承自 HuggingFace SFTTrainer 的扩展
  - Embedding 学习率优化器处理
  - Q-GaLore 优化器集成
  - Auto packing 与 padding-free 训练
  - 训练参数与回调机制
- **优化器** (`unsloth/optimizers/`)：
  - `q_galore_adamw.py`：Q-GaLore AdamW 优化器
  - `q_galore_projector.py`：Q-GaLore 投影器
- **注意力调度** (`unsloth/utils/attention_dispatch.py`)：
  - Flash Attention / SDPA / eager 注意力的自动选择
- **Packing 工具** (`unsloth/utils/packing.py`)：
  - 训练数据打包优化
- **HuggingFace Hub 工具** (`unsloth/utils/hf_hub.py`)：
  - 模型下载与上传

**涉及文件**：
- `/workspace/unsloth/trainer.py`
- `/workspace/unsloth/optimizers/` 全部文件
- `/workspace/unsloth/utils/` 全部文件

---

### 05-核心库-保存与导出.md

**目标**：理解模型保存、GGUF 导出、Chat Template 处理的完整流程

**分析内容**：
- **模型保存** (`unsloth/save.py`，2500行)：
  - `save_to_gguf`：完整的 GGUF 转换流程
  - GGUF 量化方法（Q2_K 到 Q8_0 等）
  - HuggingFace Hub 上传（含 GGUF 支持）
  - 模型合并（LoRA 合并回基座模型）
  - llama.cpp 工具链集成
- **Chat 模板** (`unsloth/chat_templates.py`，2800行)：
  - 多模型聊天模板定义（LLaMA、Mistral、Gemma 等）
  - EOS token 处理
  - 模板获取与应用逻辑
- **Tokenizer 工具** (`unsloth/tokenizer_utils.py`，1750行)：
  - SentencePiece tokenizer 修复
  - Chat template 应用
  - GGUF tokenizer 问题修复
- **Ollama 模板映射** (`unsloth/ollama_template_mappers.py`)

**涉及文件**：
- `/workspace/unsloth/save.py`
- `/workspace/unsloth/chat_templates.py`
- `/workspace/unsloth/tokenizer_utils.py`
- `/workspace/unsloth/ollama_template_mappers.py`

---

### 06-核心库-数据处理.md

**目标**：理解数据预处理与合成数据生成

**分析内容**：
- **数据准备** (`unsloth/dataprep/`)：
  - `raw_text.py`：原始文本处理
  - `synthetic.py`：合成数据生成
  - `synthetic_configs.py`：合成数据配置
- **工具函数** (`unsloth/utils/`)：
  - `attention_dispatch.py`：注意力调度
  - `packing.py`：数据打包
  - `hf_hub.py`：HuggingFace Hub 交互

**涉及文件**：
- `/workspace/unsloth/dataprep/` 全部文件
- `/workspace/unsloth/utils/` 全部文件

---

### 07-Studio后端-架构与路由.md

**目标**：理解 Studio 后端的整体架构与 API 设计

**分析内容**：
- **FastAPI 应用** (`studio/backend/main.py`，748行)：
  - 应用生命周期管理（lifespan context manager）
  - 硬件检测与初始化
  - 路由注册（认证、训练、模型、数据集等）
  - 中间件配置
  - CORS、日志、错误处理
- **API 路由** (`studio/backend/routes/`)：
  - `auth.py`：认证端点（登录、注册、速率限制）
  - `training.py`：训练启动/停止/状态
  - `models.py`：模型列表/配置/加载
  - `datasets.py`：数据集上传/格式检查
  - `inference.py`：推理端点（OpenAI 兼容 API）
  - `export.py`：模型导出
  - `chat_history.py`：聊天历史
  - `settings.py`：应用设置
  - `providers.py`：外部 AI 提供商
  - `mcp_servers.py`：MCP 服务器管理
  - `training_history.py`：训练历史
  - `data_recipe/`：数据配方子路由（jobs、mcp、seed、validate）
- **Pydantic 模型** (`studio/backend/models/`)：
  - 请求/响应 schema 定义
  - auth.py、training.py、models.py、datasets.py 等
- **启动与运行**：
  - `run.py`：服务器启动入口
  - `startup_banner.py`：启动横幅
  - `colab.py`：Colab 环境支持

**涉及文件**：
- `/workspace/studio/backend/main.py`
- `/workspace/studio/backend/run.py`
- `/workspace/studio/backend/routes/` 全部文件
- `/workspace/studio/backend/models/` 全部文件
- `/workspace/studio/backend/startup_banner.py`
- `/workspace/studio/backend/colab.py`

---

### 08-Studio后端-推理引擎.md

**目标**：深入理解推理引擎的架构与实现

**分析内容**：
- **推理后端** (`studio/backend/core/inference/`)：
  - `inference.py`：InferenceBackend 类，模型加载、生成、流式输出
  - `orchestrator.py`：InferenceOrchestrator，推理子进程管理
  - `llama_cpp.py`：llama.cpp 集成，GGUF 模型加载与 LLM 服务
  - `llama_server_args.py`：llama.cpp 服务器参数配置
  - `mlx_inference.py`：Apple MLX 推理后端
  - `defaults.py`：默认模型与配置
  - `worker.py`：推理工作进程
- **外部提供商** (`studio/backend/core/inference/`)：
  - `external_provider.py`：外部 AI API 调用
  - `providers.py`：提供商管理
  - `pricing.py`：API 定价计算
  - `anthropic_compat.py`：Anthropic API 兼容层
- **工具与扩展**：
  - `tools.py`：工具调用支持
  - `tool_call_parser.py`：工具调用解析
  - `mcp_client.py`：MCP 协议客户端
  - `safetensors_agentic.py`：SafeTensors 代理能力
  - `chat_template_helpers.py`：聊天模板辅助
  - `audio_codecs.py`：音频编解码
  - `_html_to_md.py`：HTML 转 Markdown
  - `key_exchange.py`：密钥交换
- **推理配置** (`studio/backend/utils/inference/`)：
  - `inference_config.py`：推理配置管理

**涉及文件**：
- `/workspace/studio/backend/core/inference/` 全部文件
- `/workspace/studio/backend/utils/inference/` 全部文件

---

### 09-Studio后端-训练引擎.md

**目标**：理解 Studio 如何编排训练任务

**分析内容**：
- **训练后端** (`studio/backend/core/training/`)：
  - `training.py`：TrainingBackend 类，训练子进程编排
  - `trainer.py`：训练器封装
  - `worker.py`：训练工作进程
  - `resume.py`：训练恢复逻辑
- **训练配置** (`studio/backend/assets/configs/`)：
  - `lora_text.yaml`：LoRA 文本训练默认配置
  - `full_finetune.yaml`：全量微调配置
  - `vision_lora.yaml`：视觉 LoRA 配置
  - `inference_defaults.json`：推理默认配置
  - `model_defaults/default.yaml`：模型默认配置
- **数据集工具** (`studio/backend/utils/datasets/`)：
  - `chat_templates.py`、`data_collators.py`、`format_conversion.py`
  - `format_detection.py`、`dataset_utils.py`、`raw_text.py`
  - `llm_assist.py`、`model_mappings.py`、`vlm_processing.py`
  - `dataset_none_detect.py`
- **模型工具** (`studio/backend/utils/models/`)：
  - `checkpoints.py`、`gguf_metadata.py`、`model_config.py`

**涉及文件**：
- `/workspace/studio/backend/core/training/` 全部文件
- `/workspace/studio/backend/assets/configs/` 全部文件
- `/workspace/studio/backend/utils/datasets/` 全部文件
- `/workspace/studio/backend/utils/models/` 全部文件

---

### 10-Studio后端-数据配方与导出.md

**目标**：理解数据配方系统与模型导出流程

**分析内容**：
- **数据配方** (`studio/backend/core/data_recipe/`)：
  - `service.py`：配方创建、验证、执行
  - `huggingface.py`：HuggingFace 数据集集成
  - `jsonable.py`：JSON 序列化
  - `local_callable_validators.py`：本地可调用验证器
  - `jobs/`：任务管理（manager.py、worker.py、parse.py、types.py、constants.py）
  - `oxc-validator/`：OXC 验证器（Node.js 实现）
- **导出** (`studio/backend/core/export/`)：
  - `export.py`：导出逻辑
  - `orchestrator.py`：导出编排
  - `worker.py`：导出工作进程
- **插件** (`studio/backend/plugins/`)：
  - `data-designer-github-repo-seed/`：GitHub 仓库种子
  - `data-designer-unstructured-seed/`：非结构化数据种子

**涉及文件**：
- `/workspace/studio/backend/core/data_recipe/` 全部文件
- `/workspace/studio/backend/core/export/` 全部文件
- `/workspace/studio/backend/plugins/` 全部文件

---

### 11-Studio后端-认证与基础设施.md

**目标**：理解认证系统、存储层与工具函数

**分析内容**：
- **认证** (`studio/backend/auth/`)：
  - `authentication.py`：JWT 令牌生成与验证
  - `hashing.py`：密码哈希
  - `storage.py`：认证数据存储
- **存储** (`studio/backend/storage/`)：
  - `studio_db.py`：Studio 主数据库
  - `providers_db.py`：提供商数据库
  - `mcp_servers_db.py`：MCP 服务器数据库
- **状态管理** (`studio/backend/state/`)：
  - `tool_policy.py`：工具策略
- **日志** (`studio/backend/loggers/`)：
  - `config.py`、`handlers.py`
- **工具函数** (`studio/backend/utils/`)：
  - `hardware/`：硬件检测（GPU、AMD、NVIDIA、VRAM 估算）
  - `paths/`：路径管理
  - `utils.py`、`cpu_threads.py`、`cache_cleanup.py` 等
- **平台兼容** (`studio/backend/_platform_compat.py`)

**涉及文件**：
- `/workspace/studio/backend/auth/` 全部文件
- `/workspace/studio/backend/storage/` 全部文件
- `/workspace/studio/backend/state/` 全部文件
- `/workspace/studio/backend/loggers/` 全部文件
- `/workspace/studio/backend/utils/` 全部文件
- `/workspace/studio/backend/_platform_compat.py`

---

### 12-Studio前端-架构与路由.md

**目标**：理解前端整体架构

**分析内容**：
- **应用入口与路由** (`studio/frontend/src/app/`)：
  - `main.tsx`：React 入口
  - `app.tsx`：主应用组件（路由、认证守卫、主题）
  - `router.tsx`：TanStack Router 路由定义
  - `auth-guards.ts`：认证守卫
  - `provider.tsx`：全局 Provider
  - `routes/`：各页面路由（chat、studio、export、data-recipes、settings 等）
- **配置** (`studio/frontend/src/config/`)：
  - `env.ts`：环境变量
  - `training.ts`：训练配置
- **Hooks** (`studio/frontend/src/hooks/`)：
  - GPU 信息、硬件信息、HF 搜索、Tauri 后端等
- **状态管理** (`studio/frontend/src/stores/`)：
  - training.ts：训练状态
- **类型定义** (`studio/frontend/src/types/`)：
  - training.ts、index.ts
- **工具库** (`studio/frontend/src/lib/`)：
  - api-base.ts：API 客户端基类
  - vram.ts、hf-cache.ts、toast.ts 等
- **国际化** (`studio/frontend/src/i18n/`)：
  - 多语言支持
- **构建配置**：
  - `vite.config.ts`、`tsconfig.json`、`package.json`

**涉及文件**：
- `/workspace/studio/frontend/src/app/` 全部文件
- `/workspace/studio/frontend/src/config/` 全部文件
- `/workspace/studio/frontend/src/hooks/` 全部文件
- `/workspace/studio/frontend/src/stores/` 全部文件
- `/workspace/studio/frontend/src/types/` 全部文件
- `/workspace/studio/frontend/src/lib/` 全部文件
- `/workspace/studio/frontend/src/i18n/` 全部文件
- `/workspace/studio/frontend/vite.config.ts`
- `/workspace/studio/frontend/package.json`

---

### 13-Studio前端-聊天功能.md

**目标**：深入理解聊天功能的完整实现

**分析内容**：
- **聊天页面** (`studio/frontend/src/features/chat/`)：
  - `chat-page.tsx`：主聊天页面
  - `runtime-provider.tsx`：运行时 Provider
  - `shared-composer.tsx`：消息编辑器
  - `thread-sidebar.tsx`：对话侧边栏
  - `chat-settings-sheet.tsx`：聊天设置
  - `chat-providers-dialog.tsx`：提供商选择
  - `chat-mcp-servers-dialog.tsx`：MCP 服务器配置
  - `projects-page.tsx`：项目管理
- **API 层** (`chat/api/`)：
  - `chat-api.ts`、`chat-adapter.ts`、`chat-settings-api.ts`
  - `providers-api.ts`、`mcp-servers-api.ts`、`openai-containers.ts`
- **Artifacts** (`chat/artifacts/`)：
  - 代码执行、HTML 渲染等
- **组件** (`chat/components/`)：
  - 搜索、上下文使用、模型加载状态等
- **Hooks** (`chat/hooks/`)：
  - 模型运行时、项目、搜索等
- **Stores** (`chat/stores/`)：
  - 聊天运行时、搜索、外部提供商
- **工具函数** (`chat/utils/`)：
  - 历史存储、设置存储、导出、格式化等

**涉及文件**：
- `/workspace/studio/frontend/src/features/chat/` 全部文件

---

### 14-Studio前端-数据配方与导出.md

**目标**：理解数据配方可视化编辑器与导出界面

**分析内容**：
- **数据配方** (`studio/frontend/src/features/data-recipes/`)：
  - 页面组件、学习配方、类型定义
  - 内置配方：conversation、github-support-bot、instruction-from-answer 等
- **配方工作室** (`studio/frontend/src/features/recipe-studio/`)：
  - `recipe-studio-page.tsx`：可视化图编辑器
  - `blocks/`：块定义与注册
  - `components/`：图节点、边、浮动按钮等
  - `dialogs/`：配置、导入、预览、处理器对话框
  - `executions/`：执行追踪
  - `hooks/`：图编辑、持久化、执行等
  - `stores/`：配方状态管理
  - `utils/`：配置工厂、验证、布局等
- **导出** (`studio/frontend/src/features/export/`)：
  - `export-page.tsx`：导出页面
  - `api/`：导出 API
  - `components/`：导出对话框、方法选择器、量化选择器

**涉及文件**：
- `/workspace/studio/frontend/src/features/data-recipes/` 全部文件
- `/workspace/studio/frontend/src/features/recipe-studio/` 全部文件
- `/workspace/studio/frontend/src/features/export/` 全部文件

---

### 15-Studio前端-UI组件库.md

**目标**：理解 UI 组件体系

**分析内容**：
- **基础 UI 组件** (`studio/frontend/src/components/ui/`)：
  - 60+ 个 shadcn/ui 组件：button、dialog、tabs、sidebar 等
  - 自定义组件：animated-shiny-text、confetti、shimmer-button 等
- **Assistant UI** (`studio/frontend/src/components/assistant-ui/`)：
  - `thread.tsx`：对话线程
  - `markdown-text.tsx`：Markdown 渲染
  - `model-selector.tsx`：模型选择器
  - `reasoning.tsx`：推理展示
  - `tool-*.tsx`：工具调用 UI（代码执行、图片生成、Python、终端、Web 搜索）
  - `attachment.tsx`、`image.tsx`、`audio-player.tsx`：多媒体支持
- **布局组件** (`studio/frontend/src/components/layout/`)：
  - dashboard-grid、dashboard-layout
- **Tauri 组件** (`studio/frontend/src/components/tauri/`)：
  - 启动画面、更新横幅、窗口标题栏
- **全局组件**：
  - `app-sidebar.tsx`、`navbar.tsx`、`section-card.tsx`

**涉及文件**：
- `/workspace/studio/frontend/src/components/` 全部文件

---

### 16-Tauri桌面应用.md

**目标**：理解 Tauri 桌面应用的完整实现

**分析内容**：
- **主入口** (`studio/src-tauri/src/main.rs`，249行)：
  - 应用初始化、状态管理、插件设置
  - 命令定义、窗口事件处理
  - 日志、托盘图标、子进程清理
- **命令** (`studio/src-tauri/src/commands.rs`)：
  - 前后端交互命令：安装检查、服务器启停、认证、更新、诊断
- **进程管理** (`studio/src-tauri/src/process.rs`)：
  - 后端进程生命周期管理
- **认证** (`studio/src-tauri/src/desktop_auth.rs`)：
  - 桌面端安全认证
- **更新** (`studio/src-tauri/src/update.rs`、`desktop_update_policy.rs`)：
  - 应用更新检查与策略
- **安装** (`studio/src-tauri/src/install.rs`)：
  - 安装状态追踪与系统包管理
- **后端所有权** (`studio/src-tauri/src/desktop_backend_owner.rs`)：
  - 后端进程所有权与协调
- **原生交互** (`studio/src-tauri/src/native_intents.rs`、`native_path_policy.rs`、`native_backend_lease.rs`)：
  - 原生意图、路径策略、后端租约
- **诊断** (`studio/src-tauri/src/diagnostics/`)：
  - 诊断报告生成
- **预检** (`studio/src-tauri/src/preflight/`)：
  - 启动前检查
- **Windows 特定** (`studio/src-tauri/src/windows_job.rs`)：
  - Windows Job Object 管理
- **配置**：
  - `tauri.conf.json`：应用元数据、构建设置、安全策略
  - `Cargo.toml`：Rust 依赖
  - `capabilities/default.json`：权限配置

**涉及文件**：
- `/workspace/studio/src-tauri/` 全部源文件

---

### 17-测试体系.md

**目标**：理解项目的测试策略与覆盖范围

**分析内容**：
- **核心库测试** (`/workspace/tests/`)：
  - `saving/`：模型保存与合并测试（GGUF、HuggingFace、视觉模型等）
  - `qlora/`：QLoRA 训练与合并测试
  - `python/`：Python 层面的单元测试
  - `security/`：供应链安全审计测试
  - `sh/`：Shell 脚本测试
  - `utils/`：评估工具（AIME、OCR、困惑度）
  - 顶层测试：注意力实现、模型注册、LoRA 目标等
- **Studio 后端测试** (`studio/backend/tests/`)：
  - 100+ 测试文件覆盖推理、训练、认证、数据配方、硬件检测等
- **Studio 集成测试** (`/workspace/tests/studio/`)：
  - 安装测试、负载测试、Playwright UI 测试
  - MLX、API、推理冒烟测试
- **MoE 内核测试** (`unsloth/kernels/moe/tests/`)：
  - grouped_gemm、llama4_moe、qwen3_moe 测试

**涉及文件**：
- `/workspace/tests/` 全部目录
- `/workspace/studio/backend/tests/` 关键测试文件
- `/workspace/unsloth/kernels/moe/tests/` 全部文件

---

### 18-CI-CD与构建系统.md

**目标**：理解持续集成与发布流程

**分析内容**：
- **GitHub Actions** (`/workspace/.github/workflows/`)：
  - `consolidated-tests-ci.yml`：综合测试
  - `lint-ci.yml`：代码检查
  - `release-desktop.yml`：桌面版发布
  - `studio-backend-ci.yml`、`studio-frontend-ci.yml`：Studio CI
  - `studio-*-smoke.yml`：各平台冒烟测试（Mac/Windows/Linux）
  - `wheel-smoke.yml`：Python 包测试
  - `mlx-ci.yml`：MLX 支持 CI
  - `security-audit.yml`、`lockfile-audit.yml`：安全审计
- **构建脚本** (`/workspace/scripts/`)：
  - `stamp_studio_release.py`：版本打标
  - `scan_packages.py`、`scan_npm_packages.py`：依赖扫描
  - `lockfile_supply_chain_audit.py`：供应链审计
  - `notebook_validator.py`：Notebook 验证
- **预提交配置** (`.pre-commit-config.yaml`)

**涉及文件**：
- `/workspace/.github/workflows/` 全部文件
- `/workspace/scripts/` 全部文件
- `/workspace/.pre-commit-config.yaml`

---

## 实施步骤

1. 创建 `/workspace/ReadCode/` 目录
2. 按顺序编写 18 个分析文档，每个文档包含：
   - 模块概述与设计理念
   - 架构图（用文本/ASCII 表示）
   - 核心类/函数的详细分析
   - 关键代码段解读（含文件路径和行号引用）
   - 模块间依赖关系
   - 设计模式与最佳实践
3. 每个文档基于实际代码阅读，不臆测

## 假设与决策

- **语言**：所有文档使用中文编写
- **深度**：每个文档需要深入到函数级别的实现细节
- **代码引用**：使用相对路径 + 行号引用实际代码
- **架构图**：使用 Mermaid 或 ASCII 文本图
- **分析顺序**：从核心库到 Studio 应用，从底层到上层
