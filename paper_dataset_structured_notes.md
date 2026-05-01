# 论文与数据集结构化梳理

> 重点放在“数据集到底是什么数据、代码里通常读成什么类型”。本文件基于当前目录 9 篇论文的 PDF 文本抽取，并用官方/准官方文档补齐代码层面的格式信息。

## 总览

| 论文/数据集 | 场景 | 主要任务 | 数据核心形态 | 代码层面常见类型 |
|---|---|---|---|---|
| Armeni et al. 2016 / S3DIS | 大型室内建筑 | 3D 语义解析、语义分割 | 彩色点云、房间/对象标注 | `N x 6` 或 `N x 7` 数组：`XYZRGB(+label)`；常见为 `float32` 坐标、`uint8/float32` RGB、`int64` label |
| Rozenberszki et al. 2022 / ScanNet200 | 室内 RGB-D 重建 | 200 类 3D 语义分割 | ScanNet mesh/点云上的扩展 200 类标签 | mesh/point features + per-vertex/per-point `int` semantic label；MinkowskiEngine 通常用 sparse coords `int32` + feats `float32` |
| Yeshwanth et al. 2023 / ScanNet++ | 高保真室内 | NVS、3D 语义/实例分割 | laser scan point cloud/mesh、DSLR、iPhone RGB-D、语义实例标注 | `.ply` mesh/point cloud；官方语义训练 `.pth` 字典：coords/colors/semantic labels/instance labels |
| Munasinghe et al. 2022 / COVERED | 协作机器人工作站 | 3D 点云语义分割 | 多 LiDAR 点云，逐点 6 类标注 | `.pcd` 点云 + `.npy` 数组；点通常是 `XYZ(+intensity/RGB)` float，label 是整型 |
| Yin et al. 2026 / Industrial3D | 工业 MEP / 水处理设施 | 工业点云语义分割、跨范式 benchmark | TLS 点云，12 类逐点标注 | `.txt` 和 `.ply`；论文明确为 `XYZRGB + label` |
| Yaghi et al. 2025 / 3DGENie | 工业合成场景 | 合成点云生成、语义分割训练增强 | Omniverse 生成点云与语义标签 | pipeline 输出“可扩展格式库”；实验数据本质为 point cloud tensor/array + per-point semantic label |
| KITTI benchmark | 自动驾驶 | stereo、flow、VO/SLAM、3D detection | 图像、Velodyne LiDAR、calib、3D box labels | image `uint8`；Velodyne `.bin` 为每点 4 个 `float32`：`x,y,z,reflectance`；label txt 混合 string/float/int |
| nuScenes | 自动驾驶多模态 | 3D detection/tracking，扩展 lidarseg/panoptic | 6 camera、1 lidar、5 radar、maps、JSON metadata | metadata tables 是 JSON/dict；lidarseg `.bin` 为 `uint8` label；panoptic `.npz` 为 `uint16` label |
| Waymo Open Dataset PVPS | 自动驾驶多相机视频 | 2D panoramic video panoptic segmentation | 5 camera、100k 图像、28 类、跨相机/时间 instance ID | Waymo proto/TFRecord；图像 `uint8`；panoptic label 通常解码成 semantic `int` + instance `int` mask/tensor |

## 1. S3DIS / 3D Semantic Parsing of Large-Scale Indoor Spaces

**论文核心**：提出对整栋建筑级点云做层级语义解析：先分解成语义空间，如房间/走廊，再解析空间内元素。论文数据集包含 5 个大型室内区域，总覆盖约 6020 平方米，超过 215M 点；后续社区通常称为 S3DIS，并扩展/整理为 6 个 Area、271 个房间、13 个语义类别的标准语义分割 benchmark。

**数据集背后是什么数据**：

- 原始输入是 colored 3D point cloud，即每个点有 3D 坐标和 RGB。
- 论文还提到注册的 RGB-D 图像，但其方法主要使用 3D 点云。
- 标注粒度包括空间级、对象/元素级；语义分割常用版本是逐点 13 类 label。

**代码层面类型**：

- 常见原始房间文件是文本/数组，每行类似 `x y z r g b`，对象类别由 annotation 文件夹或整合后的 label 给出。
- 训练前通常整理成 `numpy.ndarray`：`points.shape == (N, 6)` 或 `(N, 7)`。
- 推荐理解：
  - `xyz`: `float32`, shape `(N, 3)`
  - `rgb`: `uint8` 或归一化后的 `float32`, shape `(N, 3)`
  - `semantic_label`: `int64`/`int32`, shape `(N,)`

**适合与你的 indoor/industrial 研究比较的点**：S3DIS 是室内点云分割的基准，但它的类别偏建筑/家具，和工业 MEP 的 pipe/valve/flange 等存在强 domain gap。

## 2. ScanNet200 / Language-Grounded Indoor 3D Semantic Segmentation in the Wild

**论文核心**：在 ScanNet 原始标注上构造 200 类语义分割 benchmark，解决原 ScanNet 20 类不足以覆盖真实室内长尾语义的问题；方法上用 CLIP 文本 embedding 约束 3D feature learning。

**数据集背后是什么数据**：

- 基于 ScanNet 的 RGB-D 重建场景和表面标注。
- 从 ScanNet 的 607 个 raw categories 合并近义项后得到 550 个 unique semantic classes，再选出 200 类。
- 将 200 类按训练集中标注 surface points 的频率划分为 head/common/tail，用于长尾评估。

**代码层面类型**：

- 底层仍是 ScanNet mesh/point cloud 数据：顶点/采样点 + RGB/feature + semantic label。
- 稀疏卷积实现中通常转成：
  - `coords`: voxelized integer coordinates, `int32`, shape `(N, 4)`，含 batch index
  - `feats`: color/geometry features, `float32`, shape `(N, C)`
  - `labels`: semantic ids, `int64`, shape `(N,)`
- CLIP 部分的类别文本会转成 text embedding：`float32`, shape `(num_classes, D)`。

**注意**：ScanNet200 不是新传感器数据集，而是基于 ScanNet 的“更细语义标签/benchmark”。

## 3. ScanNet++

**论文核心**：高保真室内数据集，将高质量 laser scan 几何、33MP DSLR 图片、iPhone RGB-D 视频注册到同一场景；支持 novel view synthesis、3D semantic/instance segmentation。

**论文规模**：论文版写的是 460 scenes、280k DSLR images、超过 3.7M iPhone RGB-D frames。官方文档当前写数据集已包含 1006 scenes，默认下载约 1.5TB。

**数据集背后是什么数据**：

- `pc_aligned.ply`: laser scanner 点云，axis-aligned。
- `mesh_aligned_0.05.ply`: 从点云重建并降采样的 mesh。
- `mesh_aligned_0.05_semantic.ply`: vertex 上有 `label` 属性；未标注为 `-100`。
- `segments.json`: 每个 mesh vertex 对应 segment id。
- `segments_anno.json`: 每个 object 的 free-text label 和 segment 集合。
- DSLR/iPhone 图像、深度、mask、pose/transform 文件。

**代码层面类型**：

- 官方语义训练脚本输出 `.pth`，字段明确为：
  - `scene_id`: `str`
  - `sampled_coords`: `(n_samples, 3)`，采样点坐标，通常 `float32`
  - `sampled_colors`: `(n_samples, 3)`，RGB in `[0,1]`，Open3D 风格，`float32`
  - `sampled_labels`: `(n_samples,)`，semantic id，整型
  - `sampled_instance_labels`: `(n_samples,)`，instance id，整型
  - `sampled_instance_anno_id`: `(n_samples,)`，对应 `segments_anno.json` 的 id，整型
- 渲染深度图：官方说明是单通道 `uint16 png`，单位 mm，0 表示 invalid depth。

**与你的主题关系**：ScanNet++ 是 indoor high-fidelity 上限型数据集，适合对比“几何/图像质量很高但仍非工业 MEP”的差距。

## 4. COVERED

**论文核心**：面向人机协作/协作机器人工作站的 3D LiDAR semantic segmentation 数据集，解决工业 HRC 环境缺少逐点标注点云的问题。

**论文规模**：

- 218 frames，约 48M points，6 classes，industrial environment。
- 使用 4 个 Ouster OS0-128 LiDAR。
- 原始 20Hz，但标注采样为 1Hz。
- 每个 LiDAR 过滤/裁剪后约 60k points per point cloud。

**数据集背后是什么数据**：

- 多 LiDAR 合并后的机器人 cell 点云。
- 逐点标注 6 类，论文列出的类别包括 robots、humans、background/static objects 等工业协作对象。
- 覆盖多个协作机器人工作站场景/动作。

**代码层面类型**：

- 论文明确公开 `.pcd` 和 `.npy` 两种格式。
- `.pcd`：点云文件，通常由 Open3D/PCL 读取为点坐标、颜色/强度等字段。
- `.npy`：NumPy array，通常更适合训练 dataloader；可理解为：
  - `points`: `float32`, shape `(N, 3+)`
  - `labels`: integer array, shape `(N,)`
- 如果要接 KPConv/RandLA-Net，通常会被预处理成 subsampled point cloud + neighbor graph + label arrays。

## 5. Industrial3D

**论文核心**：目前这几篇里最贴近“工业室内/MEP 点云分割”的数据集。收集 operational water treatment facilities 中的 TLS 点云，强调类别极不均衡、尾类难识别、室内 benchmark 向工业 MEP 迁移失败。

**论文规模**：

- 20 room scenes，13 areas。
- 612M labelled points。
- 12 semantic classes。
- TLS 分辨率 6mm。
- 训练集 10 areas，527.8M points，86.1%；测试集按 area held-out。

**语义类别结构**：

- Head: rectangular beam、pipe、duct，占约 77%。
- Common: I-beam、tank 等。
- Tail: elbow、flange、pump、reducer、strainer、tee、valve 等，每类通常 <3%。

**代码层面类型**：

- 论文明确：`.txt` 和 `.ply` 两种格式，内容是 `XYZRGB + labels`。
- 每点 6 个属性加 label：
  - `x,y,z`: spatial coordinates，建议读成 `float32`
  - `r,g,b`: color，可能是 `uint8` 或读入后 `float32`
  - `label`: semantic class id，`int32/int64`
- `.ply` 可用 Open3D 读取点和颜色，但 label 可能需要读取自 vertex property；`.txt` 可用 `numpy.loadtxt`/`pandas.read_csv` 读成二维数组。

**重要观察**：该论文显示工业 MEP 难点不是“点云分割有没有模型”，而是长尾类别 + 几何相似性 + 局部邻域语义边界混杂。比如 flange/valve/elbow/tee 与 pipe 几何相似，常被模型吞到头部 pipe 类。

## 6. 3DGENie

**论文核心**：不是传统静态数据集论文，而是工业合成点云生成 pipeline。通过 procedural layout generation、scene construction、asset randomization、synthetic sensor placement 生成可控工业点云。

**实验数据规模**：

- 真实 car assembly line 数据：1,224,995 points，10 classes，50% train / 50% test。
- 合成数据：499 virtual scenes，每个 scene 用 40 cameras/sensors 捕获点云；清洗后 19,849,968 points，覆盖同样 10 classes。

**数据集背后是什么数据**：

- Omniverse 中构建工业场景和资产。
- 通过合成传感器模拟点云采集。
- 输出 raw sensor point cloud 和训练所需 annotation。
- 论文提到格式库可扩展，并支持如 SORDI 等格式。

**代码层面类型**：

- 训练时本质为：
  - `points`: `float32`, shape `(N, 3)` 或 `(N, 6)`，取决于是否含颜色/强度
  - `semantic_labels`: integer, shape `(N,)`
  - 可选 `instance_labels`、asset/object id、sensor pose
- 合成 pipeline 里还会有中间数据：
  - scene graph/layout tree：嵌套结构或对象列表
  - assets/materials/transforms：dict/list
  - camera/sensor placement：pose matrix，`float32`, shape `(4,4)`

**与你的主题关系**：可作为工业点云数据稀缺的补充路径，尤其适合写“真实 Industrial3D/COVERED + 合成 3DGENie”的数据策略。

## 7. KITTI Vision Benchmark Suite

**论文核心**：自动驾驶早期标杆 benchmark，提供 stereo、optical flow、visual odometry/SLAM、3D object detection。设备包括 stereo cameras、Velodyne HDL-64E、GPS/IMU。

**论文规模**：

- 389 stereo/optical-flow image pairs。
- 22 odometry sequences，39.2 km，约 41k frames。
- 3D object benchmark 从完整数据中抽取约 12k images、40k objects。

**代码层面类型**：

- 图像：`.png`，读入为 `uint8`, shape `(H,W,3)` 或灰度 `(H,W)`。
- Velodyne：`.bin`，每点 4 个 `float32`：`x, y, z, reflectance`，reshape 为 `(-1, 4)`。
- Calibration：`.txt`，投影矩阵/外参，读成 `float32` matrix。
- Object label：每行 15 个字段：
  - `type`: string/class
  - `truncated`: `float32`
  - `occluded`: int/class label
  - `alpha`: `float32`
  - `bbox`: 4 x `float32`
  - `dimensions`: 3 x `float32`
  - `location`: 3 x `float32`
  - `rotation_y`: `float32`

**注意**：KITTI 是 outdoor driving；对 indoor/industrial 点云研究主要是传感器/格式层面的参照，不是场景语义参照。

## 8. nuScenes

**论文核心**：大规模自动驾驶多模态数据集，强调完整 sensor suite：6 cameras、5 radars、1 lidar、360 度覆盖、map、3D box/attribute。

**论文规模**：

- 1000 scenes，每个约 20s。
- 约 1.4M images、400k lidar point clouds、1.3M radar sweeps、40k keyframes。
- 23 object classes，8 attributes；检测任务合并成 10 classes。

**数据集背后是什么数据**：

- `sample` / `sample_data` / `ego_pose` / `calibrated_sensor` / `sample_annotation` 等表。
- 多模态原始文件：camera images、lidar `.pcd/.bin` 风格点云、radar point cloud、maps。
- annotation 与 metadata 存在 JSON table schema 中，而不是每帧一个 label txt。

**代码层面类型**：

- devkit 读取后是 Python dict/table record。
- 常规 detection：
  - image: `uint8`
  - lidar points: `float32`, shape 常见 `(N, 5)`，含 `x,y,z,intensity,ring/time` 等 devkit 字段
  - boxes: center/size/yaw/velocity，`float32`
  - category/attribute/token: string
- lidarseg 扩展：
  - `.bin` label 文件是 `numpy.uint8` array，每个点一个 semantic label。
- panoptic 扩展：
  - `.npz` 文件是压缩 `numpy.uint16` array。
  - panoptic label 编码常用 `category_id * 1000 + instance_id`。

## 9. Waymo Open Dataset: Panoramic Video Panoptic Segmentation

**论文核心**：基于 Waymo Open Dataset 的 2D panoramic video panoptic segmentation 数据集。它的重点不是 3D 点云分割，而是多相机视频图像上的 panoptic label，要求 instance ID 跨时间、跨相机一致。

**论文规模**：

- 100k labeled camera images。
- 2,860 temporal sequences。
- 5 cameras。
- 28 semantic categories。
- training/validation/test: 70% / 10% / 20%。
- training：2,800 sequences，每个 sequence 为 5 temporal frames x 5 cameras = 25 images。
- validation/test：100 temporal frames x 5 cameras。

**数据集背后是什么数据**：

- Waymo 原始数据：5 camera images、LiDAR point clouds、3D boxes、2D boxes、calibration/pose。
- PVPS 标签：每个像素有 semantic class 和 instance ID。
- Vehicle、Pedestrian、Cyclist 相关类别提供 instance segmentation，并跨相机/时间保持一致。

**代码层面类型**：

- Waymo 原始格式是 protocol buffer / TFRecord；官方 API 解码为 frame proto 或 tensor。
- camera image：`uint8`, shape `(H,W,3)`。
- panoptic mask：通常解码为二维整型 tensor/array：
  - `semantic_label`: `int32`, shape `(H,W)`
  - `instance_id`: `int32`, shape `(H,W)`
  - 或 packed panoptic id：`int32`, shape `(H,W)`
- 2D/3D boxes：`float32` 几何字段 + string/int class + tracking id。

**与你的主题关系**：它不是 indoor，也不是点云主任务；如果你的论文综述聚焦“3D indoor/industrial semantic segmentation”，它应放在“自动驾驶多模态/视频 panoptic 的对照数据集”，不要和 S3DIS/ScanNet++/Industrial3D 直接同类比较。

## 推荐综述组织方式

1. **室内建筑点云基准**：S3DIS、ScanNet200、ScanNet++  
   说明 indoor benchmark 从 `XYZRGB point cloud` 走向 high-fidelity mesh、多模态 RGB-D/DSLR，但语义类别仍偏日常室内。

2. **工业/机器人点云数据**：COVERED、Industrial3D、3DGENie  
   说明工业数据更关注 robot cell、MEP、真实/合成结合；难点是传感器遮挡、长尾类别、几何相似类别。

3. **自动驾驶多模态对照**：KITTI、nuScenes、Waymo PVPS  
   说明自动驾驶数据格式成熟、传感器融合丰富，但 outdoor driving 的语义/空间结构与 indoor industrial 差异明显。

## 代码读取时的统一抽象

多数点云语义分割数据集最终都可以归一化为：

```python
sample = {
    "coords": FloatTensor[N, 3],       # x, y, z
    "features": FloatTensor[N, C],     # rgb/intensity/normal/height...
    "semantic": LongTensor[N],         # class id
    "instance": LongTensor[N] | None,  # optional
    "scene_id": str,
}
```

图像/视频 panoptic 数据集通常归一化为：

```python
sample = {
    "image": UInt8Tensor[H, W, 3],
    "semantic": LongTensor[H, W],
    "instance": LongTensor[H, W],
    "camera": str,
    "timestamp": int,
    "pose": FloatTensor[4, 4] | None,
}
```

多模态自动驾驶数据集通常再额外有：

```python
sample = {
    "images": dict[str, UInt8Tensor[H, W, 3]],
    "lidar": FloatTensor[N, C],
    "radar": FloatTensor[M, C],
    "calib": dict[str, FloatTensor[...]],
    "boxes_3d": FloatTensor[K, 7 or 9],
    "labels": LongTensor[K],
    "tokens": list[str],
}
```

## 资料来源

- 本地 PDF：当前文件夹 9 篇论文，文本抽取在 `_paper_text/`。
- ScanNet++ 官方文档：https://scannetpp.mlsg.cit.tum.de/scannetpp/documentation
- ScanNet++ 官方 toolkit：https://github.com/scannetpp/scannetpp
- ScanNet200 项目页：https://rozdavid.github.io/scannet200
- nuScenes tutorial / lidarseg-panoptic tutorial：https://www.nuscenes.org/tutorials/nuscenes_lidarseg_panoptic_tutorial.html
- Waymo Open Dataset perception/about：https://waymo.com/open/
- TensorFlow Datasets KITTI feature schema：https://github.com/tensorflow/datasets/blob/master/docs/catalog/kitti.md
