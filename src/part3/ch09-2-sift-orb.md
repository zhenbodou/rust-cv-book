# 9.2 SIFT / SURF / ORB 概述

光找到点(Detector)不够,还要给每个点一个**描述子(Descriptor)**——一段固定长度的向量,用来在另一张图里"认出"它。

## SIFT (Lowe, 1999/2004)

- **检测器**:DoG(高斯差分)金字塔多尺度极值
- **描述子**:128 维浮点向量,基于关键点周围的梯度方向直方图
- **不变性**:尺度、旋转、亮度、一定视角

王者级精度,但有专利曾经限制商用(2020 年专利已过期)。

## SURF (2006)

SIFT 的加速版,用积分图 + Hessian 矩阵。**有专利,商用受限**,生产基本绕开。

## ORB (Rublee et al., 2011)

`Oriented FAST + Rotated BRIEF`:

- **检测器**:FAST 角点 + 方向(Intensity Centroid)
- **描述子**:BRIEF 二进制 256 位,可用汉明距离匹配
- **快**:比 SIFT 快 10~100 倍
- **免费**:无专利

工业 SLAM 系统(ORB-SLAM3)的"O"就是它。

## Rust 调用(opencv)

```rust
use opencv::{features2d::*, prelude::*, core::*};

let orb = ORB::create(500, 1.2, 8, 31, 0, 2,
                      ORB_ScoreType::HARRIS_SCORE, 31, 20)?;
let mut kps = Vector::<KeyPoint>::new();
let mut desc = Mat::default();
orb.detect_and_compute(&gray, &Mat::default(), &mut kps, &mut desc, false)?;

println!("found {} keypoints, desc shape = {:?}",
         kps.len(), desc.size()?);
```

## 选择决策

| 场景 | 推荐 |
|------|------|
| 学术 / 高精度匹配 | SIFT |
| 实时 / 嵌入式 / SLAM | **ORB** |
| 深度学习已可行 | SuperPoint + SuperGlue / LightGlue(后面章节) |

## 现代趋势

经典手工特征在低纹理、强光照变化、季节变化场景下不稳。**学习型特征**(SuperPoint、R2D2、DISK)正在取代它们。在第四部分我们会演示 SuperPoint + LightGlue 的 ONNX 部署。
