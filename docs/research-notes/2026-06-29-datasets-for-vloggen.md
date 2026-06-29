# VlogGen 相关数据集调研

日期：2026-06-29

## 结论摘要

VlogGen 的数据需求不能只看“视频理解”一个方向。要覆盖自动 vlog 合成，至少需要五类数据：

1. 自有微小视频样本：最贴近真实输入，是 EXP-01/02/03 的主数据。
2. 视频摘要/高光数据集：学习“哪些片段值得留下”。
3. 视频-文本检索与时刻定位数据集：学习“如何根据主题找片段”。
4. 视频质量评价数据集：学习“哪些片段技术质量差”。
5. 剪辑语言/镜头切分数据集：学习“怎么切、何时切、切点是否自然”。

当前最推荐的 MVP 数据组合：

```text
自有 20-50 个微小视频
  + SumMe / TVSum
  + QVHighlights
  + KoNViD-1k 或 LIVE-VQC
  + PySceneDetect/TransNetV2 可用的镜头边界数据
```

大型数据集如 Ego4D、HowTo100M、HD-VILA-100M、Panda-70M 更适合中长期预训练、检索或泛化研究，不建议作为第一轮 MVP 的主依赖。

## 数据集分层建议

### Tier 0: 必须自己建立的小样本

#### VlogGen Private Seed Set

- 类型：自有微小视频。
- 规模：首轮 20-50 个视频，总时长 5-20 分钟。
- 用途：EXP-01 结构化理解、EXP-02 基础筛选、EXP-03 60 秒 baseline vlog。
- 优点：最贴近真实任务、隐私和风格可控。
- 风险：人工标注量虽小，但必须认真做；否则后续实验会失真。
- 建议：不要公开原始视频，只在 GitHub 记录统计、匿名化标签和实验结论。

建议标注字段：

- `is_usable_for_vlog`
- `vlog_role`
- `story_value_score`
- `visual_quality_score`
- `audio_quality_score`
- `main_subject`
- `scene`
- `action`
- `emotion`
- `one_sentence_summary`

### Tier 1: 近期可直接用于 baseline 的公开数据集

#### SumMe

- 任务：视频摘要。
- 链接：https://gyglim.github.io/me/vsum/index.html
- 规模：25 个用户视频。
- 标注：多个人工摘要。
- 适合用途：建立视频摘要/重要性评分 baseline。
- 优点：小、经典、容易用于快速实验。
- 局限：规模小，内容不一定贴近现代手机 vlog。
- 对 VlogGen 的价值：训练或验证“片段重要性”模型，但不能直接解决故事规划。

#### TVSum

- 任务：视频摘要。
- 链接：https://github.com/yalesong/tvsum
- 规模：50 个视频，10 个类别。
- 标注：帧级或片段级重要性评分。
- 适合用途：视频摘要 baseline、重要性预测。
- 优点：比 SumMe 稍大，标注形式适合建模。
- 局限：视频来自 YouTube，不一定是个人 vlog。
- 对 VlogGen 的价值：适合和 SumMe 一起作为 summarization sanity check。

#### QVHighlights

- 任务：query-based moment retrieval + highlight detection。
- 链接：https://github.com/jayleicn/moment_detr
- 规模：10,000+ YouTube 视频，配有自然语言 query、相关片段和 saliency 标注。
- 适合用途：主题驱动片段检索、高光片段识别。
- 优点：比传统摘要更接近“按用户主题做 vlog”。
- 局限：query-based，不等于完整 vlog 叙事。
- 对 VlogGen 的价值：非常适合作为 EXP-02/Planner 之前的片段检索参考。

#### YouTube Highlights

- 任务：高光检测。
- 参考链接：https://github.com/aliensunmin/YouTube-Highlights
- 内容：YouTube 高光视频，常见类别包括运动、动物、活动等。
- 适合用途：训练或评估 highlight detector。
- 优点：任务定义直接。
- 局限：类别偏事件高光，不一定覆盖生活 vlog 的细腻片段。
- 对 VlogGen 的价值：可作为“高光分数”的辅助数据，不宜单独主导。

#### KoNViD-1k

- 任务：无参考视频质量评价。
- 链接：http://database.mmsp-kn.de/konvid-1k-database.html
- 规模：1,200 个公开视频片段。
- 标注：主观质量 MOS。
- 适合用途：训练/验证技术质量评分。
- 优点：规模适中，适合本地快速实验。
- 局限：质量分不等于 vlog 可用性。
- 对 VlogGen 的价值：给 `visual_quality_score` 提供客观参考。

#### LIVE-VQC

- 任务：真实移动视频质量评价。
- 链接：https://live.ece.utexas.edu/research/LIVEVQC/index.html
- 规模：585 个真实用户拍摄视频。
- 标注：主观质量分。
- 适合用途：手机视频质量评分。
- 优点：比很多压缩失真数据集更接近真实手机拍摄。
- 局限：仍然只评价技术质量，不评价叙事价值。
- 对 VlogGen 的价值：适合和 KoNViD-1k 对比使用。

#### YouTube-UGC

- 任务：用户生成内容视频质量评价、压缩研究。
- 论文：https://arxiv.org/abs/1904.06457
- 规模：1,500 个 20 秒公开视频片段。
- 适合用途：UGC 视频技术质量评估。
- 优点：比实验室失真数据更贴近真实网络视频。
- 局限：主要服务压缩和质量评价，不评价 vlog 叙事价值。
- 对 VlogGen 的价值：适合作为质量评分的补充参考，尤其是压缩、噪声、分辨率和内容类别差异。

#### ClipShots

- 任务：镜头边界检测。
- 链接：https://github.com/wzh220144/ClipShots
- 规模：来自电影和在线短视频的镜头边界数据。
- 适合用途：训练/验证 shot boundary detection。
- 优点：覆盖硬切和渐变转场。
- 局限：镜头切分只是前处理，不直接解决内容理解。
- 对 VlogGen 的价值：用于验证微小视频切分策略是否可靠。

### Tier 2: 中期有价值的数据集

#### ActivityNet Captions

- 任务：dense video captioning、时刻定位。
- 链接：http://activity-net.org/download.html
- 适合用途：视频片段事件描述、时间段 caption。
- 优点：天然包含时间段和文本描述。
- 局限：偏动作/活动视频，不一定贴近日常 vlog。
- 对 VlogGen 的价值：可用于学习 `event_description` 和 temporal grounding。

#### YouCook2

- 任务：过程视频理解、步骤分割、caption。
- 链接：http://youcook2.eecs.umich.edu/
- 规模：约 2,000 个 YouTube 烹饪视频，覆盖 89 个菜谱。
- 适合用途：多步骤事件理解、叙事顺序。
- 优点：有明确过程结构。
- 局限：领域集中在烹饪。
- 对 VlogGen 的价值：适合研究“过程型 vlog”，例如探店、做饭、旅行流程。

#### MSR-VTT

- 任务：视频文本检索、视频 caption。
- 链接：https://www.microsoft.com/en-us/research/publication/msr-vtt-a-large-video-description-dataset-for-bridging-video-and-language/
- 规模：10,000 个视频片段，约 200,000 条描述。
- 适合用途：视频-文本 embedding、检索、caption。
- 优点：经典、工具链成熟。
- 局限：片段短、描述粒度较粗。
- 对 VlogGen 的价值：可用于选择视频-文本检索模型或做零样本检索验证。

#### VATEX

- 任务：多语言视频 caption。
- 链接：https://eric-xw.github.io/vatex-website/
- 规模：约 41,250 个视频，英文和中文描述。
- 适合用途：中英双语 caption、中文 vlog 摘要。
- 优点：中文描述对本项目很有用。
- 局限：偏通用动作视频，不是 vlog 剪辑数据。
- 对 VlogGen 的价值：适合训练/验证中文 `one_sentence_summary`。

#### Charades-STA

- 任务：自然语言视频时刻定位。
- 链接：https://prior.allenai.org/projects/charades
- 适合用途：根据文本找视频片段。
- 优点：室内日常活动较多。
- 局限：场景受限，且更偏动作定位。
- 对 VlogGen 的价值：可辅助研究“根据主题找片段”。

#### DiDeMo

- 任务：自然语言 moment localization。
- 链接：https://github.com/LisaAnne/LocalizingMoments
- 适合用途：视频片段定位。
- 优点：任务形式与 planner 检索候选片段相近。
- 局限：时间粒度和 vlog 输出需求仍有差距。
- 对 VlogGen 的价值：作为 moment retrieval 的补充基准。

#### MovieCuts

- 任务：电影剪辑类型识别。
- 链接：https://github.com/PardoAlejo/MovieCuts
- 适合用途：学习切点类型、剪辑语言。
- 优点：关注剪辑本身，而不是只关注内容。
- 局限：电影域与 vlog 域差异明显。
- 对 VlogGen 的价值：中期可用于 cut type classifier 或 cut plausibility 研究。

#### MovieNet

- 任务：电影理解综合数据集。
- 链接：https://movienet.github.io/
- 适合用途：镜头、场景、人物、字幕、剧情等综合建模。
- 优点：标注丰富。
- 局限：电影域，不是手机 vlog；数据体量和处理复杂度较高。
- 对 VlogGen 的价值：适合长期研究剪辑语言和叙事结构。

#### Ego4D

- 任务：第一视角长视频理解。
- 链接：https://ego4d-data.org/
- 规模：数千小时第一视角视频。
- 适合用途：长视频理解、日常活动、记忆查询、自然语言问答。
- 优点：真实生活场景强。
- 局限：第一视角与第三人称 vlog 差异较大；数据和授权流程较重。
- 对 VlogGen 的价值：适合研究“生活素材理解”，不是 MVP 首选。

### Tier 3: 大规模预训练/长期研究数据集

#### HowTo100M

- 任务：视频-文本预训练。
- 链接：https://www.di.ens.fr/willow/research/howto100m/
- 规模：约 1.2M 教学视频。
- 适合用途：视频-语言预训练。
- 优点：规模大，有 ASR 文本。
- 局限：教学视频域偏强，且数据量过大。
- 对 VlogGen 的价值：只适合长期训练，不适合 MVP 下载。

#### HD-VILA-100M

- 任务：大规模视频-语言预训练。
- 链接：https://github.com/microsoft/XPretrain/tree/main/hd-vila-100m
- 规模：大规模高清视频-文本对。
- 适合用途：视频语言模型预训练。
- 优点：规模和清晰度高。
- 局限：工程成本高。
- 对 VlogGen 的价值：适合作为模型选择参考，不建议自建训练第一阶段使用。

#### Panda-70M

- 任务：大规模视频 caption / 视频语言预训练。
- 链接：https://snap-research.github.io/Panda-70M/
- 规模：70M 视频-caption 对。
- 适合用途：训练视频 caption、检索、理解模型。
- 优点：规模大、caption 丰富。
- 局限：下载、清洗和训练成本很高。
- 对 VlogGen 的价值：长期模型训练候选。

#### WebVid-10M

- 任务：视频-文本预训练。
- 链接：https://m-bain.github.io/webvid-dataset/
- 规模：约 10M 视频-文本对。
- 适合用途：视频文本检索、caption 预训练。
- 优点：常用于开源视频语言模型。
- 局限：数据授权、可访问性和质量清洗要谨慎。
- 对 VlogGen 的价值：可作为理解模型背景数据，不适合作为第一轮实验数据。

## 按 VlogGen 模块映射

| 模块 | 推荐数据集 | 用途 |
| --- | --- | --- |
| 素材结构化理解 | 自有 seed set、VATEX、MSR-VTT | caption、标签、摘要 |
| 高光检测 | QVHighlights、YouTube Highlights、TVSum | highlight score |
| 视频摘要 | SumMe、TVSum、PGL-SUM 常用基准 | 重要性评分 |
| 主题检索 | QVHighlights、ActivityNet Captions、DiDeMo、Charades-STA | query -> moment |
| 视频质量评分 | KoNViD-1k、LIVE-VQC、YouTube-UGC | quality score |
| 镜头切分 | ClipShots、BBC Planet Earth SBD 相关数据 | shot boundary |
| 剪辑语言 | MovieCuts、MovieNet | cut type、叙事结构 |
| 生活场景理解 | Ego4D、自有 seed set | 日常活动、长视频理解 |

## EXP-01 推荐数据策略

EXP-01 不应先下载大型公开数据集。推荐这样开始：

1. 准备 20-50 个自有微小视频，覆盖人物、风景、食物、移动、语音、低质、重复片段。
2. 人工标注 30 个片段，字段沿用 EXP-01 schema。
3. 用 VATEX/MSR-VTT 的 caption 形式参考 `one_sentence_summary` 风格。
4. 用 KoNViD-1k 或 LIVE-VQC 的 MOS 思路参考质量分，但不要照搬为 vlog 可用性。
5. 用 QVHighlights 的 query/saliency 思路设计 EXP-02 的主题检索和高光筛选。

## 数据使用风险

### 版权与公开限制

很多视频数据集只提供 URL、特征或研究用途授权。不能默认把原始视频重新分发到 GitHub。

处理策略：

- GitHub 只保存数据集说明、下载脚本、元数据 schema、实验统计。
- 原始视频放本地或对象存储。
- 小样本公开前必须确认授权和隐私。

### 域偏移

电影、教学、运动高光、第一视角视频都不等同于个人 vlog。

处理策略：

- 公开数据集用于预训练、验证单模块能力。
- 自有 seed set 用于判断真实效果。
- 质量评分和叙事价值必须分开。

### 指标错配

视频摘要数据集强调“代表性”，vlog 强调“故事、节奏、情绪和可看性”。

处理策略：

- 不把 SumMe/TVSum 分数直接当成 vlog 质量。
- 增加人工评分维度：故事性、节奏、情绪、重复度、精良感。

## 建议的近期行动

1. 建立 `dataset-v0.1-private-seed`：20-50 个自有微小视频。
2. 为 seed set 写一份匿名化数据说明，不提交原视频。
3. 下载或引用 SumMe/TVSum/QVHighlights 作为摘要和高光参考。
4. 选择 KoNViD-1k 或 LIVE-VQC 作为视频质量评分参考。
5. 在 EXP-01 之后，设计 EXP-02 的筛选数据表和人工标注规范。

## 资料链接

- SumMe: https://gyglim.github.io/me/vsum/index.html
- TVSum: https://github.com/yalesong/tvsum
- QVHighlights / Moment-DETR: https://github.com/jayleicn/moment_detr
- YouTube Highlights: https://github.com/aliensunmin/YouTube-Highlights
- KoNViD-1k: http://database.mmsp-kn.de/konvid-1k-database.html
- LIVE-VQC: https://live.ece.utexas.edu/research/LIVEVQC/index.html
- YouTube-UGC: https://arxiv.org/abs/1904.06457
- ClipShots: https://github.com/wzh220144/ClipShots
- ActivityNet Captions: http://activity-net.org/download.html
- YouCook2: http://youcook2.eecs.umich.edu/
- MSR-VTT: https://www.microsoft.com/en-us/research/publication/msr-vtt-a-large-video-description-dataset-for-bridging-video-and-language/
- VATEX: https://eric-xw.github.io/vatex-website/
- Charades: https://prior.allenai.org/projects/charades
- DiDeMo: https://github.com/LisaAnne/LocalizingMoments
- MovieCuts: https://github.com/PardoAlejo/MovieCuts
- MovieNet: https://movienet.github.io/
- Ego4D: https://ego4d-data.org/
- HowTo100M: https://www.di.ens.fr/willow/research/howto100m/
- HD-VILA-100M: https://github.com/microsoft/XPretrain/tree/main/hd-vila-100m
- Panda-70M: https://snap-research.github.io/Panda-70M/
- WebVid-10M: https://m-bain.github.io/webvid-dataset/
