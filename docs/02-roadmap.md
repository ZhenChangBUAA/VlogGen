# 路线图

## Phase 0: 项目定义与素材规范

目标：把问题说清楚，把资料和实验管理稳定下来。

- [ ] 收集 3-5 个目标 vlog 样例。
- [ ] 拆解 Looki L1 风格能力清单。
- [ ] 定义输入格式、输出格式和 MVP 范围。
- [ ] 建立素材目录和元数据规范。
- [ ] 确定第一版评测指标。

## Phase 1: Baseline Pipeline

目标：做出第一条可运行的端到端流水线。

- [ ] 视频切帧和基础元数据提取。参考 [EXP-20260629-structured-video-understanding](experiments/EXP-20260629-structured-video-understanding.md)。
- [ ] 画质评分：清晰度、曝光、抖动、重复度。参考 [EXP-20260629-structured-video-understanding](experiments/EXP-20260629-structured-video-understanding.md)。
- [ ] VLM/ASR/OCR 内容理解。参考 [EXP-20260629-structured-video-understanding](experiments/EXP-20260629-structured-video-understanding.md)。
- [ ] 片段筛选和排序。
- [ ] FFmpeg 合成输出。
- [ ] 生成镜头清单和解释报告。

## Phase 2: Vlog Planner

目标：让系统能规划主题、节奏和故事结构。

- [ ] 主题聚类。
- [ ] 高光片段检测。
- [ ] 叙事结构规划。
- [ ] 音乐节拍对齐。
- [ ] 字幕和标题生成。

## Phase 3: Quality Loop

目标：让输出质量可评测、可迭代。

- [ ] 建立人工评分表。
- [ ] 建立自动评测指标。
- [ ] 做 A/B 对照实验。
- [ ] 记录失败案例库。
- [ ] 引入偏好学习或排序模型。

## 当前优先级

1. 明确 MVP：输入、输出、视频时长、目标场景。
2. 建立 baseline pipeline。
3. 设计评测方式，避免只凭感觉迭代。
