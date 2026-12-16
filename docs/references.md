---
title: 参考文献索引
tags: [索引, 参考文献]
---

# 参考文献索引

本站收录了 [35 篇精读论文](library.md)。本页按主题整理精读笔记与「模型架构基础」引用的关键文献，「被引于」列链接到对应笔记或列出引用它的页面。

四篇领域综述的完整引文与 DOI 见下方 [EEG 基础模型综述](#eeg-基础模型综述) 节；按阅读目的选入口请看[选读页的综述速览](blog-2023-2026.md#综述速览)。

## 基础架构与预训练范式

| 文献 | 出处 | 被引于 | 一句话作用 |
|---|---|---|---|
| An Image is Worth 16x16 Words (ViT) | ICLR 2021 | BIOT · LaBraM · EEGPT | patch 化输入思想，BIOT/LaBraM 切段的直接灵感 |
| BERT | NAACL 2019 | LaBraM · EEGPT · NeuroLM | 掩码重建预训练范式的源头 |
| BEiT | ICLR 2022 | LaBraM · NeuroLM | "先训 tokenizer 再做 BERT 式预训练"的直接模板 |
| BEiT v2 | arXiv 2022 | LaBraM · NeuroLM | ℓ2 归一化查表提升 codebook 利用率的技术出处 |
| MAE | CVPR 2022 | BrainGPT · EEGPT | 掩码自编码器的代表，被 BrainGPT 用作 AR 的对照组 |
| GPT 系列通用范式 | 2018–2020 | LaBraM · BrainGPT · NeuroLM | 自回归下一 token 预测 |
| GPT-2 | OpenAI 2019 | NeuroLM | NeuroLM 的基座语言模型 |
| ViT-22B 训练修改 | ICML 2023 | LaBraM | QK 先 LayerNorm、QKV 去 bias 等稳定化技巧 |
| LoRA: Low-Rank Adaptation | ICLR 2022 | [LoRA 基础页](basics/lora.md) | 低秩旁路参数高效微调的事实标准（含变体族谱） |
| Flow Matching | arXiv 2022（Lipman et al.） | JET | 连续归一化流的简化训练目标，JET 生成框架的基础 |
| DDPM | NeurIPS 2020（Ho et al.） | 生成脉络 · EEGDM | 去噪扩散概率模型的奠基工作（L_simple 噪声预测目标） |
| Improved DDPM | ICML 2021（Nichol & Dhariwal） | EEGDM | L_vlb 变分下界与可学习协方差预测（EEGDM 的第二项损失） |
| Latent Diffusion Model | CVPR 2022（Rombach et al.） | EEGDM | 在压缩隐空间做扩散的范式出处（EEGDM 改用零训练 PCA 隐空间） |
| DiT (Peebles & Xie) | ICCV 2023 | JET | adaLN 条件注入的出处（时间/类别嵌入预测 scale/shift） |
| Set Transformer | ICML 2019 | LUNA | inducing points 思想来源（置换不变集合抽象） |
| Perceiver IO | ICLR 2022 | LUNA | 固定大小隐空间瓶颈处理可变输入的机制来源 |
| Switch Transformer / GShard | JMLR 2022 / arXiv 2020 | EEGMoE | 稀疏激活收益与负载均衡辅助损失的出处 |
| CS336 Lecture 4（Attention Alternatives） | Stanford 2026 | [Attention 替代方案](basics/attention-alternatives.md) | 线性注意力→Mamba-2→GDN→混合→DSA 路线讲义 |

## 注意力与效率组件

| 文献 | 出处 | 被引于 | 一句话作用 |
|---|---|---|---|
| Linformer | arXiv 2020 | BIOT | 低秩 E/F 投影线性注意力的出处 |
| Transformers are RNNs（线性注意力） | ICML 2020 | BIOT · TFM | 线性复杂度注意力的另一条路线；TFM 下游直接采用 |
| Graph Attention Networks (GAT) | ICLR 2018 | BrainGPT · [图神经网络基础页](basics/gnn.md) | TEG 电极图网络的注意力机制 |
| GCN | ICLR 2017（Kipf & Welling） | [图神经网络基础页](basics/gnn.md) | 对称归一化邻居平均的一阶谱卷积（图卷积的事实标准） |
| GraphSAGE | NeurIPS 2017（Hamilton et al.） | [图神经网络基础页](basics/gnn.md) | 邻居采样 + 归纳式聚合（新节点/新图免重算） |
| GIN | ICLR 2019（Xu et al.） | [图神经网络基础页](basics/gnn.md) | sum 聚合达到消息传递表达力上限（1-WL 等价） |
| ChebNet | NeurIPS 2016（Defferrard et al.） | [图神经网络基础页](basics/gnn.md) | 切比雪夫多项式谱滤波（GCN 一阶近似的来源） |
| RoFormer（RoPE 旋转位置编码） | NeuroComputing 2024 | EEGPT · LUNA | predictor/时间编码器的位置信息 |
| NeRF 式正弦编码 | Commun. ACM 2021 | LUNA | 3D 电极坐标的连续位置编码（任意拓扑有定义） |
| LayerNorm | arXiv 2016 | 全部六篇 | 各处归一化的基础组件 |
| GroupNorm | ECCV 2018 | LaBraM | temporal encoder 卷积块内的归一化 |
| Swish / 门控线性单元 | ICML 2017 | BrainGPT | ETE 前馈网络的 Swish 激活（公式为门控形式） |

## 自监督与表征学习理论

| 文献 | 出处 | 被引于 | 一句话作用 |
|---|---|---|---|
| VQ-VAE | NeurIPS 2017 | LaBraM · NeuroLM · TFM | 连续信号离散化为码字的量化框架 |
| BYOL | NeurIPS 2020 | BIOT · EEGPT | 无负样本对比/动量目标 + predictor 的自监督设计 |
| MoCo | CVPR 2020 | BIOT | 动量编码器对比学习 |
| SimCLR | ICML 2020 | BIOT | 对比损失形式（CrossEntropy+温度） |
| CLIP | ICML 2021 | NeuroLM | 视觉-文本 embedding 对齐的参照（NeuroLM 说明为何不能照搬） |
| DANN（梯度反转层 GRL） | JMLR 2016 | NeuroLM | EEG-文本空间对齐的对抗机制 |
| Auto-Encoding Variational Bayes（VAE） | ICLR 2014 | LaBraM · NeuroLM | 两段式训练的 ELBO 理论解释 |
| wav2vec 2.0 | NeurIPS 2020 | LaBraM · EEGPT | 语音域掩码+对比自监督；BENDR 的底座 |
| Scaling Laws for Neural Language Models | arXiv 2020 | LaBraM · BrainGPT · EEGPT | 模型/数据规模实验的理论依据 |
| MVEB 多视图熵瓶颈 | TPAMI 2024 | EEGPT | "最小充分表示"动机的出处 |
| Formal Algorithms for Transformers | arXiv 2022 | EEGPT | embedding/unembedding 术语与实现参照 |

## EEG 领域先前模型与基线

| 文献 | 出处 | 被引于 | 一句话作用 |
|---|---|---|---|
| EEGNet | JNE 2018 | BrainGPT | 紧凑卷积基线（w/o pre-train 组） |
| BENDR | Front. Hum. Neurosci. 2021 | LaBraM · EEGPT | 最早的 EEG 大规模自监督模型之一，wav2vec 2.0 适配 |
| ContraWR | JMIR AI 2023 | BIOT · LaBraM · EEGPT · NeuroLM · TFM | 世界表征对比的睡眠分期自监督方法（BIOT 作者自引） |
| SPaRCNet | Neurology 2023 | BIOT · LaBraM · EEGPT · NeuroLM · TFM | 1D-CNN 密集残差连接，临床 EEG 基线 |
| CNN-Transformer | EMBC 2022 | BIOT · LaBraM · EEGPT · TFM | 卷积+Transformer 混合基线 |
| FFCL | BSPC 2022 | BIOT · LaBraM · EEGPT · NeuroLM · TFM | CNN+LSTM 特征融合基线 |
| ST-Transformer | arXiv 2021 | BIOT · LaBraM · EEGPT · NeuroLM · TFM | 空间-时间多级 Transformer 基线 |
| BrainBERT | ICLR 2023 | LaBraM | 颅内 SEEG 频谱掩码自监督（43.6h 小数据先行者） |
| neuro2vec | arXiv 2022 | LaBraM | 掩码傅里叶频谱预测的思想来源 |
| MMM | NeurIPS 2023/2024 | NeuroLM · TFM | 拓扑无关表示（多维位置编码、多级通道层次） |
| Brant | NeurIPS 2023 | NeuroLM | 颅内 EEG 基础模型（长程依赖+时空联合） |
| CBraMod | ICLR 2025 | TFM · LUNA · JET · Not-All-EEG · [本站精读](papers/fm/cbramod.md) | 十字交叉脑基础模型（EEG-FM-Compass 统一 benchmark 综合第一；TFM 对照组；JET / Not-All-EEG 用其作生成数据下游裁判；LUNA 效率对照） |
| EEGDM | arXiv 2025（v5 2026-10） | [本站精读](papers/generative/eegdm.md) | 潜扩散生成目标做 EEG 表征学习：encoder 表示作扩散条件、不 detach 联合优化；类不均衡鲁棒（与 Puah-EEGDM-SSM 撞名） |
| Not-All-EEG | arXiv 2608.00048（2026-07） | [本站精读](papers/generative/not-all-eeg.md) | 位置自适应时间调度的流匹配 EEG 生成：EMA 误差图展开位置时间图（PATS）+ 因子化时空注意力 + 频率加权多分辨率频谱损失；对复现 JET 的 TS-FID 再降 40–62% |
| REVE | NeurIPS 2025（arXiv 2510.21585） | [本站精读](papers/fm/reve.md) | 电极坐标与时间构建 4D 傅里叶位置编码，支持不同电极布局与序列长度；92 数据集 61,415h 预训练（剔除下游数据防泄漏）；MAE + 时空块掩码 + 全局 token 二次损失；10 任务微调平均较 CBraMod +2.5%（其表 2）；linear probing 均值 REVE-L 0.654 / CBraMod 0.501（其表 4，无池化列）；decoder 因隐私不发布 |
| Uni-NTFM | ICLR 2026（arXiv 2509.24222） | [本站精读](papers/fm/uni-ntfm.md) | 逐电极时域/频带功率特征双向交叉注意力融合 + 拓扑嵌入 + MoE Transformer 的统一 EEG 表示模型 |
| Banville et al. [Universal Brain Model: a unified architecture to scale with human brain activity](https://github.com/facebookresearch/universal-brain/blob/main/paper/universal_brain_model.pdf) | [Meta FAIR](https://aidemos.atmeta.com/universal-brain/) 公开稿（2026） | [本站精读](papers/fm/universal-brain-model.md) | 五种脑记录共享一个 Transformer 编码器。解码器预测被掩码的脑信号片段，有对应刺激时还预测刺激特征。 |
| Défossez et al.（语音感知解码） | Nature Machine Intelligence 2023 | [本站精读](papers/survey/defossez-speech.md) | 非侵入语音解码奠基作：卷积 brain module 对齐 wav2vec 2.0（CLIP 式对比），3 秒 MEG 千余候选 zero-shot 检索；多被试联合训练只靠一个被试矩阵 |
| SSM2Mel | arXiv 2501.10402（2025） | [本站精读](papers/survey/ssm2mel.md) | Mamba+MHSA 交替骨干从 EEG 回归连续语音 mel 谱；ESM 被试嵌入调制 + S4-UNet 局部预提取，SparrKULee 基准 |
| LTFT（可学习时频变换） | IEEE TETCI 2026 | [本站精读](papers/survey/learnable-tf.md) | 逐频率自由复值窗口端到端训练（Wirtinger 共轭梯度），STFT/CWT/S 变换皆特例——频域学习从损失端搬进变换核 |
| NPI（虚拟扰动代理脑） | Nature Methods 2025（arXiv 2301.00148） | [本站精读](papers/survey/surrogate-brain.md) | 训 MLP 代理脑做逐区虚拟扰动读方向性有效连接，CCEP 613 病人真实刺激验证——「模型作科学工具」的因果连接组学 |
| NeuroRVQ | arXiv 2510.13068（2025） | [本站精读](papers/fm/neurorvq.md) | 多尺度卷积分支 × 逐分支 RVQ + 圆周相位损失的生物信号 tokenizer：同数据 EEG 重构 MSE 0.016 vs LaBraM 1.071，ECG 43 类 BAcc 较最强基线翻倍 |
| BrainRVQ | arXiv 2602.16951（2026） | [本站精读](papers/fm/brainrvq.md) | 共享编码器 + 时/频双路 RVQ（2×3 层×8192）分层自回归预训练：5.82M 小模型，CHB-MIT AUC-PR 较 CBraMod +26% |
| CodeBrain | ICLR 2026（arXiv 2506.09110） | [本站精读](papers/fm/codebrain.md) | 时间/频率双码本解耦 token 化 + SGConv/SWA 多尺度 SSM 骨干：token 退守预训练目标的「tokenizer-模型桥接」工作 |
| NeuroDETR | arXiv 2610.20349（2026） | [本站精读](papers/fm/neurodetr.md) | 多尺度 VQ「事件记忆」+ FOCAL 事件引导 + DETR 式集合预测：8 数据集异步事件检测事件级 F1 全部第一 |
| NeurIPT | arXiv 2510.16548（2025） | [本站精读](papers/fm/neuript.md) | 幅度感知掩码 + 深度递增 PMoE + 3D 电极嵌入与脑叶池化；8 个 BCI 下游多数 B-ACC 第一，增益集中在低资源端 |
| EEG2Rep | KDD 2024（DOI 10.1145/3637528.3671600） | [本站精读](papers/fm/eeg2rep.md) | Data2vec 式隐空间预测 + SSP 保留式掩码 + VICReg；6 数据集 LP 全第一，自预测系 LP 反转的证据 |
| DELTA | NeurIPS 2025 WS（arXiv 2511.21746） | [本站精读](papers/survey/delta.md) | 自训 RVQ + LLaDA-8B 掩码语言扩散做非自回归 EEG-to-Text：词级 BLEU-1 21.93，离散生成线的工作 |
| GUIDED（ATM） | arXiv 2403.07721（2024） | [本站精读](papers/survey/guided.md) | ATM 编码器把 EEG 映进 CLIP 空间，先验扩散 + 冻结 SDXL 两阶段重建所见图像：200 类零样本检索 top-1 28.6%，EEG 与 MEG/fMRI 同桌比较 |
| CrossPT-EEG | arXiv 2406.07151（2024） | [本站精读](papers/survey/crosspt-eeg.md) | 清华视觉解码泛化基准：16 人 × 22 session × 4000 张 ImageNet 图，比较被试内、跨时间与跨被试三种设置；two-way ID 被试内均值 0.95、跨时间均值 0.51、跨被试均值 0.49（均为对应设定均值） |
| EEG-Arena | arXiv 2609.32743（2026） | [本站精读](papers/survey/eegarena.md) | 30 FM × 25 监督基线 × 57 任务 / 23 数据集、五协议 2 万次评测：FM 大多领先，参数量不预测性能；含 REVE-base 预训练数据规模实验（数值见[实验证据](evidence.md)） |
| CPVT（条件位置编码 CPE） | arXiv 2021 | CBraMod | ACPE 的直接来源：卷积动态生成位置编码，CBraMod 推广为非对称双轴 |
| CCNet（criss-cross attention） | ICCV 2019 | CBraMod | 十字交叉注意力的视觉出处（单注意力图仿射近似） |
| CSWin Transformer | CVPR 2022 | CBraMod | 十字形状窗口注意力的视觉出处（CBraMod 双路并行设计参照） |
| EEGFormer | AAAI 2024 Spring Symp. | LUNA | TUAR/TUSL 评测口径的来源工作 |
| CEReBrO | arXiv 2025 | LUNA | 同组（ETH）前作，交替注意力的效率对照 |
| FEMBA | arXiv 2025 | LUNA | 双向 Mamba EEG 基础模型，TUAB/TUAR 强基线 |
| BrainOmni | arXiv 2025 | JET | tokenizer 式损失集的对照（JET 消融证明约束设计更优） |
| EEG-GAN | arXiv 2018 | JET · Not-All-EEG | EEG 生成任务的对照基线（TS-FID 324–449 档） |
| Diffusion-TS | ICLR 2024 | Not-All-EEG | 可解释通用时序扩散生成器（分解时序表示 + 傅里叶损失），本文扩散基线 |
| PaD-TS | AAAI 2025 | Not-All-EEG | 种群感知扩散（双通道编码器保跨维相关），本文扩散基线 |
| ESC-GAN | AAAI 2024 | Not-All-EEG | 情绪子空间约束的 EEG 编辑 GAN（多样性/边界感知损失），本文 GAN 基线 |
| Back to Basics: Let Denoising Generative Models Denoise | CVPR 2026（Li & He） | Not-All-EEG | 干净样本预测参数化的出处（本文网络直接预测 x̂₁ 再反解向量场） |
| DeWave | NeurIPS 2023 | EEGPT | 离散 EEG 编码词表（Codex book 概念出处） |
| EEG2VEC | arXiv 2023 | EEGPT | 对比+重构损失学习 EEG 表示的相关工作 |

## EEG 基础模型综述 {: #eeg-基础模型综述 }

| 文献 | 出处 | 被引于 | 一句话作用 |
|---|---|---|---|
| [Yao et al. Foundation models for EEG decoding](https://doi.org/10.1088/1741-2552/ae17e9) | J. Neural Eng. 22:061002（2025） | [本站精读](papers/reviews/yao-eegfm-survey.md) | PRISMA 综述 + 自跑 10 模型 × 6 数据集：掩码/自回归/对比三路线横评；FM 赢临床域输 MI，归因预训练域被癫痫数据主导 |
| [Chen, Lu & Wu. Representation Learning and Foundation Models for EEG Analyses](https://doi.org/10.1109/MSP.2025.3595320) | IEEE Signal Processing Magazine 2025-09 | [本站精读](papers/reviews/chen-representation-learning-review.md) | 18 个 FM 按词元化/嵌入/位置编码/骨干/损失逐项拆表（词元化五分类）+ 迁移学习四类地图 + SELSER/Brant-X/NeuroLM 三案例；表内 FoME 年份等有硬伤 |
| [Kuruppu et al. EEG foundation models: a critical review](https://doi.org/10.1088/1741-2552/ae4455) | J. Neural Eng. 23:021001（2026） | [本站精读](papers/reviews/kuruppu-critical-review.md) | 三支柱（输入表示/建模/评测）拆 10 个早期 FM：共享任务仅 TUAB/TUEV、OOD 评测仅 2 篇、scaling 证据弱、LP 显著落后 FT——SSL 表示质量存疑 |
| [Kwon & Shin. Foundation Models for Neural Signal Decoding](https://doi.org/10.1111/ejn.70376) | Eur. J. Neurosci. 63:e70376（2026） | [本站精读](papers/reviews/kwon-neural-fm-perspective.md) | 观点综述：生理感知目标（PAC 预测/相干重建）、结构感知架构（MNI 投影/3D 坐标 PE）、可解释性三原则，判现存 FM 为第一代；对 CBraMod 有「对比目标」误读 |

## 信号处理基础

| 文献 | 出处 | 被引于 | 一句话作用 |
|---|---|---|---|
| Nyquist (1928) / Shannon (1949) | 经典 | BIOT | 重采样率选取（≥2× 最高关注频率）的理论依据 |
| EMD / Hilbert 谱 | Royal Soc. 1998 | TFM | 时域信号频率成分纠缠（频率坍缩）讨论的起点 |
| Frequency Principle | Comm. Comp. Phys. 2020 | TFM | 神经网络偏重低频、忽略高频的理论依据 |
| Parameterizing Neural Power Spectra（FOOOF/FOOPLA） | Nature Neuroscience 2020 | JET · RF-GPT | EEG 幂律频谱（1/f^χ）与 aperiodic 背景的实证依据 |
| [Chaddad et al. EEG Signal Processing: A Comprehensive Review](https://doi.org/10.3390/s23146434) | Sensors 23(14):6434（2023） | [本站精读](papers/reviews/chaddad-eeg-signal-processing-review.md) | 采集→去噪→特征→分类四阶段方法对照（去噪含公式+伪代码）；传统流水线视角，全文零处基础模型 |

## DeepSeek 系列技术报告

以下六份报告供 [DeepSeek 系列技术报告](topics/deepseek.md) 专题对照阅读，不计入本站精读篇数或 EEG 选集。日期为所读版本的 arXiv 提交日期。

| 文献 | 署名 | 所读版本 | 专题关注点 |
|---|---|---|---|
| [DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models](https://arxiv.org/abs/2402.03300v3) | Zhihong Shao 等 | 2402.03300v3（2024-04-27） | 数学语料继续预训练与组相对策略优化（GRPO） |
| [DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model](https://arxiv.org/abs/2405.04434v5) | DeepSeek-AI | 2405.04434v5（2024-06-19） | 多头潜在注意力（MLA）压缩 KV 缓存，DeepSeekMoE 稀疏激活专家 |
| [DeepSeek-V3 Technical Report](https://arxiv.org/abs/2412.19437v2) | DeepSeek-AI | 2412.19437v2（2025-02-18） | 专家负载均衡与多 token 预测 |
| [DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning](https://arxiv.org/abs/2501.12948v2) | DeepSeek-AI | 2501.12948v2（2026-01-04） | R1-Zero 的纯强化学习与 R1 的多阶段训练 |
| [DeepSeek-V4: Towards Highly Efficient Million-Token Context Intelligence](https://arxiv.org/abs/2606.19348v1) | DeepSeek-AI | 2606.19348v1（2026-04-26） | 组合 CSA 与 HCA 两种压缩注意力，处理百万 token 上下文 |
| [DeepSeek-V4.1-Flash: Pushing the Limits of KV Cache Compression](https://arxiv.org/abs/2609.19969v1) | DeepSeek-AI | 2609.19969v1（2026-09-17） | CSA2 跨层复用 KV 缓存，配合 FP4 量化减少存储开销 |

DeepSeek-R1 的期刊版以 [DeepSeek-R1 incentivizes reasoning in LLMs through reinforcement learning](https://doi.org/10.1038/s41586-025-09422-z) 为题，发表于 *Nature* 645, 633–638（2025）。
