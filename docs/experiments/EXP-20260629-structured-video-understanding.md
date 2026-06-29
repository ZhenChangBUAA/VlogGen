# EXP-20260629-structured-video-understanding

## 基本信息

- 实验名称：视频素材结构化理解
- 日期：2026-06-29
- 阶段：实验设计，未运行
- 关联路线图：Phase 1 / 视频切帧和基础元数据提取、VLM/ASR/OCR 内容理解
- 核心问题：系统能否把一批微小视频转化为稳定、可检索、可评分、可供 vlog planner 使用的结构化描述？

## 实验目标

对 20-50 个微小视频生成结构化素材卡片。每个素材卡片应包含：

- 基础元数据：路径、时长、分辨率、fps、音轨、文件时间。
- 视觉内容：场景、主体、人物、动作、情绪、事件。
- 质量评估：清晰度、曝光、稳定性、构图、是否可用。
- 音频信息：是否有人声、环境声类型、ASR 文本。
- 文字信息：OCR 文本。
- Vlog 相关标签：适合开头/主体/结尾、高光程度、叙事价值。
- 可解释摘要：一句话说明这个片段为什么值得或不值得使用。

## 成功标准

实验完成时必须产出：

1. 一份视频级 JSONL 或 JSON 结果文件。
2. 一份 Markdown 人工审核表。
3. 至少 30 个片段的人工抽查结果。
4. 一份实验结论，写入 `docs/06-experiment-log.md`。

通过标准：

- 结构化字段完整率 >= 95%。
- 人工抽查 30 个片段，核心视觉描述基本正确率 >= 80%。
- “可用/不可用”判断与人工判断一致率 >= 70%。
- 每个片段都能生成一句可读的中文摘要。
- 输出能直接作为 EXP-02“基础片段筛选”的输入。

## 非目标

本实验不追求：

- 直接生成 vlog 成片。
- 学习端到端剪辑模型。
- 音乐卡点和转场设计。
- 高质量字幕排版。
- 完整人物身份识别。
- 对所有素材做绝对准确的情绪判断。

## 输入数据设计

### 样本规模

首轮使用 20-50 个微小视频。建议总时长控制在 5-20 分钟，便于人工审核。

### 样本类型

尽量覆盖：

- 人物自拍或他拍。
- 风景/街景/室内环境。
- 食物、商品、交通、活动。
- 有语音片段和无语音片段。
- 清晰片段和低质片段。
- 重复或近重复片段。
- 横屏和竖屏片段。

### 数据目录约定

实验运行时建议使用：

```text
data/raw/exp-01/
```

该目录不提交 Git。仓库中只记录：

- 数据来源说明。
- 样本数量。
- 总时长。
- 是否包含隐私内容。
- 是否允许未来公开小样本。

## 输出数据设计

### 顶层结构

建议每个视频输出一条 JSON 记录：

```json
{
  "asset_id": "asset_000001",
  "source_path": "data/raw/exp-01/example.mp4",
  "file": {},
  "video": {},
  "audio": {},
  "visual_understanding": {},
  "quality": {},
  "vlog_tags": {},
  "summary": {},
  "review": {}
}
```

### 字段说明

#### `file`

- `filename`
- `extension`
- `size_bytes`
- `created_at`
- `modified_at`
- `content_hash`

#### `video`

- `duration_sec`
- `width`
- `height`
- `fps`
- `orientation`
- `frame_count_estimate`
- `sampled_frame_count`
- `sampled_frame_timestamps`

#### `audio`

- `has_audio`
- `speech_detected`
- `music_detected`
- `ambient_sound_tags`
- `asr_text`
- `asr_confidence`

#### `visual_understanding`

- `scene_tags`
- `main_subjects`
- `people_count_estimate`
- `actions`
- `objects`
- `locations`
- `emotion_tags`
- `event_description`
- `ocr_text`
- `vlm_caption`
- `vlm_confidence`

#### `quality`

- `overall_quality_score`
- `sharpness_score`
- `exposure_score`
- `stability_score`
- `composition_score`
- `audio_quality_score`
- `is_duplicate_candidate`
- `is_usable_for_vlog`
- `quality_warnings`

#### `vlog_tags`

- `role_candidates`
- `highlight_score`
- `story_value_score`
- `novelty_score`
- `recommended_duration_sec`
- `selection_reason`
- `rejection_reason`

`role_candidates` 可选值：

- `opening`
- `context`
- `main_story`
- `highlight`
- `transition`
- `ending`
- `b_roll`
- `discard`

#### `summary`

- `one_sentence_cn`
- `one_sentence_en`
- `planner_note`

#### `review`

- `human_visual_correct`
- `human_usability_label`
- `human_notes`

## 方法设计

### Step 1: 素材登记

目标：确保每个文件都有稳定 ID 和基础元数据。

记录：

- 文件路径。
- 文件大小。
- 内容 hash。
- 视频时长、分辨率、fps。
- 音轨是否存在。

### Step 2: 关键帧抽样

目标：用少量帧代表片段内容。

建议策略：

- 短于 5 秒：抽 3 帧。
- 5-20 秒：抽 5 帧。
- 长于 20 秒：每 4 秒抽 1 帧，最多 12 帧。

抽帧时间点应写入结果，方便复查。

### Step 3: 基础质量评分

目标：先过滤明显不可用素材，同时保留有叙事价值的低质片段。

评分维度：

- 清晰度：模糊、对焦失败、运动拖影。
- 曝光：过暗、过曝、逆光。
- 稳定性：明显抖动、快速甩镜。
- 构图：主体是否可见，遮挡是否严重。
- 音频：是否爆音、噪声、人声可辨。

注意：质量分只做辅助，不单独决定删除。比如“孩子第一次走路”即使画质一般，也可能有很高 story value。

### Step 4: 多模态理解

目标：把素材转化为 planner 可用的语义标签。

输入：

- 抽样帧。
- ASR 文本。
- OCR 文本。
- 基础元数据。

输出：

- 场景。
- 主体。
- 动作。
- 情绪。
- 事件。
- 一句话摘要。
- Vlog 使用建议。

### Step 5: Vlog 角色判断

目标：判断片段在 vlog 中可能承担什么功能。

示例：

- 环境建立镜头：适合 opening/context。
- 食物特写：适合 b_roll/highlight。
- 人物反应：适合 main_story/highlight。
- 走路、转场、上车：适合 transition。
- 黑屏、糊、重复、无信息：适合 discard。

### Step 6: 人工审核

目标：确认结构化结果是否足够可靠。

人工抽查 30 个片段，记录：

- 视觉描述是否基本正确。
- 可用/不可用判断是否合理。
- 角色候选是否合理。
- 摘要是否可读。
- 是否遗漏重要信息。

## 人工审核表

| asset_id | 视觉描述正确 | 可用性判断正确 | 角色合理 | 摘要可读 | 问题说明 |
| --- | --- | --- | --- | --- | --- |
|  | yes/no/partial | yes/no | yes/no/partial | yes/no |  |

## 评测指标

### 自动指标

- 字段完整率。
- 处理成功率。
- 平均每个视频处理时间。
- ASR 覆盖率。
- OCR 覆盖率。
- 可用片段比例。
- 角色标签分布。

### 人工指标

- 核心视觉描述正确率。
- 可用/不可用判断一致率。
- 角色候选合理率。
- 摘要可读率。
- 重要信息遗漏率。

## 预期结论类型

实验结束后至少回答：

1. 当前结构化字段是否足够支持片段筛选？
2. 哪些字段最稳定，哪些字段最容易错？
3. 质量评分和人工可用性判断差距在哪里？
4. 是否需要把“视觉质量”和“叙事价值”拆成两个独立分数？
5. EXP-02 应该使用哪些字段做筛选 baseline？

## 风险与处理

| 风险 | 影响 | 处理 |
| --- | --- | --- |
| VLM 描述过泛 | planner 无法做细粒度选择 | 强制输出结构化字段和一句 planner note |
| 质量评分误杀关键片段 | 错过有故事价值素材 | 质量分不做硬删除，引入 story value |
| ASR/OCR 不稳定 | 语义信息缺失 | 将文本字段标记置信度，允许为空 |
| 重复片段过多 | 影响后续筛选 | EXP-02 引入 embedding 去重 |
| 隐私素材不可公开 | 复现实验困难 | 只提交统计和匿名化审核结果 |

## 与后续实验的关系

EXP-01 输出作为 EXP-02 的输入：

- `quality`
- `visual_understanding`
- `vlog_tags`
- `summary`

EXP-02 将基于这些字段设计基础片段筛选策略。

EXP-03 将使用 EXP-02 的候选片段生成 60 秒 baseline vlog。

## 当前待办

- [ ] 准备 20-50 个微小视频样本。
- [ ] 记录样本来源和隐私状态。
- [ ] 确认第一版 JSON schema。
- [ ] 选择首个 VLM/ASR/OCR 方案。
- [ ] 运行首轮结构化理解。
- [ ] 人工审核 30 个片段。
- [ ] 更新实验日志结论。
