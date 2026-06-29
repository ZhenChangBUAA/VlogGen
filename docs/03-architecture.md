# 算法架构

## 初始流水线

```text
raw videos
  -> ingest
  -> shot/clip analysis
  -> multimodal understanding
  -> quality scoring
  -> deduplication and clustering
  -> story planning
  -> edit decision list
  -> rendering
  -> evaluation report
```

## 模块划分

### 1. Ingest

- 扫描输入目录。
- 读取视频时长、分辨率、fps、音轨、创建时间。
- 生成统一素材 ID。

### 2. Clip Analysis

- 抽帧。
- 镜头边界检测。
- 运动强度估计。
- 清晰度、曝光、抖动、噪声评估。

### 3. Multimodal Understanding

- VLM：场景、人物、动作、情绪、主体描述。
- ASR：语音内容。
- OCR：画面文字。
- Audio：音乐、人声、环境声、节奏。

### 4. Selection

- 去掉低质和重复素材。
- 保留高信息量、高情绪、高美感片段。
- 控制人物/场景/事件覆盖度。

### 5. Planning

- 生成主题。
- 组织开头、过程、高潮、结尾。
- 决定镜头顺序和时长。
- 对齐音乐节拍和情绪曲线。

### 6. Rendering

- 生成 EDL 或内部剪辑指令。
- 使用 FFmpeg 输出成片。
- 输出字幕、封面候选、解释报告。

### 7. Evaluation

- 自动指标：重复度、平均质量分、节奏分、覆盖度。
- 人工指标：故事性、观感、节奏、精良感。

## 待设计接口

- `VideoAsset`
- `ClipSegment`
- `MultimodalTags`
- `QualityScore`
- `EditDecision`
- `RenderPlan`
- `EvaluationReport`
