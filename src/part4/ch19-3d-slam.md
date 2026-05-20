# 第 19 章 三维视觉与 SLAM 入门

## 三维视觉的几个流派

| 方法 | 输入 | 输出 |
|------|------|------|
| **立体视觉(双目)** | 两个相机 | 深度图 |
| **结构光 / ToF** | 主动光 + 相机 | 深度图(Kinect、iPhone Face ID) |
| **SfM(Structure from Motion)** | 多视角图 | 点云 + 相机位姿 |
| **SLAM** | 视频流 + (IMU) | 实时位姿 + 地图 |
| **NeRF / 3D Gaussian Splatting** | 多视角图 | 可微分三维表达 |

## 相机模型

针孔模型:

```text
[u]   [fx 0 cx]   [X/Z]
[v] = [0 fy cy] · [Y/Z]
[1]   [0  0  1]   [ 1 ]
```

`(fx, fy, cx, cy)` 是内参,可以**用棋盘格标定**得到。

```rust
use opencv::calib3d;
let mut camera_matrix = Mat::default();
let mut dist_coeffs   = Mat::default();
let mut rvecs = Vector::<Mat>::new();
let mut tvecs = Vector::<Mat>::new();
calib3d::calibrate_camera_def(
    &object_points, &image_points, board_size,
    &mut camera_matrix, &mut dist_coeffs, &mut rvecs, &mut tvecs)?;
```

## 双目立体匹配

```rust
use opencv::calib3d::StereoBM;
let mut stereo = StereoBM::create(64, 9)?;  // num_disparities, block_size
let mut disp = Mat::default();
stereo.compute(&left_gray, &right_gray, &mut disp)?;
// 视差 -> 深度: Z = f * baseline / disparity
```

更精的用 SGBM 或深度学习的 PSMNet / RAFT-Stereo。

## SLAM 入门

视觉 SLAM(VSLAM)的经典开源:

- **ORB-SLAM3** (C++):特征点法,工程参考
- **VINS-Mono / VINS-Fusion**:视觉+IMU
- **OpenVSLAM / Stella-VSLAM**

Rust 生态尚在发展:

- `defmac/visual-odometry-rs`
- 自己造轮子时基础组件:`nalgebra`(线代)、`g2o-rs` 或 `cust`(GPU)
- 大多数项目仍是"C++ SLAM 后端 + Rust 业务壳"

## SLAM 流水线骨架

```text
帧 → 特征提取 → 特征匹配/光流 → 位姿估计(PnP / 5-point) →
  关键帧判定 → 局部地图 → 闭环检测(BoW) → 全局优化(BA)
```

## 点云处理

`las`(激光点云)、`pcl-rs`(社区版,功能较少)、自己用 `nalgebra` + KD-Tree(`kiddo` crate)。

## NeRF / 3DGS

新一代三维重建。Rust 生态:

- `gsplat-rs`(社区实现的 3D Gaussian Splatting)
- 训练仍以 Python 为主,Rust 用于实时渲染端

## 工业应用

- **机器人抓取**:RGB-D 相机 + 点云分割 + 抓取姿态估计
- **AGV/AMR 定位**:视觉 SLAM
- **AR 测量**:手机端 ARKit/ARCore + Rust 业务层
- **逆向工程**:零件三维重建出 CAD
