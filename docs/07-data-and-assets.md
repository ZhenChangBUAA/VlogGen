# 数据与资产规范

## 原则

视频素材、模型权重、缓存、渲染产物通常体积很大，不直接提交到 Git。仓库只保存：

- 数据集说明。
- 文件组织规范。
- 元数据样例。
- 小型测试样本。
- 实验结果摘要。

## 建议目录

```text
data/
  raw/              # 原始素材，不提交
  processed/        # 处理后素材，不提交
  samples/          # 少量可提交样例，需确认版权和体积
models/             # 模型权重，不提交
runs/               # 实验输出，不提交
exports/            # 成片输出，不提交
```

## 元数据字段草案

- `asset_id`
- `source_path`
- `duration_sec`
- `width`
- `height`
- `fps`
- `created_at`
- `audio_present`
- `scene_tags`
- `people_tags`
- `quality_score`
- `notes`

## 大文件策略

- 本地保留原始文件。
- GitHub 中记录文件摘要和版本。
- 如后续需要共享大文件，再考虑 Git LFS、对象存储或云盘。

## 初始数据集策略

参考 [VlogGen 相关数据集调研](research-notes/2026-06-29-datasets-for-vloggen.md)，第一阶段优先建立：

- `dataset-v0.1-private-seed`：20-50 个自有微小视频，不提交原始文件。
- 公开数据集只保存说明、链接、统计、实验结论，不直接提交原始视频。
- EXP-01 使用自有 seed set 验证结构化理解 schema。
- SumMe/TVSum/QVHighlights/KoNViD-1k/LIVE-VQC 作为模块级参考数据。
