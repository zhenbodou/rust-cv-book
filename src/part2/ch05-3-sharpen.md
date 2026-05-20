# 5.3 锐化与边缘增强

锐化的本质:**把高频成分加回来**。

## Unsharp Masking(USM,反讽地叫"反锐化掩模")

最经典锐化方法,Photoshop 的"USM 锐化"就是它:

```text
sharp = original + amount * (original - blurred)
```

直觉:`original - blurred` 是高频(细节),把它加权再叠回去。

```rust
use image::{GrayImage, Luma};
use imageproc::filter::gaussian_blur_f32;

pub fn unsharp(img: &GrayImage, sigma: f32, amount: f32) -> GrayImage {
    let blurred = gaussian_blur_f32(img, sigma);
    let (w, h) = img.dimensions();
    let mut out = GrayImage::new(w, h);
    for (x, y, p) in img.enumerate_pixels() {
        let o = p.0[0] as f32;
        let b = blurred.get_pixel(x, y).0[0] as f32;
        let v = (o + amount * (o - b)).clamp(0.0, 255.0) as u8;
        out.put_pixel(x, y, Luma([v]));
    }
    out
}
```

参数经验值:`sigma=1.0~2.0`, `amount=0.5~1.5`。过头会出"光晕"伪影。

## 拉普拉斯锐化

直接用拉普拉斯算子检测高频:

```text
kernel:  0 -1  0
        -1  5 -1
         0 -1  0
```

```rust
use imageproc::filter::filter3x3;
let k: [i32; 9] = [0, -1, 0, -1, 5, -1, 0, -1, 0];
let sharp = filter3x3::<_, i16, u8>(&gray, &k);
```

效果比 USM 更激进,适合**已经模糊的扫描件、低分辨率图**。

## 锐化的工业用途

- **OCR 预处理**:文字边缘锐化能显著提升识别率
- **缺陷检测**:把微小划痕的对比度提上来
- **超分前处理**:CNN 超分前的 USM 能稳定提升 PSNR

## 警告

锐化是**双刃剑**,会同时放大噪声。生产 pipeline 里:**先去噪 → 再锐化**,顺序反了等于自杀。

```rust
pub fn enhance(img: &GrayImage) -> GrayImage {
    let denoised = imageproc::filter::median_filter(img, 1, 1);
    unsharp(&denoised, 1.2, 0.8)
}
```
