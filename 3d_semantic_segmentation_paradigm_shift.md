# 近几年 3D Semantic Segmentation 方法发展与范式转移

下面按“方法范式”而不是单纯按年份整理 3D semantic segmentation 的发展脉络。重点是看清楚：大家到底在改变什么假设、什么输入表示、什么训练方式、什么评估目标。

---

## 1. 总体脉络：3D Semantic Segmentation 的几次范式转移

可以大致分成 6 个阶段：

| 阶段 | 大致时间 | 核心范式 | 代表方法 | 主要问题 |
|---|---:|---|---|---|
| 1 | 2017–2019 | 直接处理点集 | PointNet / PointNet++ | 局部几何建模弱，难处理大场景 |
| 2 | 2019–2021 | 局部几何卷积 / sparse voxel | KPConv, MinkowskiNet, SparseConvNet | 准确但工程复杂；voxel 分辨率和细节有 trade-off |
| 3 | 2020–2022 | 大规模场景效率优先 | RandLA-Net, SPVCNN, Cylinder3D | 面向 LiDAR/大场景，但类别泛化仍依赖监督 |
| 4 | 2021–2023 | Transformer / long-range context | Point Transformer, Stratified Transformer | attention 成本高，点云不规则导致效率差 |
| 5 | 2022–2024 | 预训练 / 多数据集 / scaling | Point-BERT, Point-MAE, PPT, PTv3 | 从“设计模块”转向“扩大数据和模型规模” |
| 6 | 2023–现在 | open-vocabulary / foundation model / multimodal | OpenScene, PLA, CLIP2Scene, OpenMask3D | 不再只预测固定 label，而是用 text query / CLIP / 2D foundation model 辅助 |

---

## 2. 第一阶段：Point-based Learning —— 从 handcrafted feature 到 end-to-end point cloud

早期深度学习方法最大的转变是：不再先把点云投影成 2D 或转 voxel，而是直接把 unordered points 当作输入。

代表是 **PointNet**。它提出直接消费点集，用 permutation-invariant 的操作处理无序点云，可用于 classification、part segmentation 和 scene semantic parsing。

### 核心思想

PointNet 的关键假设是：

> 点云是 unordered set，所以模型要对点的顺序不敏感。

它通常做的是：

```text
points → shared MLP → global max pooling → per-point feature + global feature → per-point label
```

### 这一步的贡献

它证明了 point cloud 可以直接端到端学习，不一定必须 voxelization。

### 问题

但是 PointNet 对局部结构建模不够强。它能知道“整个场景大概是什么”，但对局部几何关系，比如桌腿、椅背、墙角、边界，表达能力有限。

所以后面方法开始转向：

> 如何更好地建模 local neighborhood？

---

## 3. 第二阶段：Point Convolution / Sparse Convolution —— 把 2D CNN 的成功迁移到 3D

这一阶段的核心范式是：

> 3D segmentation 本质上还是 dense prediction，所以需要类似 CNN 的局部特征提取能力。

这里出现了两条路线。

---

### 3.1 直接在点上做 convolution：KPConv

**KPConv** 是这个阶段非常重要的方法。它提出 Kernel Point Convolution，在点云上定义一组 kernel points，并根据空间邻域聚合特征，不需要中间表示。论文强调它是直接作用在 point clouds 上的 point convolution，并且 kernel point 的位置在连续欧氏空间中定义，可以更灵活地适配点云。

### 它解决了什么？

PointNet 系列虽然直接处理点，但 local geometry 不够强。KPConv 相当于问：

> 既然 2D 图像里 CNN 很有效，那点云里能不能也定义“卷积核”？

它的答案是：可以，但卷积核不是固定 grid，而是放在 3D 空间中的 kernel points。

### 适合什么？

KPConv 在室内点云、建筑扫描、S3DIS、ScanNet 这类数据上很有代表性，因为它比较重视局部几何。

---

### 3.2 把点云 voxelize，再用 sparse convolution：MinkowskiNet / SparseConvNet

另一条路线是：

> 直接点上操作太不规则，那就把点云变成 sparse voxel grid，用稀疏卷积处理。

**MinkowskiNet / Minkowski Engine** 的意义在于，把 sparse tensor 和 generalized sparse convolution 系统化，并可扩展到高维，例如 4D spatio-temporal perception。

### 这条路线为什么重要？

普通 3D voxel CNN 很贵，因为 3D grid 大部分是空的。Sparse convolution 只在 occupied voxels 上计算，所以它让大规模 3D scene segmentation 变得可训练。

### 问题

voxel 方法有一个经典 trade-off：

```text
voxel size 小 → 几何细节好，但显存/计算大
voxel size 大 → 效率高，但小物体和边界容易丢失
```

这也是后面 SPVCNN、Cylinder3D 等方法继续改进的原因。

---

## 4. 第三阶段：效率和大规模场景 —— 从“能做”到“能跑大场景”

到了 SemanticKITTI、nuScenes、Waymo 这类 LiDAR 场景，点数很大、分布稀疏、密度变化明显。方法开始关注：

> 如何在大规模 outdoor / autonomous driving scene 中高效 segmentation？

---

### 4.1 RandLA-Net：随机采样 + local aggregation

**RandLA-Net** 针对大规模点云提出随机采样 + 局部特征聚合。论文指出很多方法只能处理小规模点云，而 RandLA-Net 通过 random point sampling 和 local feature aggregation，可以直接处理 large-scale point clouds，并声称单次可处理 1 million points，速度最高可比已有方法快 200×。

### 范式意义

它不是追求最复杂的几何算子，而是追求：

> 大场景中，先让模型能高效吃下很多点。

这对机器人、自动驾驶、户外点云很重要。

---

### 4.2 SPVCNN / SPVNAS：point + voxel hybrid

**SPVCNN / SPVNAS** 的核心是 Sparse Point-Voxel Convolution。它在 sparse voxel convolution 外加一个低成本、高分辨率 point-based branch，用来保留小物体和细节。

### 范式意义

这其实是一个很重要的折中：

```text
voxel branch: 高效、规则、适合大范围上下文
point branch: 保留细节、边界、小物体
```

所以从这里开始，很多方法不再执着于“纯 point”或“纯 voxel”，而是转向 **hybrid representation**。

---

### 4.3 Cylinder3D：针对 LiDAR 几何分布设计坐标系统

**Cylinder3D** 针对 outdoor LiDAR 的稀疏性和 density variation，提出 cylindrical partition 和 asymmetrical 3D convolution，用来更好保持 LiDAR 点云的空间分布特性。

### 范式意义

这说明在 LiDAR 场景里，方法不只是 generic 3D segmentation，而是开始利用传感器特性：

```text
LiDAR 点云不是均匀 3D 采样
距离越远越稀疏
水平扫描结构明显
```

所以 outdoor segmentation 里的方法通常会更强烈地依赖 sensor geometry。

---

## 5. 第四阶段：Transformer —— 从 local aggregation 到 long-range context

2021 后，Transformer 进入 3D point cloud。这个阶段的核心问题是：

> sparse conv / point conv 很擅长局部几何，但全局上下文和长距离关系不够直接。

---

### 5.1 Point Transformer：把 self-attention 引入点云

**Point Transformer** 设计了适用于点云的 self-attention layer，并用于 semantic scene segmentation、part segmentation、classification 等任务。

### 它的核心变化

以前是：

```text
local neighborhood aggregation
```

Transformer 之后变成：

```text
query point 根据 attention 自适应选择邻域信息
```

这对一些需要全局语义判断的类别很有帮助，比如：

```text
wall / board / window / door / cabinet / shelf
```

很多类别不是靠一个局部 patch 就能判断，需要上下文。

---

### 5.2 Stratified Transformer：long-range 但控制计算成本

**Stratified Transformer** 的问题意识很明确：很多方法只聚合局部特征，难以直接建模 long-range dependencies。它提出 stratified key sampling：近处 dense sample，远处 sparse sample，从而扩大 receptive field，同时控制计算量。

### 范式意义

Transformer 的主要矛盾是：

```text
想要全局 attention → 太贵
只做局部 attention → 又退回 local model
```

Stratified Transformer 代表了这一阶段的典型思路：

> 用稀疏/分层/窗口化 attention 近似全局上下文。

---

## 6. 第五阶段：Scaling / Pre-training / PTv3 —— 从“设计复杂模块”到“简单高效 + 大规模训练”

这是最近几年非常关键的范式转移。

以前大家常常问：

> 我能不能设计一个更聪明的 local operator / attention module？

现在越来越多方法问：

> 能不能用更简单、更高效的 backbone，然后靠规模、预训练、多数据集训练提升泛化？

---

### 6.1 Point-BERT / Point-MAE：masked modeling 进入 3D

**Point-BERT** 把 BERT 风格的 masked modeling 引入 3D point cloud transformer。它把点云分成 local patches，用 dVAE tokenizer 生成离散 point tokens，然后做 masked point modeling。

**Point-MAE** 则把 masked autoencoder 思路用于点云。它把点云分成 irregular point patches，并随机 mask 高比例 patch，让 transformer autoencoder 重建被 mask 的部分。

### 范式意义

这一步的变化是：

```text
fully supervised per-point labels
↓
self-supervised / pre-training / downstream fine-tuning
```

因为 3D 点云标注特别贵，所以预训练非常自然。

不过要注意：Point-BERT / Point-MAE 早期更多是在 object-level / part segmentation / representation learning 上展示优势，对 full-scene semantic segmentation 的直接支配力不如后来的多数据集和 PTv3 路线明显。

---

### 6.2 PPT：multi-dataset training，而不是只在一个 benchmark 上卷

**Point Prompt Training, PPT** 明确处理多数据集训练中的 domain gap 和 negative transfer 问题。它提出用 prompt-driven normalization 和 language-guided categorical alignment 来支持多数据集协同训练。

### 这一步非常关键

传统 3D semantic segmentation 很多工作是：

```text
Train on S3DIS → Test on S3DIS
Train on ScanNet → Test on ScanNet
Train on SemanticKITTI → Test on SemanticKITTI
```

但 PPT 开始把问题变成：

```text
Can one model learn from many 3D datasets?
Can label spaces be aligned?
Can domain-specific prompts handle dataset shift?
```

这和 benchmark 设计很相关，因为问题本质上也是：

> train / val / test 是否同一 domain？  
> in-domain / out-of-domain 怎么定义？  
> 模型到底是在记 layout，还是学泛化能力？

---

### 6.3 PTv3：点云序列化 + 简化 attention + scaling

**Point Transformer V3, PTv3** 是近两年很重要的代表。它的论文标题就是 *Simpler, Faster, Stronger*。PTv3 明确强调优先考虑 simplicity 和 efficiency，而不是追求复杂但贡献较小的机制；它用 serialized neighbor mapping 替代精确 KNN 邻域搜索，把点云通过空间填充曲线等方式组织成结构化序列。

### 这是一个很大的范式转移

早期 PointNet 的核心信念是：

```text
point cloud is an unordered set
```

PTv3 某种程度上说：

```text
为了 scaling，我们不一定非要坚持 unordered set；
可以把点云 serialization 成结构化 token 序列。
```

这很像 NLP / Vision Transformer 的经验：

```text
结构化 token + 大模型 + 大数据 + 高效算子
```

比手工设计复杂局部模块更有扩展性。

### PTv3 + PPT

现在强方法往往不是单一 architecture，而是：

```text
strong backbone + multi-dataset pretraining / prompt training + careful fine-tuning
```

---

## 7. 第六阶段：Open-vocabulary / Foundation Model —— 从 closed-set label 到 text-queryable 3D understanding

这是最近最明显的方向转移。

传统 3D semantic segmentation 是 closed-set：

```text
输入点云 → 每个点预测固定类别之一
例如：chair / table / wall / floor / sofa
```

open-vocabulary 方向变成：

```text
输入点云 + 文本查询 → 找出对应语义区域
例如："something soft", "where to sit", "metal object", "fan"
```

---

### 7.1 OpenScene：3D 点特征对齐 CLIP 空间

**OpenScene** 提出 open-vocabulary 3D scene understanding：任意文本 query 可用于 semantic segmentation、affordance estimation、room type classification、3D object search 等任务。它的核心是让 3D point features 和 CLIP 的 image/text feature space 对齐，从而支持 zero-shot 和 task-agnostic queries。

### 范式意义

它不是训练一个固定类别分类头，而是训练一个可查询的语义空间：

```text
point feature ↔ text feature
```

所以类别不一定来自训练集 label set。

---

### 7.2 PLA：用 2D caption / vision-language model 弥补 3D-text 数据缺乏

**PLA** 的动机很清楚：2D open-vocabulary 受益于互联网级 image-text 数据，但 3D-text pairs 很少，所以不能直接照搬。它通过 3D 场景的 multi-view images 生成 captions，再构建 hierarchical 3D-caption pairs，用 contrastive learning 学习 language-aware 3D embeddings。

### 这代表什么？

3D 的 foundation model 发展不像 2D 那样有海量原生 3D-text 数据，所以很多方法会走：

```text
3D point cloud
↕ projection / multi-view
2D image
↕ CLIP / SAM / captioner / VLM
language supervision
```

也就是说，**2D foundation models 成为 3D 的语义桥梁**。

---

### 7.3 CLIP2Scene：用 CLIP 做 label-efficient / annotation-free 3D segmentation

**CLIP2Scene** 利用 CLIP knowledge 预训练 3D segmentation network，通过 semantic consistency 和 spatial-temporal consistency regularization 实现 label-efficient 3D scene understanding。

### 范式意义

这类方法不是完全依靠人工 3D labels，而是借用 2D-语言模型的语义能力，减少 3D 标注依赖。

---

### 7.4 OpenMask3D：从 semantic 到 instance，再到 free-form query

**OpenMask3D** 主要是 open-vocabulary 3D instance segmentation，但它对语义分割方向也很有启发。它用 class-agnostic 3D instance masks，然后通过 multi-view fusion 聚合 CLIP-based image embeddings，为每个 3D mask 生成可查询特征。

### 它说明什么？

open-vocabulary 3D 不只是 per-point semantic label，还在转向：

```text
object-level mask
free-form query
affordance / material / property
```

例如：

```text
"where can I sit?"
"something made of metal"
"objects used for cleaning"
```

这已经超过传统 semantic segmentation 的固定类别定义。

---

## 8. 方法范式转移总结：真正重要的是这几条线

3D semantic segmentation 的发展可以压缩成 5 个大转变。

---

### 转变 1：从 handcrafted / projection 到 direct point learning

代表：

```text
PointNet / PointNet++
```

核心变化：

```text
点云不再必须转成 image / voxel，而是可以直接输入网络。
```

但问题是局部几何弱。

---

### 转变 2：从 global point set 到 local geometric operator

代表：

```text
KPConv
PointConv
SparseConv
MinkowskiNet
```

核心变化：

```text
per-point label 需要局部几何，所以要有 neighborhood aggregation / convolution。
```

这阶段的主战场是：

```text
如何定义 3D convolution？
如何高效处理稀疏 3D 数据？
```

---

### 转变 3：从精度优先到效率 + 大场景可扩展

代表：

```text
RandLA-Net
SPVCNN / SPVNAS
Cylinder3D
```

核心变化：

```text
模型不只要在小块点云上准确，还要能处理百万点、大范围 LiDAR、实时或近实时场景。
```

这对 robotics / autonomous driving 很重要。

---

### 转变 4：从 local aggregation 到 long-range context / attention

代表：

```text
Point Transformer
Stratified Transformer
PTv2 / PTv3
```

核心变化：

```text
点的类别不只由局部几何决定，也由场景上下文决定。
```

例如一个平面 patch 是：

```text
wall?
floor?
tabletop?
cabinet side?
whiteboard?
```

很多时候必须看整体上下文。

---

### 转变 5：从 closed-set supervised learning 到 foundation / open-vocabulary / multimodal

代表：

```text
OpenScene
PLA
CLIP2Scene
OpenMask3D
RegionPLC
PGOV3D
```

核心变化：

```text
不再只预测训练集中固定类别；
而是把 3D 点/区域对齐到 text-image semantic space。
```

这对真实工业/机器人场景非常关键，因为工业现场的物体类别往往不是 ScanNet/S3DIS 那种固定室内类别。

---

## 9. 对工业场景 benchmark / 研究设计的启发

结合工业场景、synthetic data、in-domain / out-of-domain test，可以这样理解这些方法的发展。

---

### 9.1 如果要做传统 supervised benchmark

至少选一个：

```text
SparseConv / MinkowskiNet / SparseUNet 类 baseline
```

因为它仍然是强而稳定的 3D segmentation 基线。

再选一个：

```text
PTv3 / Point Transformer 类现代 backbone
```

因为它代表当前 strong architecture + scaling 方向。

如果数据是工业点云、小物体多、边界重要，也可以考虑：

```text
KPConv / SPVCNN 类局部几何强的方法
```

---

### 9.2 如果重点是 domain generalization

单纯 train/test 同分布不够。可以设置：

```text
Test A: seen scene layout, unseen object instances
Test B: unseen layout, same semantic categories
Test C: unseen object categories but same industrial domain
Test D: out-of-domain objects / out-of-domain application scene
```

这和 PPT / multi-dataset / open-vocabulary 的趋势是一致的：现在大家越来越关心跨数据集、跨 domain、跨 label space 的泛化，而不是只在一个固定 benchmark 上刷 mIoU。

---

### 9.3 如果工业场景类别不稳定，open-vocabulary 很重要

工业场景里经常会出现：

```text
夹具、托盘、料箱、工件、线缆、机械臂、传送带、未知工具、定制零件
```

这些类别很难完全覆盖在训练集中。

所以未来方向可能不是：

```text
训练一个固定 10 类 segmentation model
```

而是：

```text
closed-set segmentation baseline
+
open-vocabulary / CLIP / SAM / VLM-assisted 3D segmentation
```

也就是说，benchmark 可以同时评估：

```text
1. closed-set mIoU
2. unseen category performance
3. text-query-based segmentation
4. in-domain vs out-of-domain generalization
```

---

## 10. 一句话总结

近几年 3D semantic segmentation 的核心范式转移是：

> 从“如何为点云设计更好的局部几何算子”，逐渐转向“如何让 3D 模型可扩展、可预训练、可跨数据集泛化，并最终能通过语言和 2D foundation models 理解开放世界语义”。

更短一点：

```text
Point-based → SparseConv / Hybrid → Transformer → Scaling / Pretraining → Open-vocabulary 3D Foundation Models
```

对工业场景 benchmark 来说，最关键的不是追每一个 SOTA，而是明确 benchmark 想测试哪种能力：

```text
几何分割能力？
大场景效率？
跨 layout 泛化？
跨 object instance 泛化？
跨 domain 泛化？
open-vocabulary 能力？
工业语义理解能力？
```

如果要做工业 3D semantic segmentation benchmark，建议把方法对比至少分成三组：

```text
Classical strong supervised baseline:
SparseUNet / MinkowskiNet / KPConv / SPVCNN

Modern scalable backbone:
Point Transformer / Stratified Transformer / PTv3

Open-vocabulary / foundation-style method:
OpenScene / PLA / CLIP2Scene / OpenMask3D-style pipeline
```

这样 benchmark 才能体现“方法范式转移”，而不是只变成一个普通的 mIoU 排名表。
