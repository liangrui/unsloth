# 计划：编写 Unsloth Studio 训练引擎分析文档

## 摘要
创建一份详细的中文代码分析文档，保存到 `/workspace/ReadCode/09-Studio后端-训练引擎.md`，聚焦 Unsloth Studio 后端的训练引擎子系统。文档需涵盖6大主题，深入函数级别分析，包含代码段引用（文件路径+行号）、Mermaid 图表，至少3500字。

## 当前状态分析
- 已完整阅读所有23个源文件（trainer.py 通过分段读取完成）
- 已阅读所有配置文件（lora_text.yaml, full_finetune.yaml, vision_lora.yaml, inference_defaults.json, default.yaml）
- 已阅读辅助文件（model_mappings.py, vlm_processing.py, dataset_none_detect.py）
- 核心文件行号已确认：training.py(TrainingBackend 118行), worker.py(run_training_process 1752行), resume.py, trainer.py(UnslothTrainer 116行)

## 实施步骤

### 步骤1：创建文档目录（如需要）
确保 `/workspace/ReadCode/` 目录存在。

### 步骤2：编写完整分析文档
按照以下6个章节结构编写文档，每个章节包含函数级分析、代码引用和图表：

**1. 训练后端架构**
- TrainingBackend 类（training.py:118）— 子进程编排器
- start_training()（training.py:168）— 启动子进程
- stop_training()（training.py:337）— 停止信号
- force_terminate()（training.py:354）— 强制终止
- _pump_loop()（training.py:489）— 事件泵线程
- _handle_event()（training.py:530）— 事件处理
- _TrainerShim（training.py:456）— 兼容性垫片
- _cleanup_cancelled_checkpoints()（training.py:47）
- DB持久化：_ensure_db_run_created, _finalize_run_in_db, _flush_metrics_to_db
- Mermaid图：训练子进程生命周期

**2. 训练器封装**
- UnslothTrainer 类（trainer.py:116）
- pre_detect_and_load_tokenizer()（trainer.py:159）— 轻量级检测
- load_model()（trainer.py:498）— 模型加载（多分支：text/vlm/audio/csm/whisper/snac/bicodec/dac）
- prepare_model_for_training()（trainer.py:896）— LoRA/全参微调准备
- _create_progress_callback()（trainer.py:249）— 进度回调
- _finalize_training()（trainer.py:379）— 训练收尾
- _apply_csm_forward_fix()（trainer.py:1137）— CSM前向修复
- Mermaid图：模型加载分支决策

**3. 训练恢复**
- resume.py 全部函数
- has_resume_state()（resume.py:22）
- get_resume_checkpoint_path()（resume.py:35）
- can_resume_run()（resume.py:59）
- 恢复流程说明

**4. 训练配置体系**
- lora_text.yaml / full_finetune.yaml / vision_lora.yaml 配置结构
- default.yaml 默认配置
- inference_defaults.json 推理参数
- load_model_defaults()（model_config.py:2067）— 配置加载逻辑
- MODEL_NAME_MAPPING（model_config.py:87）— 模型名映射
- 配置层级：模型特定 > 默认

**5. 数据集工具**
- format_detection.py: detect_dataset_format(), detect_custom_format_heuristic(), detect_multimodal_dataset(), detect_vlm_dataset_structure()
- format_conversion.py: standardize_chat_format(), convert_chatml_to_alpaca(), convert_alpaca_to_chatml(), convert_to_vlm_format()
- dataset_utils.py: check_dataset_format(), format_dataset(), format_and_template_dataset()
- chat_templates.py: get_tokenizer_chat_template(), apply_chat_template_to_dataset()
- data_collators.py: VLMDataCollator, DataCollatorSpeechSeq2SeqWithPadding, DeepSeekOCRDataCollator
- llm_assist.py: llm_generate_vlm_instruction(), llm_classify_columns(), llm_conversion_advisor()
- vlm_processing.py: generate_smart_vlm_instruction()
- dataset_none_detect.py: scan_dataset(), find_none_chatml(), find_none_alpaca()
- raw_text.py: prepare_raw_text_dataset()
- model_mappings.py: TEMPLATE_TO_MODEL_MAPPER, TEMPLATE_TO_RESPONSES_MAPPER
- Mermaid图：数据集处理流水线

**6. 模型工具**
- checkpoints.py: scan_checkpoints(), _read_checkpoint_loss()
- gguf_metadata.py: read_gguf_general_metadata(), pairing_score(), detect_mmproj_file()
- model_config.py: ModelConfig dataclass(2152), from_identifier()(2233), from_lora_path()(2175), is_vision_model()(719), detect_audio_type()(864), is_embedding_model()(1667)
- 模型类型检测流程

### 步骤3：验证
- 确认文档字数 ≥ 3500
- 确认所有代码引用的文件路径和行号准确
- 确认 Mermaid 图表语法正确

## 假设与决策
- trainer.py 因文件过大（153KB），文档中引用基于已读取的部分（1-1600行），对于更后面的部分（如 load_and_format_dataset、start_training 方法），将基于 worker.py 中的调用逻辑推断
- 文档语言：中文
- 代码引用格式：`文件路径:行号`
- Mermaid 图表使用 flowchart 类型
