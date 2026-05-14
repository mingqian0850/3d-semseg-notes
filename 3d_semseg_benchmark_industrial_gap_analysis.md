# 现有 3D Semantic Segmentation Benchmark 与工业自动化场景 Gap 分析

## 1. 问题背景

现有 3D semantic segmentation benchmark 已经较成熟，主要覆盖：

1. **室内场景理解**：ScanNet、ScanNet200、ScanNet++、S3DIS；
2. **自动驾驶 / 户外 LiDAR 场景**：SemanticKITTI、nuScenes-lidarseg 等；
3. **开放词汇 / zero-shot 3D 场景理解**：OpenScene、OpenMask3D 等；
4. **少量工业点云场景**：COVERED、Industrial3D、工业设施 LiDAR segmentation 数据集等。

然而，这些 benchmark 与“**工业自动化现场中，机器人周围环境的 3D 语义感知**”之间仍存在明显差距。  
这个 gap 并不只是“缺少工业数据集”，而是体现在：

- 场景 domain 不一致；
- 传感器与数据形态不一致；
- 类别体系不一致；
- train/test split 方式不匹配工业 layout 变化；
- 评测指标过度依赖 mIoU；
- 对单帧局部点云、部署实时性和 safety-critical 类别关注不足；
- open-vocabulary benchmark 缺少工业语义对象。

---

# 2. 现有 3D Semantic Segmentation Benchmark 的主要类别

## 2.1 室内重建类 Benchmark

### 代表数据集

| Benchmark | 场景 | 数据形态 | 主要任务 |
|---|---|---|---|
| ScanNet | 室内房间、公寓、办公室 | RGB-D 视频、3D 重建 mesh、point cloud | 3D semantic / instance segmentation |
| ScanNet200 | ScanNet 扩展至 200 类 | reconstructed indoor scenes | 长尾 3D semantic segmentation |
| ScanNet++ | 高质量室内重建 | laser scan mesh 等 | 高保真 3D scene understanding |
| S3DIS | 办公楼 / 室内区域 | color point cloud | 室内 3D semantic segmentation |

### 这类 Benchmark 的特点

- 以**完整室内场景**为核心；
- 通常提供**重建后的全场景点云或 mesh**；
- 关注房间级 scene understanding；
- 语义类别以家具与建筑结构为主，如：
  - wall
  - floor
  - chair
  - table
  - sofa
  - cabinet
  - door
  - window

### 优势

这类 benchmark 非常适合：

- 比较 3D segmentation backbone；
- 测试 fully supervised 方法；
- 研究 long-tail 类别分布；
- 支撑 open-vocabulary 室内场景理解。

### 与工业自动化场景的 Gap

室内 benchmark 与工业机器人工作空间相比，存在以下不匹配：

1. **场景语义不同**
   - 室内家具 ≠ 工业设备；
   - 缺少 robot arm、conveyor、bin、pallet、fixture、gripper、workpiece 等类别。

2. **输入形态不同**
   - ScanNet 类数据经常是多视角重建后的完整 scene；
   - 工业机器人实际感知往往是：
     - 单帧 3D 相机点云；
     - 局部视角；
     - 强遮挡；
     - 不完整物体几何。

3. **任务需求不同**
   - 室内 benchmark 更多关注“场景理解”；
   - 工业场景更关心：
     - OOI（object-of-interest）是否准确分割；
     - 安全相关物体是否漏检；
     - 点云噪声和遮挡下能否稳定；
     - 是否可以部署在机器人实时系统中。

---

## 2.2 自动驾驶 / 户外 LiDAR 类 Benchmark

### 代表数据集

| Benchmark | 场景 | 传感器 | 典型类别 |
|---|---|---|---|
| SemanticKITTI | 道路驾驶场景 | 车载 360° LiDAR | road, car, building, vegetation, person |
| nuScenes-lidarseg | 城市驾驶场景 | 多传感器车载平台 | vehicle, pedestrian, barrier, road |
| Semantic3D / Toronto3D | 城市测绘 | terrestrial / mobile LiDAR | road, building, pole, vegetation |

### 这类 Benchmark 的特点

- 点云来自 LiDAR；
- 覆盖大尺度室外环境；
- 点云通常更加稀疏；
- 更强调大范围空间理解、动态道路环境和 sequence 信息。

SemanticKITTI 特别值得注意，它不仅提供 point-wise LiDAR semantic labels，也定义了多个任务，包括：

1. 单帧 semantic segmentation；
2. 多帧 sequence semantic segmentation；
3. semantic scene completion。

### 与工业自动化场景的 Gap

虽然 SemanticKITTI 相比 ScanNet 更接近“真实传感器输出”，但它与工业自动化仍然不同：

| 自动驾驶 LiDAR | 工业自动化 3D 相机 |
|---|---|
| 大范围、长距离 | 近距离、工作站尺度 |
| 稀疏扫描 | 高密度局部点云 |
| 户外道路场景 | 工业 cell / 机器人工作空间 |
| 车载移动视角 | 固定相机、腕部相机、工作站相机 |
| 类别是 road/car/building | 类别是 robot/conveyor/bin/workpiece |

因此，自动驾驶 benchmark 无法直接回答：

> 工业机器人在自己的作业空间中，能否可靠识别机械臂、料箱、工件、夹具和危险障碍物？

---

## 2.3 Open-Vocabulary / Zero-Shot 3D Benchmark

### 代表方法与评测体系

- **OpenScene**
- **OpenMask3D**
- 以及后续 open-vocabulary 3D semantic / instance segmentation 工作

### 这类工作的特点

OpenScene 的核心思想是：  
将 3D 点特征与 CLIP 的 image/text embedding 对齐，从而支持**开放词汇查询**和 zero-shot 3D scene understanding。

OpenMask3D 则进一步解决了：

- 3D open-vocabulary **instance segmentation**；
- 给定任意文本 query，找出对应的 3D object instances；
- 通过 class-agnostic 3D masks + 多视角 CLIP image features 进行实例级开放词汇检索。

### 优势

这类方法对工业场景非常有潜力，因为工业现场存在：

- 训练时未见过的新设备；
- 新型号料箱；
- 新工件；
- 临时工具；
- 异常障碍物；
- 很难提前完整定义的 semantic vocabulary。

### 现有 Gap

当前 open-vocabulary 3D benchmark 的主流评测场景仍然是：

- ScanNet；
- ScanNet200；
- Replica；
- 其他室内生活场景。

这意味着它们主要测试的是：

- “chair / sofa / picture / cabinet” 的开放词汇能力；
- 而不是：
  - robot arm
  - gripper
  - conveyor belt
  - fixture
  - pallet
  - safety fence
  - unknown obstacle in robot workspace

因此，现有 open-vocabulary benchmark 仍缺少：

1. 工业设备语义；
2. 机器人作业空间语义；
3. 工业 unseen object 的 zero-shot 泛化；
4. 单帧 / partial-view 3D sensing 条件下的开放词汇评估。

---

## 2.4 已有的工业 3D Semantic Segmentation 数据集

### 2.4.1 COVERED

COVERED 是一个非常相关的数据集。它聚焦：

- collaborative robot workspace；
- point-wise annotated point clouds；
- 工业机器人 cell；
- 关注人机协作安全。

其语义类别包括：

- floor
- wall
- robot
- human
- AGV

该工作明确指出：

> 3D semantic segmentation of collaborative robot workspaces lacks sufficient research and dedicated datasets.

它提供了：

- 工业机器人工作空间点云；
- benchmark；
- 实时 segmentation pipeline。

### 2.4.2 Industrial3D

Industrial3D 是 2026 年提出的工业点云语义分割数据集，聚焦：

- industrial MEP scenes；
- terrestrial LiDAR；
- 水处理设施；
- 6.12 亿 expert-labelled points；
- 12 个语义类别。

它说明了一个趋势：

> 工业 3D segmentation benchmark 正在形成，但现阶段更多聚焦于设施级工业环境，而不是机器人自动化工作站级环境。

### 2.4.3 工业设施点云 segmentation 数据集

还有一些工业点云研究关注：

- pipe
- pump
- tank
- steel beam
- structural components

这类工作更接近：

- industrial plant scanning；
- digital twin；
- scan-to-BIM；
- facility inspection。

### 与“工业自动化机器人工作空间”的 Gap

现有工业数据集虽重要，但仍与目标应用有差异：

| 现有工业点云数据集 | 工业机器人工作空间 Benchmark |
|---|---|
| 大型设施 / 管线 / 水处理厂 | 机器人 cell / conveyor / bin picking |
| LiDAR 大场景扫描 | 3D 相机单帧局部点云 |
| 静态设施理解 | 实时 robot workspace perception |
| 管道、结构件、设备 | 机器人、夹爪、料箱、工件、托盘、围栏 |
| 数字孪生 / Scan-to-BIM | 机器人感知 / 操作 / 安全 |

因此，即使已有工业 3D semantic segmentation 数据集，**针对工业自动化工作站、机器人近场感知和布局泛化的 benchmark 仍不充分**。

---

# 3. 现有 Benchmark 与工业自动化场景的核心 Gap

## Gap 1：场景 Domain Gap

现有 benchmark 主要覆盖：

- 室内生活场景；
- 道路交通场景；
- 城市测绘场景；
- 工业设施扫描场景。

但工业自动化机器人常见的是：

- robot cell；
- conveyor station；
- bin-picking station；
- palletizing station；
- machine tending station；
- assembly workstation；
- fenced automation area。

### 工业自动化场景的特殊性

1. **重复结构密集**
   - 铝型材框架；
   - 传送带边框；
   - 防护围栏；
   - 机械臂结构件；
   - 规则排列的托盘 / 箱体。

2. **几何相似但语义不同**
   - 一个矩形箱体可能是：
     - bin；
     - package；
     - workpiece container；
     - machine housing；
     - control cabinet。

3. **语义往往与功能绑定**
   - 在家庭场景中，一个 box 只是物体；
   - 在工业场景中，box 可能是：
     - 待抓取对象；
     - 危险障碍物；
     - 物料存储容器；
     - 任务目标。

4. **背景并非无关**
   - floor、fence、conveyor edge、machine frame 等背景结构，可能直接关系到机器人碰撞、安全和路径规划。

---

## Gap 2：传感器与数据形态 Gap

现有室内 benchmark 多数评测：

> reconstructed full-scene point cloud / mesh

而工业机器人系统常见输入是：

- single-frame RGB-D point cloud；
- ToF / structured-light 3D camera point cloud；
- fixed overhead camera；
- wrist-mounted camera；
- partial view point cloud；
- real-time local workspace point cloud。

### 关键差异

| 全场景重建点云 | 单帧工业点云 |
|---|---|
| 几何相对完整 | 遮挡严重 |
| 多视角补全 | 单视角缺失 |
| 离线处理可接受 | 实时性重要 |
| scene context 充分 | 局部上下文有限 |
| 适合 room-level understanding | 适合 robot workspace perception |

### 对 Benchmark 的启示

一个面向工业自动化的 benchmark，应该至少支持两个 track：

#### Track A：Single-frame segmentation
输入单帧点云，评估真实部署条件下的能力。

#### Track B：Fused-scene segmentation
输入多视角融合后的完整点云，评估数字孪生 / 离线 scene understanding 能力。

如果只提供融合后的完整场景点云，会错过工业机器人最核心的问题：

> 在真实作业时刻，机器人拿到的往往不是完整 scene，而是局部、缺失、有噪声的点云。

---

## Gap 3：语义类别体系 Gap

### 现有类别体系

ScanNet / ScanNet200 更多是：

- chair
- sofa
- wall
- table
- cabinet
- picture

SemanticKITTI 更多是：

- car
- road
- building
- vegetation
- person

### 工业自动化更需要的类别

#### 结构类

- floor
- wall
- workbench
- rack / shelf
- safety fence
- machine frame
- cabinet
- cable / hose

#### 自动化设备类

- robot arm
- robot base
- gripper / end-effector
- conveyor
- camera / sensor
- fixture / jig

#### 物流与工件类

- bin
- tray
- box
- pallet
- workpiece
- raw part
- finished part

#### 安全与动态类

- human
- hand / arm
- temporary obstacle
- unknown object near robot

### 启示

工业 benchmark 的类别不应只是“把室内类别换成工业类别”，而应体现：

- **task relevance**
- **safety relevance**
- **deployment relevance**

---

## Gap 4：Layout Generalization Gap

传统 benchmark 的 train/test split 通常按：

- scene；
- area；
- sequence；
- building。

而工业自动化最常见的变化是：

- 同一工作站内物体位置改变；
- 同类别设备型号不同；
- 料箱位置改变；
- 传送带与机器人相对位姿变化；
- pallet 堆叠变化；
- 工件种类变化；
- 相机摆放位置变化。

### 为什么这重要

在工业场景中，如果模型只会记忆固定 layout，那么实际价值非常有限。

所以 benchmark 应该评估：

1. **Seen layout**
   - 测试在训练布局附近的表现。

2. **Unseen layout**
   - 同样的类别，但空间关系改变。

3. **Unseen instance**
   - 同类别但不同型号 / CAD 模型。

4. **Unseen viewpoint**
   - 新相机位置、新距离、新角度。

5. **Unseen scene type**
   - 从 bin-picking 泛化到 conveyor scene 或 palletizing scene。

### 建议的 Split 设计

| Split | 目的 |
|---|---|
| Train | 训练 layout |
| Val | 训练 domain 内验证 |
| Test-ID | 相同类别，未见过 layout |
| Test-OOD-layout | 明显不同物体布局 |
| Test-OOD-instance | 相同类别的新实例 |
| Test-OOD-view | 新相机视角 |
| Test-OOD-scene | 新类型工业 micro-scene |

---

## Gap 5：Single-frame vs Multi-frame / Full-scene Gap

现有很多 SOTA 3D segmentation 方法默认输入：

- 全场景 point cloud；
- 重建 mesh；
- 聚合后的多帧点云；
- 或依赖多视角 RGB fusion。

但工业机器人实时感知中：

- 单帧点云更常见；
- 多帧融合需要时间和位姿估计；
- 动态物体会导致融合困难；
- 在抓取 /避障时，系统往往必须基于当前视角快速决策。

### 对你的 Benchmark 的建议

应该明确区分：

#### Track 1：Single-frame 3D Semantic Segmentation
更贴近现场感知。

#### Track 2：Fused-scene 3D Semantic Segmentation
更贴近数字孪生 / 离线建模。

#### Track 3（可选）：Streaming / Temporal Segmentation
更贴近机器人移动视角与连续感知。

---

## Gap 6：评测指标 Gap

### 现有常用指标

- mIoU
- mean accuracy
- overall accuracy
- per-class IoU

这些指标必要，但工业场景仅靠这些还不够。

### 工业场景需要补充的指标

#### 1. OOI（Object of Interest）表现

例如：

- robot
- gripper
- conveyor
- workpiece
- pallet
- bin

可以单独汇报：

- OOI mIoU
- OOI Recall
- OOI Boundary F1

#### 2. Safety-critical Recall

工业场景中，有些类别漏掉的代价远大于误报，例如：

- human
- hand
- cable
- obstacle near robot
- safety fence

建议报告：

\[
\text{Safety Recall} = \frac{TP_{safety}}{TP_{safety} + FN_{safety}}
\]

#### 3. Small Object Performance

小物体往往 mIoU 低，但工业上重要：

- cable
- small sensor
- gripper fingertip
- tool
- small workpiece

可单独报告 small-class mIoU 或 recall。

#### 4. Robustness under Corruption

测试：

- missing points；
- depth noise；
- occlusion；
- viewpoint change；
- material-induced depth dropout。

可以汇报：

\[
\text{Robustness Drop} = mIoU_{clean} - mIoU_{corrupted}
\]

#### 5. Runtime / Deployment Metrics

至少建议报告：

- latency；
- FPS；
- GPU memory；
- number of input points；
- preprocessing time；
- inference time；
- postprocessing time。

---

## Gap 7：Open-Vocabulary / Zero-Shot Gap

### 为什么工业需要 Open-Vocabulary

工业现场高度开放：

- 新工具；
- 新工件；
- 新型号 container；
- 临时出现的障碍物；
- 长尾设备类别；
- 某些类别标注成本高。

完全依赖 closed-set supervised segmentation，很难覆盖真实部署中的所有情况。

### 现有 Open-Vocabulary Benchmark 的不足

当前 OpenScene / OpenMask3D 等方法主要在：

- ScanNet200；
- Replica；
- 室内生活场景；

上评估。

而工业场景需要测试：

- unseen robot accessories；
- unseen fixtures；
- unseen workpieces；
- unknown obstacles；
- text query 是否能定位 task-relevant industrial objects。

### 可以设置的 Query 示例

- “robot arm”
- “conveyor belt”
- “safety fence”
- “plastic bin”
- “metal workpiece”
- “gripper”
- “fixture”
- “temporary obstacle”
- “objects that the robot should avoid”

---

## Gap 8：Synthetic-to-Real Gap

由于真实工业数据难采集、难标注，synthetic data 非常重要。

尤其对你的方向而言：

- Omniverse / Isaac Sim；
- USD scene；
- Replicator；
- CAD asset；
- controllable layout variation；

都适合构建工业 benchmark。

### 但 synthetic data 也有问题

1. CAD 几何过于干净；
2. 材质和反光不真实；
3. 真实 3D 相机的 dropout / noise 不容易完美模拟；
4. 真实工业 clutter 不足；
5. 物体摆放可能过于规则；
6. 线缆、灰尘、划痕、透明/黑色/金属材质问题容易缺失。

### 建议评测的方向

- synthetic-only training；
- real-only training；
- synthetic pretrain + real finetune；
- domain randomization；
- sim-to-real generalization；
- synthetic → real zero-shot / few-shot transfer。

---

# 4. 对工业 Benchmark 的定位建议

我建议你的 benchmark 不要被定义成：

> 一个新的工业 3D segmentation 数据集

而应定义成：

> **A benchmark for industrial robotic workspace 3D semantic segmentation under realistic single-frame sensing, layout shifts, and open-vocabulary generalization.**

中文可表述为：

> 一个面向工业机器人工作空间的 3D 语义分割 benchmark，重点评估真实单帧点云条件下的语义感知能力、布局变化下的泛化能力，以及工业 unseen categories 的开放词汇 / zero-shot 识别能力。

---

# 5. 推荐的 Benchmark Track 设计

## Track A：Fully Supervised Industrial Semantic Segmentation

### 目标

评估传统 supervised 3D segmentation 模型在工业场景中的能力上限。

### 输入

- single-frame point cloud；
- 可选 RGB / normal / height 等辅助特征。

### 输出

- point-wise semantic labels。

### 可选 Baseline

- PointNet++
- KPConv
- MinkowskiNet / sparse conv methods
- Point Transformer
- Point Transformer V3

### 指标

- mIoU
- per-class IoU
- OOI mIoU
- Safety-critical Recall
- Small-object IoU
- FPS / latency / GPU memory

---

## Track B：Layout Generalization

### 目标

测试模型是否真的理解工业对象，而不是记忆固定场景布局。

### 推荐 Split

| Split | 内容 |
|---|---|
| Train | 多个 scene 中的部分 layout |
| Val | 训练 domain 内未见 layout |
| Test-ID | 同类别、未见 layout |
| Test-OOD-layout | 空间布局显著变化 |
| Test-OOD-instance | 同类新实例 |
| Test-OOD-view | 新相机视角 |
| Test-OOD-scene | 新类型工作站 |

---

## Track C：Open-Vocabulary / Zero-Shot Industrial Segmentation

### 目标

评估 open-vocabulary 3D 方法在工业场景中识别 unseen objects 的能力。

### 可选 Baseline

- OpenScene
- OpenMask3D
- SAM-style 2D segmentation + 3D lifting
- CLIP / VLM feature fusion 方法

### 指标

- seen-class mIoU
- unseen-class mIoU
- harmonic mean
- query-level IoU
- unknown object recall
- OOI query recall

---

# 6. 对你当前项目的 MVP 建议

如果你现在想先把 framework 跑通，不建议一上来做过大的 benchmark。

## 推荐第一阶段规模

### 场景类型

先做 3 个代表性 industrial micro-scenes：

1. **Robot + bin-picking**
2. **Conveyor + boxes / workpieces**
3. **Palletizing / stacking scene**

### Layout 数量

建议先做：

\[
3 \text{ scenes} \times 5\text{–}10 \text{ layouts}
\]

这样既能体现 layout shift，又不会一开始把数据生成规模拉得太大。

### 每个 Layout 的视角采样

建议：

- 100–200 个视角；
- 包含你已有的：
  - look-at Fibonacci；
  - look-out；
  - cylinder sampling；
- 后续可补充：
  - robot wrist-like views；
  - overhead fixed camera views；
  - oblique side views；
  - occlusion-heavy views。

### 每个 View 建议保存

- RGB image；
- depth image；
- single-frame point cloud；
- semantic labels；
- camera intrinsics；
- camera extrinsics；
- layout ID；
- scene ID；
- object ID / object pose；
- view type；
- fused scene point cloud（如有）。

---

# 7. 最关键的研究结论

现有 3D semantic segmentation benchmark 已经在室内场景、自动驾驶和城市测绘方面非常成熟，但它们与工业机器人工作空间之间仍存在明显差距：

1. **场景语义不匹配**  
   主流 benchmark 缺少机械臂、传送带、夹具、工件、料箱、安全围栏等工业自动化核心类别。

2. **数据形态不匹配**  
   很多 benchmark 使用完整重建场景，而工业机器人实际往往依赖单帧、局部、有遮挡和有缺失的 3D 点云。

3. **泛化挑战定义不足**  
   现有 split 主要按 scene 或 area 划分，但工业自动化中更关键的是 layout shift、instance shift 和 camera viewpoint shift。

4. **指标不够部署导向**  
   仅用 mIoU 不足以衡量工业可用性；还应评估 safety-critical recall、OOI recall、small object performance 和实时性。

5. **Open-vocabulary 工业评测缺失**  
   当前开放词汇 3D benchmark 多数仍在室内生活场景上评估，缺乏工业设备、未知工件和临时障碍物的 zero-shot / open-vocabulary 测试。

6. **已有工业数据集仍未覆盖你的核心目标**  
   COVERED 已开始关注 collaborative robot workspace，Industrial3D 与其他工业设施数据集则聚焦大规模工业设施扫描；但面向“工业自动化机器人工作空间、单帧点云、布局变化和 open-vocabulary 泛化”的 benchmark 仍然不足。

---

## 8. 对你的 Benchmark 最合适的研究定位

你的工作可以定位为：

> **面向工业机器人工作空间的 3D semantic segmentation benchmark，系统评估 fully supervised、layout generalization 和 open-vocabulary / zero-shot 方法在真实工业感知条件下的表现。**

更具体一点：

> **Industrial robotic workspace 3D semantic segmentation benchmark under single-frame sensing, layout shifts, and open-vocabulary generalization.**

这会让你的 benchmark 与 ScanNet、SemanticKITTI、Industrial3D、COVERED 都区分开来。

---

# 9. 参考链接来源

## 主流 3D Semantic Segmentation Benchmark

1. **ScanNet Benchmark**  
   https://kaldir.vc.in.tum.de/scannet_benchmark/

2. **ScanNet 3D Semantic Label Benchmark**  
   https://kaldir.vc.in.tum.de/scannet_benchmark/semantic_label_3d

3. **ScanNet Dataset**  
   https://www.scan-net.org/

4. **ScanNet200 Project Page**  
   https://rozdavid.github.io/scannet200

5. **ScanNet200 Paper: Language-Grounded Indoor 3D Semantic Segmentation in the Wild**  
   https://arxiv.org/abs/2204.07761

6. **ScanNet++ 3D Semantic Segmentation Benchmark**  
   https://scannetpp.mlsg.cit.tum.de/scannetpp/benchmark/semseg

7. **SemanticKITTI Official Website**  
   https://semantic-kitti.org/

8. **SemanticKITTI Dataset Description**  
   https://semantic-kitti.org/dataset.html

---

## Open-Vocabulary / Zero-Shot 3D Scene Understanding

9. **OpenScene: 3D Scene Understanding with Open Vocabularies**  
   https://arxiv.org/abs/2211.15654

10. **OpenScene Project Page**  
    https://pengsongyou.github.io/openscene

11. **OpenMask3D: Open-Vocabulary 3D Instance Segmentation**  
    https://arxiv.org/abs/2306.13631

12. **OpenMask3D Project Page**  
    https://openmask3d.github.io/

---

## 工业 / 机器人工作空间相关数据集与研究

13. **COVERED: CollabOratiVE Robot Environment Dataset for 3D Semantic Segmentation**  
    https://arxiv.org/abs/2302.12656

14. **COVERED GitHub Repository**  
    https://github.com/Fatemeh-MA/COVERED

15. **Industrial3D: A Terrestrial LiDAR Point Cloud Dataset and Benchmark for Semantic Segmentation in Industrial MEP Scenes**  
    https://arxiv.org/html/2603.28660v1

16. **Automated Semantic Segmentation of Industrial Point Clouds Using ResPointNet++**  
    https://doi.org/10.1016/j.autcon.2021.103874

17. **Enhancing Point Cloud Semantic Segmentation in the Data-Scarce Industrial Domain with Synthetic Data**  
    https://mediatum.ub.tum.de/doc/1732069/7es44l6pmu9js1shs22q2rwjd.Noichl_2024_SynthData.pdf

---

# 10. 可直接用于论文/开题的 Gap 表述

## 中文版本

现有 3D 语义分割 benchmark 主要覆盖室内场景、自动驾驶场景和城市级点云理解，近年也开始出现面向工业设施的点云语义分割数据集。然而，这些 benchmark 尚不足以代表工业自动化现场中机器人周围环境的真实感知需求。与现有 benchmark 相比，工业机器人工作空间通常呈现出更强的局部性、遮挡性和布局可变性，传感器输入也更接近单帧或短时局部 3D 点云，而不是完整重建后的全场景点云。同时，工业场景涉及机械臂、夹爪、传送带、料箱、托盘、工件、夹具和安全围栏等任务相关类别，这些语义对象在现有主流 benchmark 中并未得到充分覆盖。除此之外，现有评测体系通常以 mIoU 为核心指标，尚未充分反映工业部署中对 safety-critical recall、object-of-interest recall、small object perception 和实时性的需求。最后，当前 open-vocabulary 3D benchmark 主要仍在室内生活场景上评估，缺乏针对工业设备、未知工件和临时障碍物的 zero-shot / open-vocabulary 泛化测试。因此，有必要构建一个面向工业机器人工作空间的 3D semantic segmentation benchmark，系统评估 fully supervised、layout generalization 和 open-vocabulary / zero-shot 方法在真实工业感知条件下的表现。

## 英文版本

Existing 3D semantic segmentation benchmarks have achieved substantial progress in indoor scene understanding, autonomous driving, and large-scale urban point cloud analysis. Recent efforts have also started to explore industrial facilities and collaborative robotic environments. However, these benchmarks do not yet sufficiently represent the perception requirements of industrial robotic workspaces. Compared with existing benchmarks, industrial automation scenes are more local, occlusion-prone, and layout-variable, while the sensing input is often closer to single-frame or short-horizon partial 3D observations rather than complete reconstructed scenes. In addition, industrial robotic workspaces involve task-relevant semantic categories such as robot arms, grippers, conveyors, bins, pallets, workpieces, fixtures, and safety fences, which are not adequately covered by mainstream benchmarks. Moreover, current evaluation protocols remain heavily centered on mIoU and do not fully capture deployment-relevant criteria such as safety-critical recall, object-of-interest recall, small-object perception, and runtime efficiency. Finally, existing open-vocabulary 3D benchmarks are still largely evaluated on indoor household scenes, leaving industrial equipment, unseen workpieces, and temporary obstacles underexplored in zero-shot and open-vocabulary settings. Therefore, a dedicated benchmark for industrial robotic workspace 3D semantic segmentation is needed to systematically evaluate fully supervised learning, layout generalization, and open-vocabulary / zero-shot capabilities under realistic industrial sensing conditions.
