# SOTA 3D Semantic Segmentation Methods

> Checked on: 2026-05-01.  
> “Open-source status” is roughly categorized as `Yes`, `Partial`, or `No / not found`, based on whether the code repository is public and whether a clear license is available. Some methods are originally designed for instance, panoptic, open-vocabulary, or promptable segmentation, but are included because they are commonly used as important references or baselines for 3D semantic segmentation.

## Fully Supervised

| Method | Year | Main benchmarks / datasets | Project link | Code link | Open-source status | Notes |
|---|---:|---|---|---|---|---|
| Point Transformer V3 (PTv3) | 2024 | ScanNet, ScanNet200, S3DIS, ScanNet++, nuScenes, Waymo | [Project / Model Zoo](https://github.com/Pointcept/PointTransformerV3) | [GitHub](https://github.com/Pointcept/PointTransformerV3), [Pointcept](https://github.com/Pointcept/Pointcept) | Yes, MIT | A strong recent closed-set 3D semantic segmentation backbone. Pointcept supports ScanNet, ScanNet200, S3DIS, and ScanNet++. |
| CDSegNet | 2025 | ScanNet, ScanNet200, nuScenes | [Repo README](https://github.com/QWTforGithub/CDSegNet) | [GitHub](https://github.com/QWTforGithub/CDSegNet) | Yes, MIT | Fully supervised closed-set segmentation with a single-step conditional diffusion / CNF framework built on PTv3. Particularly relevant for robustness to sparse and noisy point clouds. |
| SparseUNet / MinkUNet / SpUNet in Pointcept | baseline / ongoing | ScanNet, ScanNet200, S3DIS, SemanticKITTI, nuScenes | [Pointcept](https://github.com/Pointcept/Pointcept) | [GitHub](https://github.com/Pointcept/Pointcept) | Yes, MIT | Sparse-convolution U-Net family, widely used as fully supervised closed-set baselines. |
| Superpoint Transformer (SPT) / EZ-SP | 2023 / 2026 | S3DIS, ScanNet, KITTI-360, DALES | [Repo README](https://github.com/drprojects/superpoint_transformer) | [GitHub](https://github.com/drprojects/superpoint_transformer) | Yes, MIT | Superpoint graph plus transformer architecture. Strong S3DIS 6-fold semantic segmentation performance with good efficiency. |
| OneFormer3D | 2024 | ScanNet, ScanNet200, S3DIS | [Paper page](https://huggingface.co/papers/2311.14405) | [GitHub](https://github.com/filaPro/oneformer3d) | Yes, public repo | A unified model for semantic, instance, and panoptic segmentation. Often cited as a strong method on ScanNet, ScanNet200, and S3DIS. |
| PointNeXt / OpenPoints | 2022 | S3DIS, ScanObjectNN, ShapeNetPart | [Project](https://guochengqian.github.io/PointNeXt/projects/pointnext/) | [GitHub](https://github.com/guochengqian/PointNeXt) | Yes, MIT; repository archived | Revisits PointNet++ with improved training and scaling strategies. Previously reported strong S3DIS 6-fold results. |
| KPConv / KP-FCNN | 2019 | S3DIS, ScanNet, Semantic3D, NPM3D, SemanticKITTI | [Repo README](https://github.com/HuguesTHOMAS/KPConv) | [GitHub](https://github.com/HuguesTHOMAS/KPConv), [PyTorch version](https://github.com/HuguesTHOMAS/KPConv-PyTorch) | Yes, MIT | Classic kernel point convolution method. Still used as a baseline in many indoor and industrial point-cloud papers. |
| RandLA-Net | 2020 | S3DIS, Semantic3D, SemanticKITTI, Toronto3D, NPM3D; often used on Industrial3D / COVERED | [Project](https://randla-net.cs.ox.ac.uk/) | [GitHub](https://github.com/QingyongHu/RandLA-Net) | Partial, CC BY-NC-SA 4.0 | Efficient large-scale point-cloud segmentation method. Used as a fully supervised baseline in Industrial3D. |

## Few-Shot

| Method | Year | Main benchmarks / datasets | Project link | Code link | Open-source status | Notes |
|---|---:|---|---|---|---|---|
| attMPTI / Few-shot 3D Point Cloud Semantic Segmentation | 2021 | S3DIS, ScanNet | [Paper / Repo](https://github.com/Na-Z/attMPTI) | [GitHub](https://github.com/Na-Z/attMPTI) | Yes, MIT | One of the classic starting points for few-shot 3D semantic segmentation. Uses multi-prototype learning and transductive label propagation. |
| COSeg: Rethinking Few-shot 3D Point Cloud Semantic Segmentation | 2024 | S3DIS, ScanNetv2 | [CVPR page](https://cvpr.thecvf.com/virtual/2024/poster/30254) | [GitHub](https://github.com/ZhaochongAn/COSeg) | Yes, public repo | Proposes a stricter FS-PCS setting and addresses foreground leakage and sparse point distribution issues. |
| DENet: Dual Enhancement Network | 2024 | S3DIS, ScanNet | [IJCAI page](https://www.ijcai.org/proceedings/2024/164) | Official code not found | No / not found | Uses support-query mutual aggregation and prototype purification. The paper reports performance above previous SOTA methods. |
| Prototype Optimization + Self-Training | 2025 | S3DIS, ScanNet | [ScienceDirect](https://www.sciencedirect.com/science/article/abs/pii/S001044852500137X) | Official code not found | No / not found | Refines support prototypes and uses query pseudo-prototypes for self-training. The paper states that data are available on request. |
| GFS-VL: Generalized Few-shot 3D Point Cloud Segmentation with VLM | 2025 | ScanNet, ScanNet200, ScanNet++ | [Hugging Face](https://huggingface.co/ZhaochongAn/GFS_VL) | [GitHub](https://github.com/ZhaochongAn/GFS-VL) | Yes, public repo; HF lists MIT | Combines noisy dense pseudo-labels from 3D vision-language models with sparse few-shot annotations. |
| MM-FSS: Multimodality Helps Few-shot 3D Point Cloud Semantic Segmentation | 2025 | S3DIS, ScanNet | [Paper page](https://huggingface.co/papers/2410.22489) | No standalone official code found; may be related to the COSeg / GFS-VL ecosystem | No / unconfirmed | Uses text labels and 2D image modality to improve few-shot point-cloud segmentation. |

## Zero-Shot / Open-Vocabulary

| Method | Year | Main benchmarks / datasets | Project link | Code link | Open-source status | Notes |
|---|---:|---|---|---|---|---|
| OpenScene | 2023 | ScanNet, Matterport3D, nuScenes; zero-shot 3D semantic segmentation | [Project](https://pengsongyou.github.io/openscene) | [GitHub](https://github.com/pengsongyou/openscene) | Yes, Apache-2.0 | Embeds dense 3D point features into the CLIP feature space. A representative zero-shot / open-vocabulary 3D scene understanding method without 3D labels. |
| PLA: Language-Driven Open-Vocabulary 3D Scene Understanding | 2023 | ScanNet, S3DIS; open-vocabulary semantic and instance segmentation | [Project](https://dingry.github.io/projects/PLA) | [GitHub](https://github.com/CVMI-Lab/PLA) | Yes, Apache-2.0 | Distills vision-language foundation-model knowledge into 3D using multi-view captions and 3D-language contrastive learning. |
| RegionPLC | 2024 | ScanNet, ScanNet200, nuScenes | [PLA / RegionPLC repo](https://github.com/CVMI-Lab/PLA) | [GitHub branch](https://github.com/CVMI-Lab/PLA/tree/regionplc) | Yes, Apache-2.0 | Regional point-language contrastive learning for open-world / open-vocabulary 3D scene understanding. |
| Diff2Scene | 2024 | ScanNet200, Replica, and related open-vocabulary 3D benchmarks | [Project](https://diff2scene.github.io/) | Public code link not found | No / not found | Uses text-to-image diffusion and 2D foundation features for open-vocabulary 3D semantic segmentation. The project page reports a clear improvement over previous ScanNet200 SOTA. |
| OpenMask3D | 2023 | ScanNet200, Replica | [Project](https://openmask3d.github.io/) | [GitHub](https://github.com/OpenMask3D/openmask3d) | Yes, public repo | Strictly an open-vocabulary 3D instance segmentation method, but frequently used as an open-vocabulary 3D segmentation reference. |
| OpenNeRF | 2024 | Replica and neural-scene benchmarks | [Project](https://opennerf.github.io/) | Code link available on project page | Yes / license needs further checking | Open-set 3D neural scene segmentation using pixel-wise features and rendered novel views. More NeRF-based than raw point-cloud-based. |

## Foundation-Model-Based

| Method | Year | Main benchmarks / datasets | Project link | Code link | Open-source status | Notes |
|---|---:|---|---|---|---|---|
| DITR: DINO in the Room | 2026 / 2025 workshop | ScanNet, ScanNet200, S3DIS, ScanNet++, nuScenes, SemanticKITTI | [Project](https://visualcomputinginstitute.github.io/ditr/) | [GitHub](https://github.com/VisualComputingInstitute/DITR) | Yes, AGPL-3.0 | Projects DINOv2 / DINOv3 2D foundation features into 3D and injects them into a 3D backbone. Strong on ScanNet++ challenge-related settings. |
| ODIN | 2024 | ScanNet, ScanNet200, S3DIS, Matterport3D, AI2THOR, COCO | [Project](https://odin-seg.github.io/) | [GitHub](https://github.com/ayushjain1144/odin) | Yes, public repo | A single model for 2D and 3D segmentation, alternating 2D within-view fusion and 3D cross-view fusion. |
| Sonata | 2025 | ScanNet, ScanNet200, S3DIS, nuScenes, Waymo, and others | [Project / Pointcept](https://github.com/Pointcept/Pointcept) | [GitHub](https://github.com/facebookresearch/sonata), [Pointcept](https://github.com/Pointcept/Pointcept) | Yes, Apache-2.0; weights under CC-BY-NC 4.0 | Self-supervised pretraining for PTv3-style point representations. Full fine-tuning improves indoor and outdoor 3D segmentation. |
| PonderV2 | 2025 | ScanNet, S3DIS, Structured3D, and related indoor datasets | [Repo](https://github.com/OpenGVLab/PonderV2) | [GitHub](https://github.com/OpenGVLab/PonderV2) | Yes, MIT | A universal 3D pretraining paradigm based on differentiable neural rendering. |
| PPT: Point Prompt Training | 2024 | ScanNet, S3DIS, Structured3D, ScanNet200 | [Pointcept / PTv3](https://github.com/Pointcept/PointTransformerV3) | [Pointcept](https://github.com/Pointcept/Pointcept) | Yes, MIT | Multi-dataset point prompt training. Often combined with PTv3 as a large-scale 3D representation learning strategy. |
| Point-SAM | 2025 | Multiple indoor, outdoor, and part-segmentation benchmarks; used as a promptable/foundation baseline in Industrial3D | [Project](https://point-sam.github.io/) | [GitHub](https://github.com/zyc00/Point-SAM) | Partial; code is public but the release schedule suggests training/evaluation code and data are incomplete | A 3D promptable segmentation model distilled from SAM / 2D pseudo labels. Useful for zero-shot proposals and interactive annotation. |
| Segment Anything 3D / SAM3D | 2023 workshop | ScanNet and other 3D scenes | [Repo](https://github.com/Pointcept/SegmentAnything3D) | [GitHub](https://github.com/Pointcept/SegmentAnything3D) | Yes, public repo | Transfers 2D SAM segmentation information into 3D. More of a tool/prototype, but often used as a foundation-model-based baseline. |

## Weakly Supervised / Label-Efficient / Unsupervised

| Method | Year | Main benchmarks / datasets | Project link | Code link | Open-source status | Notes |
|---|---:|---|---|---|---|---|
| SQN: Semantic Query Network | 2022 | S3DIS, ScanNet, Semantic3D, SemanticKITTI, NPM3D, Toronto3D; also used in Industrial3D | [Paper / repo](https://github.com/QingyongHu/SQN) | [GitHub](https://github.com/QingyongHu/SQN) | Yes, public repo | Weakly supervised 3D semantic segmentation with very sparse point labels. Highly relevant to industrial scenes where dense labels are expensive. |
| One Thing One Click | 2021 | S3DIS, ScanNet | [Paper summary](https://liner.com/review/one-thing-one-click-selftraining-approach-for-weakly-supervised-3d) | Official code not confirmed | No / not found | Self-training from one-click annotations. Useful conceptual baseline for component-level industrial annotation. |
| One Class One Click (OCOC) | 2023 | Semantic3D and terrestrial LiDAR scenes | [ScienceDirect](https://www.sciencedirect.com/science/article/pii/S0924271623002344) | [GitHub](https://github.com/PuzoW/One-Class-One-Click) | Yes, public repo | Combines quasi scene-level weak labels with active learning. Relevant for reducing annotation cost in large scans. |
| GrowSP | 2023 | S3DIS, ScanNet, SemanticKITTI | [Paper page](https://huggingface.co/papers/2305.16404) | [GitHub](https://github.com/vLAR-group/GrowSP) | Yes, public repo | Unsupervised 3D semantic segmentation through growing superpoints and clustering. Useful when no industrial labels are available. |
| PointDC | 2023 | ScanNet-v2, S3DIS | [Paper page](https://huggingface.co/papers/2304.08965) | Official code not found | No / not found | Unsupervised 3D segmentation using cross-modal distillation and super-voxel clustering. Relevant if RGB views are available but labels are not. |

## Semi-Supervised / Pseudo-Labeling

| Method | Year | Main benchmarks / datasets | Project link | Code link | Open-source status | Notes |
|---|---:|---|---|---|---|---|
| SQN + pseudo-label retraining | 2022 / used later | S3DIS, ScanNet, Industrial3D-style sparse-label settings | [SQN repo](https://github.com/QingyongHu/SQN) | [GitHub](https://github.com/QingyongHu/SQN) | Yes, public repo | Industrial3D discusses pseudo-label retraining with SQN-style sparse labels. Useful when sparse labels and many unlabeled points coexist. |
| Class-Imbalanced SSL via Decoupling Optimization | 2024 | S3DIS, ScanNet-v2, Semantic3D, SemanticKITTI | [ScienceDirect](https://www.sciencedirect.com/science/article/pii/S0031320324004527) | Official code not found | No / not found | Semi-supervised learning with two-round pseudo-labels and class-imbalance-aware optimization. Relevant to industrial long-tail classes. |
| xMoSSDA / cross-modal semi-supervised domain adaptation | 2022 | nuScenes-lidarseg, VirtualKITTI and cross-domain LiDAR settings | [Repo](https://github.com/valeoai/xmuda_journal) | [GitHub](https://github.com/valeoai/xmuda_journal) | Yes, public repo | Extends xMUDA to cross-modal semi-supervised domain adaptation. Useful for mixed labeled/unlabeled industrial deployments with RGB + point clouds. |

## Domain Adaptation / Domain Generalization / Synthetic-to-Real

| Method | Year | Main benchmarks / datasets | Project link | Code link | Open-source status | Notes |
|---|---:|---|---|---|---|---|
| xMUDA | 2020 | A2D2, SemanticKITTI, nuScenes and cross-domain LiDAR settings | [Project](https://valeoai.github.io/publications/xmuda/) | [GitHub](https://github.com/valeoai/xmuda) | Yes, public repo | Cross-modal unsupervised domain adaptation for 3D semantic segmentation. Important when sensors, factories, or lighting conditions shift. |
| CoSMix | 2022 | SynLiDAR to SemanticKITTI, LiDAR UDA settings | [NVIDIA research page](https://research.nvidia.com/labs/dvl/publication/saltori2022cosmix/) | [GitHub](https://github.com/saltoricristiano/cosmix-uda) | Yes, public repo | Compositional semantic mixing for point-cloud domain adaptation. Relevant to synthetic-to-real industrial transfer. |
| DODA | 2022 | 3D-FRONT to ScanNet / S3DIS | [Paper summary](https://researchtrend.ai/papers/2204.01599) | [GitHub](https://github.com/CVMI-Lab/DODA) | Yes, public repo | Data-oriented sim-to-real adaptation for indoor 3D semantic segmentation, including virtual scan simulation and tail-aware cuboid mixing. |
| SynLiDAR / PCT-Net | 2022 | SynLiDAR to SemanticKITTI | [Project](https://sg-vilab.github.io/publication/xiao2021synlidar/) | [GitHub](https://github.com/xiaoaoran/SynLiDAR) | Yes, public repo | Synthetic LiDAR dataset plus point-cloud translation for synthetic-to-real semantic segmentation. More autonomous-driving oriented, but useful conceptually. |
| STPLS3D | 2022 | Synthetic and real photogrammetry point clouds | [Project](https://www.stpls3d.com/) | [GitHub](https://github.com/meidachen/STPLS3D) | Yes, public repo | Synthetic + real 3D point-cloud benchmark for semantic and instance segmentation. Useful for discussing simulation-generated point-cloud data. |
| 3DGENie | 2025 | Industrial synthetic point-cloud generation | Local paper in this folder | Project/code link not confirmed | No / not confirmed | Directly relevant to industrial automation: procedural industrial scene generation and synthetic sensor simulation. |

## Long-Tail / Class-Imbalance-Aware

| Method | Year | Main benchmarks / datasets | Project link | Code link | Open-source status | Notes |
|---|---:|---|---|---|---|---|
| ScanNet200 language-grounded learning | 2022 | ScanNet200 | [Project](https://rozdavid.github.io/scannet200) | Project page has code link | Yes / code available from project page | Introduces head/common/tail splits and uses CLIP text anchors, instance sampling, and class-balanced loss to address long-tail 3D semantics. |
| RegionPLC | 2024 | ScanNet, ScanNet200, nuScenes | [PLA / RegionPLC repo](https://github.com/CVMI-Lab/PLA) | [GitHub branch](https://github.com/CVMI-Lab/PLA/tree/regionplc) | Yes, Apache-2.0 | Open-vocabulary regional point-language contrastive learning. Particularly relevant to rare industrial component classes. |
| Class-Imbalanced SSL via Decoupling Optimization | 2024 | S3DIS, ScanNet-v2, Semantic3D, SemanticKITTI | [ScienceDirect](https://www.sciencedirect.com/science/article/pii/S0031320324004527) | Official code not found | No / not found | Explicitly targets class-imbalanced semi-supervised 3D point-cloud segmentation. |
| Industrial3D tail-aware evaluation | 2026 | Industrial3D | Local paper in this folder | [Project mentioned in paper](https://github.com/pointcloudyc/Industrial3D) | Public availability claimed in paper | Not a method only, but a benchmark framing. It highlights head/common/tail MEP categories and shows failure modes on valves, flanges, reducers, strainers, etc. |

## Geometry / Topology / Boundary-Aware

| Method | Year | Main benchmarks / datasets | Project link | Code link | Open-source status | Notes |
|---|---:|---|---|---|---|---|
| Superpoint Graph (SPG) | 2018 | S3DIS, Semantic3D, vKITTI3D | [Repo README](https://github.com/loicland/superpoint_graph) | [GitHub](https://github.com/loicland/superpoint_graph) | Yes, MIT; no longer maintained | Uses geometrically homogeneous superpoints and graph reasoning. Very relevant to industrial components with strong connectivity and topology. |
| Superpoint Transformer (SPT) | 2023 | S3DIS, ScanNet, KITTI-360, DALES | [Repo README](https://github.com/drprojects/superpoint_transformer) | [GitHub](https://github.com/drprojects/superpoint_transformer) | Yes, MIT | Modern successor to SPG-style reasoning. Good fit for large industrial scans where superpoints reduce complexity. |
| BFANet | 2025 | ScanNet200 and general 3D semantic segmentation benchmarks | [Paper summary](https://www.researchgate.net/publication/389917992_BFANet_Revisiting_3D_Semantic_Segmentation_with_Boundary_Feature_Analysis) | [GitHub](https://github.com/weiguangzhao/BFANet) | Yes, public repo | Boundary feature analysis for 3D semantic segmentation. Relevant for adjacent industrial components with ambiguous boundaries. |
| BIDEL / boundary-inner disentanglement | 2023 | S3DIS and other point-cloud benchmarks | [Paper](https://www.mdpi.com/2076-3417/13/6/4053) | Official code not found | No / not found | Boundary-inner feature disentanglement. Useful as a boundary-aware conceptual category for pipes, elbows, flanges, and valves. |

## Multi-Modal / CAD-BIM-Assisted / Industrial-Prior Methods

| Method / direction | Year | Main benchmarks / datasets | Project link | Code link | Open-source status | Notes |
|---|---:|---|---|---|---|---|
| OpenScene | 2023 | ScanNet, Matterport3D, nuScenes | [Project](https://pengsongyou.github.io/openscene) | [GitHub](https://github.com/pengsongyou/openscene) | Yes, Apache-2.0 | Uses posed RGB images and point clouds to learn CLIP-aligned 3D features. Relevant if industrial scans include RGB panoramas. |
| DITR | 2026 / 2025 workshop | ScanNet, ScanNet200, S3DIS, ScanNet++, nuScenes | [Project](https://visualcomputinginstitute.github.io/ditr/) | [GitHub](https://github.com/VisualComputingInstitute/DITR) | Yes, AGPL-3.0 | Injects 2D foundation-model features into 3D segmentation. Relevant to RGB + TLS / RGB-D industrial capture. |
| BIM / CAD-assisted semantic segmentation | direction | Industrial MEP, construction, scan-to-BIM | Industrial3D and related scan-to-BIM literature | Varies by paper | Mixed | Important industrial-prior category: use BIM/CAD/P&ID, primitive libraries, or asset catalogs to guide segmentation beyond raw geometry. |
| Primitive-aware segmentation | direction | Pipes, ducts, beams, tanks, valves, flanges | Industrial3D-style datasets | Varies by paper | Mixed | Industrial components are often primitive-like or topology-defined. Methods using cylinders, planes, centerlines, skeletons, or MEP connectivity should be reviewed separately. |

## Active Learning / Continual Learning / Deployment-Oriented

| Method / direction | Year | Main benchmarks / datasets | Project link | Code link | Open-source status | Notes |
|---|---:|---|---|---|---|---|
| One Class One Click (OCOC) | 2023 | Semantic3D / terrestrial LiDAR | [ScienceDirect](https://www.sciencedirect.com/science/article/pii/S0924271623002344) | [GitHub](https://github.com/PuzoW/One-Class-One-Click) | Yes, public repo | Weak supervision plus active learning. Useful when an annotator can click one representative point per class or scene. |
| Active learning for point-cloud segmentation | direction | S3DIS, Semantic3D, SemanticKITTI, industrial scans | Survey / method-dependent | Varies by method | Mixed | Important when annotation budget is limited. Search for uncertainty sampling, diversity sampling, and one-click labeling schemes. |
| Continual / class-incremental 3D segmentation | direction | ScanNet, SemanticKITTI, nuScenes, industrial streams | Method-dependent | Varies by method | Mixed | Relevant when factories add new equipment or classes over time and retraining from scratch is expensive. |
| Real-time / lightweight segmentation | direction | COVERED, robot workcells, autonomous systems | RandLA-Net, SPT/EZ-SP, SparseUNet, KPConv variants | Varies | Mixed | Important for industrial automation deployment, especially robot safety, online monitoring, and edge compute. |

## Top Reported Scores by Category

> These are **not globally comparable scores**. Each row keeps the original benchmark and metric used by the method. I use this table as a “best reported evidence” index, not as a single unified leaderboard.

| Category | Rank | Method | Reported score | Benchmark / split | Metric | Source / note |
|---|---:|---|---:|---|---|---|
| Fully Supervised | 1 | CDSegNet | 77.9 | ScanNet val | mIoU (%) | Reported in the official [CDSegNet README](https://github.com/QWTforGithub/CDSegNet). |
| Fully Supervised | 2 | PTv3 | 77.6 | ScanNet val | mIoU (%) | Reported in the [PTv3 model zoo](https://huggingface.co/Pointcept/PointTransformerV3). |
| Few-Shot | 1 | attMPTI | 54.86 | S3DIS, classic 2-way 1-shot mean | mIoU (%) | Classic FS-PCS protocol; score reported in later comparison tables. |
| Few-Shot | 2 | COSeg | 47.21 | S3DIS, new stricter 1-way 1-shot mean | mIoU (%) | New COSeg protocol removes foreground leakage; not directly comparable to classic scores. |
| Zero-Shot / Open-Vocabulary | 1 | PLA + self-training | 70.3 | ScanNet B15/N4 | hIoU (%) | Open-vocabulary semantic segmentation result from PLA paper table. |
| Zero-Shot / Open-Vocabulary | 2 | RegionPLC | 69.9 | ScanNet open-world split | hIoU (%) | Regional point-language contrastive learning result from RegionPLC paper table. |
| Foundation-Model-Based | 1 | DITR | 41.2 | ScanNet200 val | mIoU (%) | Reported by ScanNet200 leaderboard aggregators such as HyperAI / OpenCodePapers. |
| Foundation-Model-Based | 2 | ODIN | 40.5 | ScanNet200 val | mIoU (%) | Reported by ScanNet200 leaderboard aggregators such as HyperAI / OpenCodePapers. |
| Weakly Supervised / Label-Efficient / Unsupervised | 1 | One Class One Click (OCOC) | 85.2 | Semantic3D | average F1 (%) | Uses about 2‱ labels; metric is F1, not mIoU. |
| Weakly Supervised / Label-Efficient / Unsupervised | 2 | SQN | 63.7 | S3DIS 6-fold, 0.1% labels | mIoU (%) | Reported in weak-supervision comparison tables. |
| Semi-Supervised / Pseudo-Labeling | 1 | Class-imbalanced SSL via decoupling optimization | SOTA claimed | S3DIS, ScanNet-v2, Semantic3D, SemanticKITTI | mIoU (%) | Public abstract states new SOTA under 1% and 1-point SSL settings; exact top score varies by dataset. |
| Semi-Supervised / Pseudo-Labeling | 2 | SQN + pseudo-label retraining | 60.55 | S3DIS Area 5, 0.1% labels | mIoU (%) | Reported in the Industrial3D paper appendix when reproducing SQN on S3DIS. |
| Domain Adaptation / Domain Generalization / Synthetic-to-Real | 1 | xMUDA | 59.3 | USA/Singapore target scenario | mIoU (%) | 2D stream score from xMUDA paper summary; 3D stream is reported as 52.0 in the same scenario. |
| Domain Adaptation / Domain Generalization / Synthetic-to-Real | 2 | CoSMix-SSDA | 48.9 | SemanticKITTI to nuScenes, SSDA | mIoU (%) | Reported in CoSMix paper text; UDA and SSDA settings differ. |
| Long-Tail / Class-Imbalance-Aware | 1 | ScanNet200 language-grounded learning | 28.87 | ScanNet200 val | mIoU all (%) | Also reports tail mIoU 12.41; designed around head/common/tail categories. |
| Long-Tail / Class-Imbalance-Aware | 2 | RegionPLC | 15.1 | ScanNet200 B170/N30 | hIoU (%) | Open-world long-tail setting; also reports unseen mIoU 11.8. |
| Geometry / Topology / Boundary-Aware | 1 | EZ-SP | 76.1 | S3DIS 6-fold | mIoU (%) | Reported in the Superpoint Transformer repository. |
| Geometry / Topology / Boundary-Aware | 2 | Superpoint Transformer (SPT) | 76.0 | S3DIS 6-fold | mIoU (%) | Reported in the SPT paper/repository. |
| Multi-Modal / CAD-BIM-Assisted / Industrial-Prior Methods | 1 | OpenScene | 54.2 | ScanNetv2 zero-shot | mIoU (%) | Open-vocabulary 3D result using LSeg features and 2D-3D ensembling. |
| Multi-Modal / CAD-BIM-Assisted / Industrial-Prior Methods | 2 | DITR | 41.2 | ScanNet200 val | mIoU (%) | Uses 2D DINO features projected into 3D; benchmark differs from OpenScene. |
| Active Learning / Continual Learning / Deployment-Oriented | 1 | One Class One Click (OCOC) | 85.2 | Semantic3D | average F1 (%) | Active weak supervision with one-class-one-click labels. |
| Active Learning / Continual Learning / Deployment-Oriented | 2 | RandLA-Net | 70.0 | S3DIS 6-fold | mIoU (%) | Lightweight large-scale segmentation baseline; often used for deployment-oriented comparisons. |

## Quick Selection Guide

| Research goal | Methods to prioritize |
|---|---|
| Closed-set SOTA 3D semantic segmentation | PTv3, CDSegNet, DITR, Superpoint Transformer, OneFormer3D, PointNeXt |
| Low-label or few-shot segmentation | COSeg, GFS-VL, attMPTI, DENet |
| Weak-label / label-efficient industrial annotation | SQN, One Thing One Click, One Class One Click, GrowSP |
| Open-vocabulary or zero-shot segmentation | OpenScene, PLA, RegionPLC, Diff2Scene |
| Foundation-model or promptable 3D segmentation | DITR, Sonata, PonderV2, ODIN, Point-SAM, SAM3D |
| Synthetic-to-real / cross-factory transfer | xMUDA, CoSMix, DODA, SynLiDAR / PCT-Net, STPLS3D, 3DGENie |
| Long-tail industrial components | ScanNet200 language-grounded learning, RegionPLC, class-imbalanced SSL, Industrial3D tail-aware evaluation |
| Geometry, topology, and boundary-sensitive segmentation | SPG, SPT, BFANet, BIDEL-style boundary-inner disentanglement |
| Robust segmentation under sparse or noisy points | CDSegNet, SQN, RandLA-Net, PTv3 + robustness augmentation |
| Transfer to industrial MEP / COVERED / Industrial3D | Start with PTv3 / RandLA-Net / KPConv / SparseUNet as closed-set baselines, add SQN / pseudo-labeling for sparse annotation, then add OpenScene / RegionPLC / Point-SAM as open-vocabulary or promptable comparisons |

## Notes

- Few-shot 3D semantic segmentation is still mostly evaluated on S3DIS and ScanNet. Few-shot studies on ScanNet++, Industrial3D, and COVERED are still limited.
- Zero-shot and foundation-model-based methods overlap. For example, OpenScene is zero-shot and CLIP-based, while DITR is foundation-model-based but usually still uses supervised fine-tuning.
- The original KITTI benchmark is not the same as SemanticKITTI. For autonomous-driving 3D semantic segmentation, SemanticKITTI, nuScenes-lidarseg, and Waymo LiDAR segmentation are more appropriate than the original KITTI detection/odometry paper.
- For industrial automation, the most important extra categories are label-efficient learning, synthetic-to-real/domain adaptation, long-tail-aware learning, and geometry/topology-aware segmentation. These match the actual constraints of industrial scans better than a purely benchmark-driven method taxonomy.
