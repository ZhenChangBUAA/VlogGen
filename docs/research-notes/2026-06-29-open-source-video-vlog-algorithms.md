# 开源算法与论文检索：微小视频自动合成 Vlog

日期：2026-06-29

## 结论摘要

目前没有一个成熟开源项目能完整覆盖“输入大量微小视频，输出精良 vlog”。最现实的路线是模块化组合：

```text
素材导入
  -> 镜头切分
  -> 质量评分
  -> 多模态理解
  -> 高光/片段检索
  -> 去重与聚类
  -> 叙事/节奏规划
  -> EDL 生成
  -> FFmpeg 渲染
  -> 自动指标 + 人工评分
```

优先级最高的研究线：

1. 视频摘要和高光检测：决定“选哪些片段”。
2. 长视频/多视频多模态理解：决定“这些片段讲了什么”。
3. 自动剪辑和 cut plausibility：决定“怎么切才像人剪的”。
4. 音乐与节奏对齐：决定“vlog 是否有精良感”。
5. Agent 式视频编辑框架：决定“如何把复杂流程编排起来”。

## 最相关开源项目与论文

### 1. VideoAgent：Agent 式视频理解、编辑与重制

- 链接：https://github.com/HKUDS/VideoAgent
- 论文：https://arxiv.org/abs/2606.23327
- 相关性：很高。
- 可借鉴点：自然语言需求分析、自动工具调用、视频理解、视频摘要、视频剪辑、音乐视频等任务编排。
- 风险：项目很新，依赖多，工程复杂；更适合作为架构参考，不建议 MVP 直接整体接入。
- 对 VlogGen 的启发：可以把我们的系统也做成 agent + tools：`caption tool`、`quality tool`、`retrieval tool`、`planner tool`、`renderer tool`。

### 2. Qwen3-VL / Qwen2.5-VL 系列：长视频理解与时间定位

- 链接：https://github.com/QwenLM/Qwen3-VL
- 论文入口：仓库 README 中链接了 Qwen3-VL paper 和 Qwen2.5-VL Technical Report
- 相关性：很高。
- 可借鉴点：视频输入、长上下文、多模态理解、视频 grounding、OCR 和结构化描述。
- 风险：大模型推理成本高；长视频全量送入模型不经济，需要先做抽帧、切分、摘要缓存。
- 对 VlogGen 的启发：适合作为内容理解模块，为每个片段生成结构化标签和自然语言描述。

### 3. VideoLLaMA3：开源视频多模态基础模型

- 链接：https://github.com/DAMO-NLP-SG/VideoLLaMA3
- 论文：https://arxiv.org/abs/2501.13106
- 相关性：高。
- 可借鉴点：视频问答、视频理解、细粒度帧/片段描述。
- 风险：需要评估中文 vlog、日常生活短片段上的描述质量。
- 对 VlogGen 的启发：可与 Qwen-VL 做候选模型对比，选一个作为本地 VLM baseline。

### 4. Moment-DETR / QVHighlights：文本查询驱动的视频片段定位和高光检测

- 链接：https://github.com/jayleicn/moment_detr
- 论文：https://arxiv.org/abs/2107.09609
- 相关性：很高。
- 可借鉴点：给定文本 query，定位视频中的相关 moment，并输出 saliency 分数。
- 风险：QVHighlights 偏向 query-based highlight，不完全等价 vlog 自动叙事。
- 对 VlogGen 的启发：用户说“做一个旅行美食 vlog”时，可以转成多个 query，例如“到达目的地”“食物特写”“人物开心反应”，再找对应片段。

### 5. PGL-SUM：全局/局部注意力视频摘要

- 链接：https://github.com/e-apostolidis/PGL-SUM
- 论文：Combining Global and Local Attention with Positional Encoding for Video Summarization, IEEE ISM 2021
- 相关性：中高。
- 可借鉴点：根据人类摘要标注学习帧重要性，支持指定摘要时长预算。
- 风险：传统视频摘要更关注代表性，不直接保证 vlog 的故事性、节奏和音乐感。
- 对 VlogGen 的启发：可作为“重要性评分器”的 baseline。

### 6. DSNet：Detect-to-Summarize 视频摘要

- 链接：https://github.com/li-plus/DSNet
- 论文：https://arxiv.org/abs/2105.09199
- 相关性：中高。
- 可借鉴点：把视频摘要建模成 temporal interest proposal 检测，直接输出关键片段。
- 风险：需要适配大量微小视频输入；原任务多为单视频摘要。
- 对 VlogGen 的启发：可用于片段 proposal 生成，而不是直接生成成片。

### 7. VASNet / DR-DSN：经典视频摘要 baseline

- VASNet：https://github.com/ok1zjf/VASNet
- DR-DSN：https://github.com/KaiyangZhou/pytorch-vsumm-reinforce
- 相关性：中。
- 可借鉴点：轻量 baseline，便于快速跑 SumMe/TVSum 风格评测。
- 风险：模型较老，语义理解和个性化不足。
- 对 VlogGen 的启发：适合先建立“视频摘要 baseline 实验”，不要一上来就全靠大模型。

### 8. PySceneDetect / TransNetV2：镜头切分

- PySceneDetect：https://github.com/Breakthrough/PySceneDetect
- TransNetV2：https://github.com/soCzech/TransNetV2
- 相关性：高。
- 可借鉴点：把长视频或微小视频切成 shot/scene，是后续理解、评分、排序的基础。
- 风险：手机 vlog 中快速运动、转场、抖动可能导致误切。
- 对 VlogGen 的启发：MVP 可以先用 PySceneDetect，后续再加入 TransNetV2 作为神经网络切分器。

### 9. FAST-VQA / FasterVQA：无参考视频质量评价

- 链接：https://github.com/VQAssessment/FAST-VQA-and-FasterVQA
- 论文：FAST-VQA, ECCV 2022；FasterVQA, TPAMI 2023
- 相关性：高。
- 可借鉴点：给视频片段质量打分，可辅助过滤糊、抖、暗、噪声高的素材。
- 风险：通用 VQA 分数不等于 vlog 可用性；例如低质量但情绪强的片段可能仍值得保留。
- 对 VlogGen 的启发：质量分应该是硬过滤 + 软特征，不应单独决定是否丢弃片段。

### 10. Learning to Cut by Watching Movies：学习专业剪辑切点

- 论文：https://arxiv.org/abs/2108.04294
- 相关性：高。
- 可借鉴点：把“切得像不像专业视频”建模为 cut plausibility，学习真实剪辑中的视听模式。
- 风险：主要来自电影数据，和 vlog 风格有 domain gap；开源代码不如前面项目明确。
- 对 VlogGen 的启发：后期可以训练一个 cut evaluator，用来给剪辑方案打分。

### 11. RL-based Automatic Video Editing with VLM：通用场景自动剪辑

- 论文：https://arxiv.org/abs/2411.04942
- 相关性：高。
- 可借鉴点：用预训练 VLM 表征编辑上下文，再用强化学习做连续剪辑决策；论文明确提到 general editing、movie/vlog editing。
- 风险：落地训练成本和数据构建成本较高。
- 对 VlogGen 的启发：适合作为中长期路线，MVP 先做规则/搜索/LLM planner，再考虑 RL editor。

### 12. MovieCuts：剪辑类型识别数据集

- 链接：https://github.com/PardoAlejo/MovieCuts
- 论文：https://arxiv.org/abs/2109.05569
- 相关性：中。
- 可借鉴点：理解 cut 类型，有助于分析人类剪辑语言。
- 风险：电影域和 vlog 域不同；更适合研究，不适合直接作为 MVP 主线。
- 对 VlogGen 的启发：可用于学习转场和 cut 类型分类器。

### 13. Whisper：语音识别

- 链接：https://github.com/openai/whisper
- 相关性：高。
- 可借鉴点：提取语音内容，辅助叙事理解、人物说话片段筛选、字幕生成。
- 风险：嘈杂环境、方言、多人说话需要额外处理。
- 对 VlogGen 的启发：ASR 文本应该进入统一多模态标签，与视觉标签一起用于 planner。

### 14. VideoX / 2D-TAN / X-CLIP：视频-文本检索和 moment localization

- 链接：https://github.com/microsoft/VideoX
- 相关性：中高。
- 可借鉴点：自然语言定位视频片段、视频识别、视频-文本对齐。
- 风险：部分模型较旧，但思路仍有用。
- 对 VlogGen 的启发：检索式片段选择可以和 VLM caption 结合。

## 推荐的 MVP 技术组合

第一阶段不要追求端到端神经剪辑，建议采用可解释 pipeline：

1. `PySceneDetect`：切分镜头。
2. `OpenCV + FFmpeg`：基础元数据、抽帧、渲染。
3. `Whisper`：ASR 和字幕。
4. `Qwen-VL / VideoLLaMA3`：片段描述、场景/人物/动作/情绪标签。
5. `FAST-VQA` 或自定义启发式：质量评分。
6. `CLIP/ImageBind embedding`：去重、聚类、相似度检索。
7. `LLM planner`：把候选片段组织成 vlog 结构。
8. `FFmpeg renderer`：输出成片和剪辑报告。

## 推荐的近期实验

### EXP-01: 视频素材结构化理解

- 输入：20-50 个微小视频。
- 输出：每个片段的 JSON 描述，包括时长、画质、场景、主体、动作、情绪、ASR、OCR。
- 验证：人工检查 30 个片段，描述基本正确率达到 80%。

### EXP-02: 基础片段筛选

- 输入：同一批视频。
- 方法：质量分 + 重复度 + VLM 标签多样性。
- 输出：候选片段 top N。
- 验证：人工标注“可用/不可用”，precision 达到 70%。

### EXP-03: 60 秒 baseline vlog

- 输入：同一批视频。
- 方法：规则式结构：开头 5s、主体 45s、结尾 10s。
- 输出：一个 60 秒以内视频 + EDL + 解释报告。
- 验证：人工从故事性、节奏、观感、重复度四项打分。

## 资料链接

- VideoAgent: https://github.com/HKUDS/VideoAgent
- Qwen3-VL: https://github.com/QwenLM/Qwen3-VL
- VideoLLaMA3: https://github.com/DAMO-NLP-SG/VideoLLaMA3
- Moment-DETR: https://github.com/jayleicn/moment_detr
- PGL-SUM: https://github.com/e-apostolidis/PGL-SUM
- DSNet: https://github.com/li-plus/DSNet
- VASNet: https://github.com/ok1zjf/VASNet
- DR-DSN: https://github.com/KaiyangZhou/pytorch-vsumm-reinforce
- PySceneDetect: https://github.com/Breakthrough/PySceneDetect
- TransNetV2: https://github.com/soCzech/TransNetV2
- FAST-VQA/FasterVQA: https://github.com/VQAssessment/FAST-VQA-and-FasterVQA
- Learning to Cut by Watching Movies: https://arxiv.org/abs/2108.04294
- RL-based Automatic Video Editing with VLM: https://arxiv.org/abs/2411.04942
- MovieCuts: https://github.com/PardoAlejo/MovieCuts
- Whisper: https://github.com/openai/whisper
- VideoX: https://github.com/microsoft/VideoX
