# 9.1 Harris 角点

## 什么是角点

- 平坦区域:窗口往任何方向移动,变化都很小
- 边缘:沿边缘方向移动变化小,垂直方向大
- **角点**:任意方向移动变化都大

Harris (1988) 的思路:用窗口内梯度的"自相关矩阵"刻画这种性质。

```text
M = Σ w(x,y) · | Ix²   IxIy |
                | IxIy  Iy²  |

R = det(M) - k * trace(M)²,  k ≈ 0.04~0.06
```

- R 大且为正 → 角点
- R 大且为负 → 边缘
- R 小 → 平坦

## Rust 调用

```rust
use imageproc::corners::{corners_fast9, Corner};   // FAST 替代品

// imageproc 没直接给 Harris,但 FAST 更快、效果接近
let corners: Vec<Corner> = corners_fast9(&gray, 30); // threshold
```

如果一定要用 Harris,走 opencv:

```rust
use opencv::{imgproc, prelude::*, core::*};
let mut harris = Mat::default();
imgproc::corner_harris(&gray, &mut harris, 3, 3, 0.04, BORDER_DEFAULT)?;
```

## 手写 Harris 核心

```rust
use image::GrayImage;
use imageproc::gradients::{horizontal_sobel, vertical_sobel};
use imageproc::filter::gaussian_blur_f32;

pub fn harris_response(img: &GrayImage, k: f32) -> Vec<Vec<f32>> {
    let (w, h) = (img.width() as usize, img.height() as usize);
    let gx = horizontal_sobel(img);
    let gy = vertical_sobel(img);

    // Ixx, Iyy, Ixy
    let mut ixx = GrayImage::new(w as u32, h as u32);
    let mut iyy = GrayImage::new(w as u32, h as u32);
    let mut ixy = GrayImage::new(w as u32, h as u32);
    for y in 0..h as u32 {
        for x in 0..w as u32 {
            let dx = gx.get_pixel(x, y).0[0] as f32 / 4.0;
            let dy = gy.get_pixel(x, y).0[0] as f32 / 4.0;
            ixx.put_pixel(x, y, image::Luma([(dx * dx).min(255.0) as u8]));
            iyy.put_pixel(x, y, image::Luma([(dy * dy).min(255.0) as u8]));
            ixy.put_pixel(x, y, image::Luma([((dx * dy).abs()).min(255.0) as u8]));
        }
    }
    let ixx = gaussian_blur_f32(&ixx, 1.5);
    let iyy = gaussian_blur_f32(&iyy, 1.5);
    let ixy = gaussian_blur_f32(&ixy, 1.5);

    let mut r = vec![vec![0f32; w]; h];
    for y in 0..h {
        for x in 0..w {
            let a = ixx.get_pixel(x as u32, y as u32).0[0] as f32;
            let b = iyy.get_pixel(x as u32, y as u32).0[0] as f32;
            let c = ixy.get_pixel(x as u32, y as u32).0[0] as f32;
            let det = a * b - c * c;
            let tr = a + b;
            r[y][x] = det - k * tr * tr;
        }
    }
    r
}
```

后面做非极大值抑制 + 阈值,就能得到角点列表。

## 用处

- 早期视觉里程计、图像匹配的基础
- 工业上对**金属、纹理稀少**物体定位
- 在棋盘格相机标定里抽角点(虽然 `findChessboardCorners` 内部更复杂)

现代工程更常用 FAST(快得多)+ ORB(描述子)的组合,见 9.2。
