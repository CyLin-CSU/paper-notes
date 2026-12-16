---
date: 2026-12-16
title: "Universal Brain Model: a unified architecture to scale with human brain activity"
authors: [Hubert Banville, Stéphane d’Ascoli, Simon Dahan, Julien Gadonneix, Bruno Aristimunha, Yohann Benchetrit, Pierre Guetschel, Jérémy Rapin, Marlène Careil, Jarod Lévy, Saarang Panchavati, Antoine Ratouchniak, Linnea Evanson, Mingfang (Lucy) Zhang, Elisa Cascardi, Katelyn Begany, Teon Brooks, Josephine Raugel, Sophia Houhamdi, Corentin Bel, Andrea Santos Revilla, Cédric Rommel, Bhargav Kowshik, Juan Cobos Álvarez, Cuong Trinh Manh, Quoc Duc Nguyen, Julie Bonnaire, Pierre Bourdillon, Christophe Pallier, Thomas Moreau, Arnaud Delorme, Jean-Rémi King]
venue: "Meta FAIR 公开稿 2026"
year: 2026
tags: [EEG, MEG, iEEG, fMRI, fNIRS, 掩码预训练, 刺激特征预测, NeuralBench]
status: "精读"
doi: ""
arxiv: ""
code: "https://github.com/facebookresearch/universal-brain"
one-liner: "五种脑记录各自切分时空 patch，共享 Transformer 编码器，联合预测被掩脑信号与被试所见、所听、所读的刺激特征"
---

# Universal Brain Model: a unified architecture to scale with human brain activity

> **Meta FAIR 公开稿 2026** · [论文全文][paper] · [作者解读](https://aidemos.atmeta.com/universal-brain/blog/) · [代码](https://github.com/facebookresearch/universal-brain) · [公开权重](https://huggingface.co/facebook/universal-brain-base)

**作者**　Hubert Banville、Stéphane d’Ascoli、Simon Dahan、Julien Gadonneix、Bruno Aristimunha（共同一作）等，末位作者 Jean-Rémi King

## 1 问题定位

同样是记录一个人看图时的脑活动，头皮 EEG 的一个通道每秒可以给出几百个采样点，fMRI 的一个脑区却要隔几秒才显出血氧反应。两类记录的时间尺度、空间覆盖和数值含义都不同。若按设备各训一套模型，只有少量公开数据的 MEG 和 fNIRS 又很难利用其他设备的记录。[原文 §1，第 2 页][paper]

Universal Brain Model（UBM）把问题拆成两层。各设备先把一小块时空范围内的信号投影成连续向量，再让同一个 Transformer 根据位置和上下文补全缺失信息。**预训练时每个窗口只来自一种设备**，因此可以利用不同研究里互不配对的记录。至于同一试次多接一种设备能否改善解码，作者另用同步采集的数据检验。[图 2a，第 3 页、附录 B.5，第 52 页][paper]

## 2 方法

### 2.1 用时空 patch 统一输入

每个 patch 覆盖一个空间单元和一段时间。表中列的是预训练时的切分与输入投影。fMRI 和 fNIRS 用刺激后延迟 5 秒的信号与刺激对齐。[附录 A.4，第 40 页、表 S5，第 42 页][paper]

| 记录 | 采样率 | 一个 patch | 输入投影 |
| --- | --- | --- | --- |
| 头皮 EEG、脑磁图 MEG | 200 Hz | 单通道 × 0.5 秒 | 一维卷积后线性投影 |
| 颅内 EEG（iEEG） | 500 Hz | 单触点 × 0.5 秒 | 一维卷积后线性投影 |
| 功能磁共振 fMRI | 1 Hz | 一个皮层区或皮层下分区 × 2 秒 | 分区独立投影后再做共享投影 |
| 功能近红外光谱 fNIRS | 5 Hz | 一对光源与探测器的 HbO、HbR × 2 秒 | 线性投影 |

以 EEG 为例，8 秒窗口每通道切出 16 块，抽满 64 个通道就有 1,024 个 token。fMRI 从 407 个分区中抽 128 个，16 秒窗口每区切出 8 块，也得到 1,024 个 token。这样可以控制预训练的序列长度，下游再读入记录的全部通道。[原文 §2，第 4 页、表 S5，第 42 页][paper]

模型在每个向量上加上窗口内的时间编码、统一到 MNI 空间的三维坐标傅里叶特征，以及可学习的设备嵌入。已知传感器类型、方向或解剖分区时，再加入相应嵌入。每窗随机遮住 75% 的脑信号 token，双向 Transformer 编码器只读可见部分和 4 个可学习的寄存器 token。共享的 4 层解码器在预训练时恢复目标。[图 2a，第 3 页、附录 A.4，第 40–41 页][paper]

### 2.2 离散码用作预测目标

进入编码器的是连续的信号嵌入。构造监督目标时，先对每块信号单独做标准化，再按设备决定预测离散码、连续数值，或同时预测两者。[原文 §2，第 4 页、表 S5，第 42 页][paper]

| 记录 | 被掩位置的主要目标 | 额外回归的统计量 |
| --- | --- | --- |
| EEG、MEG、fNIRS | 4 级残差向量量化（RVQ）的码，每级 512 个候选 | 对数标准差 |
| iEEG | 4 级 RVQ 的码，每级 2,048 个候选，另回归标准化 patch | 对数标准差 |
| fMRI | 直接回归标准化 patch，无码表 | 均值、对数标准差 |

RVQ 每一级量化前一级留下的残差。作者直接在标准化 patch 上用 k-means 初始化码本，在主模型预训练的前 1,000 步用指数移动平均更新，随后冻结。整个过程无需先训练独立的 tokenizer 网络。离散码用交叉熵，连续目标用均方误差。额外预测统计量能让模型学习逐块标准化去掉的幅度信息。[附录 A.4，第 40 页、附录 C.1，第 58 页][paper]

### 2.3 从脑信号预测刺激特征

若记录附带实验刺激，作者用冻结的 DINOv2-L 提取图像或视频帧特征，w2v-BERT 2.0 提取音频特征，Llama-3.2-3B 提取文本特征。每 50 毫秒将它们拼成一个目标向量，缺失的部分补零。**刺激序列全部遮住**，解码器仅凭脑信号表示回归刺激特征。临床诊断和行为标签不参与预训练。[图 2a，第 3 页、附录 A.4，第 40 页][paper]

预训练集来自 526 项公开研究，共约 11.31 万小时，按研究分别计数约 3.81 万人次。仅约 3% 的记录时长带刺激。作者先按设备分池，除 fNIRS 外再按有无刺激细分，按各池时长的四次方根分配窗口，再按池内各研究窗口数的平方根抽样。这样约 25% 的训练窗口与刺激重叠，只有约 1,600 小时的 MEG 也能占到约 15% 的窗口。[原文 §2，第 4 页、§3.2，第 7 页、表 S5–S6，第 42–43 页][paper]

## 3 关键设计与证据

### 3.1 共享编码器能带来多少收益

NeuralBench 在 99 个数据集上评估 74 种任务。同一任务可由多种设备完成，共计 132 个任务与设备组合。每项任务固定划分，用 3 个下游随机种子的平均指标计分。先把基准预测器和完美预测分别映射到 0 和 100，低于基准的记为 0。再在类别内平均各任务，最后等权平均七类。**分数只在同一设备和同一版本内比较**。[图 S1，第 29 页、附录 A.1.4–A.1.6，第 31–32 页][paper]

下游丢弃预训练解码器。冻结编码器时，线性探针对 token 求均值，注意力探针则用可学习的查询加权汇聚 token。主榜采用 AP-FT，先单独训练注意力探针 3 轮，再和整个编码器一起微调。AP-LoRA 在第二阶段只更新探针和低秩适配器。[附录 A.1.7，第 33 页][paper]

主榜的 **Large** 编码器含 308M 个 Transformer 参数，预训练 396,000 步，在五个设备分榜均排第一。例如 NeuralBench-EEG v2.0 上，UBM 得 46.9 分，[NeuroRVQ](neurorvq.md) 得 44.2 分。这 2.7 分的差距同时包含结构、数据和训练配方的差异。[图 3a，第 5 页、表 S3，第 36 页、表 S6，第 43 页][paper]

作者用 **Base**（85M、预训练 90,000 步）分别检验预训练、刺激监督和多设备训练的作用。下表列出完整 Base 的 NeuralBench 得分减去对照得分的差值。预训练模型用 AP-FT，从头训练的模型用同样的注意力探针做端到端训练。加粗表示按任务和微调种子配对重采样得到的 95% 区间不含 0。[图 4c–e，第 6 页、附录 A.4，第 41 页、B.2，第 50 页][paper]

| 对照 | EEG | MEG | iEEG | fMRI | fNIRS |
| --- | ---: | ---: | ---: | ---: | ---: |
| 同结构从头训练 | **+9.0** | **+14.3** | **+8.9** | **+8.7** | **+11.2** |
| 预训练去掉刺激目标 | +0.7 | **+2.4** | +0.3 | **+1.9** | +2.6 |
| 仅用目标设备预训练 | +0.5 | **+2.9** | **+1.4** | −0.3 | +0.7 |

在 EEG 上，预训练相对从头训练多 9.0 分，而联合五种设备相对只用 EEG 预训练多 0.5 分，置信区间包含 0。加入刺激目标的增益在 MEG 和 fMRI 上显著，在 EEG 上没有达到显著水平。

MEG 从联合训练中获益 2.9 分。作者推测 EEG 和 MEG 能观测到相近的神经源，但这里没有单独移除 EEG。单设备对照与联合模型的步数和规模相同，每步窗口数只有联合训练的五分之一，因此也无法把差值完全归因于设备种类。[原文 §3.2，第 7 页、附录 A.4，第 41 页][paper]

### 3.2 同时输入两台设备的信号

作者用同一试次的同步记录做了更直接的检验。先让 UBM 分别读取两种信号，再让它一次读取两种信号，比较双输入与表现较好的单输入之间的平衡准确率差值。[附录 B.5，第 52 页、图 S10b，第 53 页][paper]

| 数据与任务 | 同步输入 | 冻结编码器，训练注意力探针 | 全量微调 |
| --- | --- | ---: | ---: |
| Shin 2017，29 人跨被试心算 | EEG + fNIRS | +4.7 个百分点 | +2.5 个百分点 |
| Dimakopoulos 2022，15 人会话内工作负荷识别 | iEEG + EEG | −1.4 个百分点 | −0.3 个百分点 |
| Lin 2025，5 人跨被试动作执行 | MEG + EEG | −2.9 个百分点 | −2.9 个百分点 |

两种设置下都提高的只有心算任务。按被试做配对 Wilcoxon 检验，显著的变化都出现在冻结编码器时，包括心算的提高和工作负荷识别的下降。预训练让不同设备复用一套参数，却没有要求同时刻的跨设备表示彼此对齐。这三组实验说明，多设备预训练的收益不能直接推到同步输入上。[图 S10b，第 53 页][paper]

### 3.3 数据划分与临床任务

**数据划分决定能推广到哪里。** 132 个组合中，95 个对应的数据集整体排除在预训练之外，另 37 个允许使用其中的训练记录。多数刺激解码任务留出新刺激，训练和测试可以包含同一人。约一半 iEEG 任务在被试内划分。五个分榜的总分不能视为统一的跨被试泛化结果。[原文 §2，第 4 页、附录 A.1.4，第 31 页、C.2，第 59 页][paper]

**分榜领先也有临床例外。** 在 ADNI 痴呆分类上，如果训练和测试都包含相同采集中心，仅凭中心信息就能达到 46.1% 的平衡准确率。改用未见中心测试后，这个基线回到 33.3%，UBM 为 42.3%，BNT 为 46.5%。这个对照说明，判断模型学到了多少诊断信息，必须同时检查采集中心与标签的关联。[表 S2，第 34 页][paper]

### 3.4 模型规模与公开权重

作者让 1.6M 至 308M 的五档编码器各训练 90,000 步。各设备上，模型越大，最终的掩码预测验证损失越低。验证损失与全量微调得分的 Spearman 相关系数在 EEG、MEG、fMRI 上为 −1，在 iEEG、fNIRS 上为 −0.9。每档只做一次预训练，这五个点支持在该系列内用验证损失筛选模型，无法确定继续扩大后的收益。[图 4a–b，第 6 页、§3.2，第 7 页、附录 B.3，第 50 页][paper]

**公开权重另行训练。** 作者仅在获准发布的研究子集上重新训练了 xtiny 到 base 四档模型，均为 90,000 步。公开 Base 与图 4 的 Base 来自不同训练，主榜的 Large 也未随之发布。[表 S6，第 43 页][paper]

[paper]: https://github.com/facebookresearch/universal-brain/blob/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf
