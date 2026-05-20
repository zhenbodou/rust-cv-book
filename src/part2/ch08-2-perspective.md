# 8.2 透视变换与文档矫正

仿射保持平行性,透视(Perspective / Homography)不保持——它能模拟"摄像头不正对平面"的拍摄。

## 单应矩阵 H

`H` 是 3×3 矩阵,8 个自由度。需要 **4 对对应点**就能解出来。

```text
[ x' ]      [ h11 h12 h13 ]   [ x ]
[ y' ]  ~   [ h21 h22 h23 ] · [ y ]
[ w' ]      [ h31 h32 h33 ]   [ 1 ]

实际坐标: x_out = x' / w', y_out = y' / w'
```

## Rust 计算 H 并应用

```rust
use imageproc::geometric_transformations::{warp, Interpolation, Projection};

// 输入 4 个角点(在原图中),输出 4 个目标角点
let from = [(50.0, 30.0), (600.0, 80.0), (620.0, 470.0), (40.0, 420.0)];
let to   = [(0.0, 0.0), (640.0, 0.0), (640.0, 480.0), (0.0, 480.0)];

let proj = Projection::from_control_points(from, to)
    .expect("4 点共线了");

let warped = warp(&img, &proj.invert(),  // warp 反向映射,所以 invert
                  Interpolation::Bilinear, image::Rgb([0, 0, 0]));
```

`from_control_points` 内部解线性方程组得到 H。

## 文档矫正完整流程

输入一张拍歪的 A4 文档照片,输出"端正"的扫描件。

```rust
use image::{GrayImage, RgbImage};
use imageproc::{
    contours::find_contours, edges::canny, filter::gaussian_blur_f32,
    geometric_transformations::{warp, Interpolation, Projection},
};

pub fn rectify_document(rgb: &RgbImage) -> anyhow::Result<RgbImage> {
    // 1. 灰度 + 模糊 + 边缘
    let gray: GrayImage = image::imageops::grayscale(rgb);
    let blur = gaussian_blur_f32(&gray, 1.5);
    let edges = canny(&blur, 60.0, 180.0);

    // 2. 找最大轮廓
    let contours = find_contours::<u32>(&edges);
    let big = contours.into_iter()
        .max_by_key(|c| c.points.len())
        .ok_or_else(|| anyhow::anyhow!("no contour"))?;

    // 3. DP 简化到 4 个顶点
    let pts: Vec<(f32, f32)> = big.points.iter()
        .map(|p| (p.x as f32, p.y as f32)).collect();
    let mut eps = 5.0f32;
    let mut quad = pts.clone();
    while quad.len() > 4 && eps < 100.0 {
        quad = crate::ch06::dp_simplify(&pts, eps);
        eps += 5.0;
    }
    if quad.len() != 4 { anyhow::bail!("not a quadrilateral"); }

    // 4. 排序顶点(左上、右上、右下、左下)
    let quad = order_quad(&quad);

    // 5. 计算目标尺寸,做透视变换
    let (w, h) = target_size(&quad);
    let to = [(0.0, 0.0), (w, 0.0), (w, h), (0.0, h)];
    let proj = Projection::from_control_points(quad, to).unwrap();
    Ok(warp(rgb, &proj.invert(),
            Interpolation::Bilinear, image::Rgb([0, 0, 0])))
}

fn order_quad(pts: &[(f32, f32)]) -> [(f32, f32); 4] {
    // 按 x+y 找左上和右下,按 y-x 找右上和左下
    let mut s: Vec<_> = pts.iter().copied().collect();
    let tl = *s.iter().min_by(|a, b| (a.0 + a.1).partial_cmp(&(b.0 + b.1)).unwrap()).unwrap();
    let br = *s.iter().max_by(|a, b| (a.0 + a.1).partial_cmp(&(b.0 + b.1)).unwrap()).unwrap();
    let tr = *s.iter().min_by(|a, b| (a.1 - a.0).partial_cmp(&(b.1 - b.0)).unwrap()).unwrap();
    let bl = *s.iter().max_by(|a, b| (a.1 - a.0).partial_cmp(&(b.1 - b.0)).unwrap()).unwrap();
    [tl, tr, br, bl]
}

fn target_size(quad: &[(f32, f32); 4]) -> (f32, f32) {
    let d = |a: (f32, f32), b: (f32, f32)| ((a.0 - b.0).powi(2) + (a.1 - b.1).powi(2)).sqrt();
    let w = d(quad[0], quad[1]).max(d(quad[3], quad[2]));
    let h = d(quad[0], quad[3]).max(d(quad[1], quad[2]));
    (w, h)
}
```

这就是手机扫描 App 的核心算法。

## 应用举例

- 名片识别 / 票据识别预处理
- 车牌矫正(VLPR 流程关键步骤)
- AR 对齐(把虚拟物体贴到平面)
- 工业上料盘的位置矫正
