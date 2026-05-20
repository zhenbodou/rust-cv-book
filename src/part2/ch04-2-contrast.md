# 4.2 对比度、亮度与 Gamma 校正

## 线性变换:`g(x) = α·f(x) + β`

- α(>1)拉对比度,(<1)压对比度
- β 加亮度

```rust
use image::{GrayImage, Luma};

pub fn linear(img: &GrayImage, alpha: f32, beta: f32) -> GrayImage {
    let (w, h) = img.dimensions();
    let mut out = GrayImage::new(w, h);
    for (x, y, p) in img.enumerate_pixels() {
        let v = (alpha * p.0[0] as f32 + beta).clamp(0.0, 255.0) as u8;
        out.put_pixel(x, y, Luma([v]));
    }
    out
}
```

## Gamma 校正

人眼对暗部敏感,显示器响应非线性。Gamma 用幂函数纠偏:

```text
out = 255 * (in/255) ^ gamma
```

- gamma > 1 :暗部更暗,亮部不变(压暗)
- gamma < 1 :暗部抬亮(常用,把欠曝照片救回来)

```rust
pub fn gamma(img: &GrayImage, g: f32) -> GrayImage {
    // 预计算 LUT,256 次 powf 比逐像素快几十倍
    let lut: [u8; 256] = std::array::from_fn(|i| {
        ((i as f32 / 255.0).powf(g) * 255.0).round() as u8
    });
    let (w, h) = img.dimensions();
    let mut out = GrayImage::new(w, h);
    for (x, y, p) in img.enumerate_pixels() {
        out.put_pixel(x, y, Luma([lut[p.0[0] as usize]]));
    }
    out
}
```

> **工程提醒**:涉及逐像素的非线性变换,**永远先建 LUT(查表)**。这是工业里 CPU 提速最便宜的招。

## 对比度拉伸(Contrast Stretching)

如果像素只占了 [50, 200] 这个区间,把它线性映射到 [0, 255]:

```rust
pub fn stretch(img: &GrayImage) -> GrayImage {
    let (mn, mx) = img.pixels().fold((255u8, 0u8), |(a, b), p| {
        (a.min(p.0[0]), b.max(p.0[0]))
    });
    let scale = if mx == mn { 1.0 } else { 255.0 / (mx - mn) as f32 };
    let lut: [u8; 256] = std::array::from_fn(|i| {
        if i < mn as usize { 0 }
        else if i > mx as usize { 255 }
        else { ((i as u8 - mn) as f32 * scale) as u8 }
    });
    let (w, h) = img.dimensions();
    let mut out = GrayImage::new(w, h);
    for (x, y, p) in img.enumerate_pixels() {
        out.put_pixel(x, y, Luma([lut[p.0[0] as usize]]));
    }
    out
}
```

工业相机欠曝时,"拉伸 + Gamma" 比直接调亮度效果好得多。
