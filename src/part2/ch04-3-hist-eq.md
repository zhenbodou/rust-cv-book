# 4.3 直方图均衡化

## 直觉

如果直方图集中在某一段,图像就缺乏对比度。**均衡化把直方图"摊平"**——让像素更均匀地分布在 [0, 255]。

数学上:用累积分布(CDF)作为映射函数。

```text
T(v) = round( 255 * CDF(v) / N )
```

## Rust 实现

```rust
use image::{GrayImage, Luma};

pub fn hist_equalize(img: &GrayImage) -> GrayImage {
    let (w, h) = img.dimensions();
    let n = (w * h) as f32;

    let mut hist = [0u32; 256];
    for p in img.pixels() { hist[p.0[0] as usize] += 1; }

    let mut cdf = [0u32; 256];
    let mut acc = 0u32;
    for i in 0..256 { acc += hist[i]; cdf[i] = acc; }

    let lut: [u8; 256] = std::array::from_fn(|i| {
        ((cdf[i] as f32 / n) * 255.0).round() as u8
    });

    let mut out = GrayImage::new(w, h);
    for (x, y, p) in img.enumerate_pixels() {
        out.put_pixel(x, y, Luma([lut[p.0[0] as usize]]));
    }
    out
}
```

`imageproc::contrast::equalize_histogram` 是同样的事。

## 缺点:全局均衡可能"过头"

天空亮度被拉到苍白、暗角噪点被放大。

## CLAHE(对比度受限自适应直方图均衡)

把图分成小块(如 8×8),每块独立均衡,再做"对比度限制"避免噪声放大,最后块间双线性插值。**医学影像、低光照监控、内窥镜首选**。

```rust
// imageproc 暂未内置 CLAHE,生产中走 opencv:
use opencv::{imgproc, prelude::*};
let clahe = imgproc::create_clahe(2.0, opencv::core::Size::new(8, 8))?;
let mut out = Mat::default();
clahe.apply(&gray, &mut out)?;
```

## 何时不该用

- 已经曝光良好的图,均衡反而失真
- 彩图直接对 RGB 三通道分别做会**变色**——应转 YUV/Lab,只均衡 Y/L,再转回
