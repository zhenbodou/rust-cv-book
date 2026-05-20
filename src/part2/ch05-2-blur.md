# 5.2 均值/高斯/中值滤波

三种最常用的去噪滤波,各有适用场景。

## 均值滤波(Box Filter)

kernel 全是 `1/k²`。简单粗暴。

```rust
use imageproc::filter::box_filter;
let blurred = box_filter(&gray, 2, 2);  // 半径 2 -> 5x5
```

缺点:对所有邻居一视同仁,远处像素不该有相同权重 → 边缘糊得厉害。

## 高斯滤波(Gaussian Blur)

kernel 是二维高斯函数:中心权重大,越远越小。

```text
G(x,y) = exp(-(x² + y²) / (2σ²)) / (2πσ²)
```

- σ 控制"模糊程度"
- kernel 大小一般取 `2*ceil(3σ) + 1`

```rust
use imageproc::filter::gaussian_blur_f32;
let blurred = gaussian_blur_f32(&gray, 1.4);   // sigma
```

**最常用滤波,几乎所有需要平滑的场景都先用它**。

## 中值滤波(Median Filter)

把窗口里的像素**排序取中位数**。

```rust
use imageproc::filter::median_filter;
let denoised = median_filter(&gray, 1, 1);  // 半径 1 -> 3x3
```

杀手级特性:**对椒盐噪声(单像素亮/暗点)效果远超高斯**。代价是计算贵。

## 三者对比

| 滤波 | 计算 | 高斯噪声 | 椒盐噪声 | 边缘保护 |
|------|------|---------|---------|---------|
| 均值 | 最快 | 一般 | 差 | 差 |
| 高斯 | 快(可分离) | 好 | 一般 | 一般 |
| 中值 | 慢 | 一般 | **优** | 好 |

## 双边滤波(Bilateral Filter)

加分内容:**保边平滑**——既考虑空间距离,也考虑灰度差。美颜、内窥镜、医学影像爱用。

```rust
// imageproc 0.25+ 暂未稳定,生产中走 opencv:
use opencv::imgproc;
let mut out = Mat::default();
imgproc::bilateral_filter(&gray_mat, &mut out, 9, 75.0, 75.0, opencv::core::BORDER_DEFAULT)?;
```

## 实战:工业图像降噪 pipeline 模板

```rust
pub fn denoise_pipeline(img: &GrayImage) -> GrayImage {
    // 1. 中值除掉脉冲噪声(灰尘、坏点)
    let m = imageproc::filter::median_filter(img, 1, 1);
    // 2. 高斯做整体平滑
    imageproc::filter::gaussian_blur_f32(&m, 1.0)
}
```

> 顺序很重要:**先除离群点,再平滑**。反过来高斯会把噪点抹散,中值就救不回来了。
