# 第 10 章 特征匹配与图像拼接

有了关键点和描述子,我们可以让计算机"在两张图里找到同一个东西"。

## 描述子匹配

二进制描述子(ORB)用**汉明距离**,浮点描述子(SIFT)用 L2。

```rust
use opencv::{features2d::*, core::*, prelude::*};

let matcher = BFMatcher::create(NORM_HAMMING, false)?;
let mut matches = Vector::<DMatch>::new();
matcher.train_match(&desc1, &desc2, &mut matches, &Mat::default())?;
```

## Lowe's Ratio Test

直接 NN 匹配假阳性多。Lowe 的经典技巧:对每个点找 K=2 个最近邻,只保留 `d1 / d2 < 0.75`:

```rust
let mut knn = Vector::<Vector<DMatch>>::new();
matcher.knn_train_match(&desc1, &desc2, &mut knn, 2, &Mat::default(), false)?;

let mut good = Vec::new();
for m in knn.iter() {
    if m.len() >= 2 {
        let (a, b) = (m.get(0)?, m.get(1)?);
        if a.distance < 0.75 * b.distance { good.push(a); }
    }
}
```

## RANSAC 剔除误匹配

即使 ratio test 过滤过,仍有错配。RANSAC(随机一致性采样)反复:

1. 随机抽 4 对匹配
2. 解出单应矩阵 H
3. 看其他匹配中"符合 H"的数量(inliers)
4. 取 inliers 最多的 H

```rust
use opencv::calib3d;
let mut mask = Mat::default();
let h = calib3d::find_homography(
    &pts1_mat, &pts2_mat,
    calib3d::RANSAC, 3.0, &mut mask, 2000, 0.995)?;
```

## 图像拼接(Panorama)

把 2 张以上图像拼成一张全景图。

```rust
use opencv::stitching;
let mut stitcher = stitching::Stitcher::create(stitching::Stitcher_Mode::PANORAMA)?;
let mut imgs = Vector::<Mat>::new();
imgs.push(img1); imgs.push(img2); imgs.push(img3);
let mut pano = Mat::default();
let status = stitcher.stitch(&imgs, &mut pano)?;
opencv::imgcodecs::imwrite("pano.jpg", &pano, &Vector::new())?;
```

内部步骤:特征匹配 → H 估计 → 多波段融合 → 曝光补偿 → 接缝优化。

## 工业用途

- **大幅面扫描**:工业相机视场小,拼接得到大图
- **航拍测绘**:无人机飞一片地后正射拼图
- **AR**:从拍到的多张图重建场景
- **缺陷复检**:把零件多角度图拼成"全景表面图"
