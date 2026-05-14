Task:
  3D point cloud semantic segmentation for synthetic industrial automation scenes.

Input:
  XYZ or XYZRGB point cloud generated from Isaac Sim.

Output:
  Per-point semantic label.

Metrics:
  mIoU, OA, mAcc, per-class IoU, head/common/tail mIoU.

Splits:
  train / val / test by scene layout, not by random point sampling.

Stress tests:
  sparsity, noise, occlusion, class imbalance, unseen layout.
