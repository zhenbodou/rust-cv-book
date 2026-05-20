# 4.1 灰度化与二值化

## 灰度化

把 RGB 三个通道压成一个亮度值。常见公式:

```text
Y = 0.299 R + 0.587 G + 0.114 B   (BT.601, OpenCV/PIL 默认)
Y = 0.2126 R + 0.7152 G + 0.0722 B (BT.709, HDTV)
```

为什么 G 权重最大?**人眼对绿色最敏感**。

```rust
use image::{GrayImage, Luma, RgbImage};

pub fn rgb_to_gray(img: &RgbImage) -> GrayImage {
    let (w, h) = img.dimensions();
    let mut out = GrayImage::new(w, h);
    for (x, y, p) in img.enumerate_pixels() {
        let y_ = (0.299 * p.0[0] as f32
                + 0.587 * p.0[1] as f32
                + 0.114 * p.0[2] as f32) as u8;
        out.put_pixel(x, y, Luma([y_]));
    }
    out
}
```

`image::imageops::grayscale` 已经做了这件事,这里写出来是为了让你"看到"过程。

## 二值化(Thresholding)

把灰度图变成"非黑即白"。

### 全局固定阈值

```rust
pub fn threshold(img: &GrayImage, t: u8) -> GrayImage {
    let (w, h) = img.dimensions();
    let mut out = GrayImage::new(w, h);
    for (x, y, p) in img.enumerate_pixels() {
        let v = if p.0[0] >= t { 255 } else { 0 };
        out.put_pixel(x, y, Luma([v]));
    }
    out
}
```

问题:光照不均时,固定阈值在暗区把前景错分成背景。

### Otsu 自动阈值

最大化前景背景类间方差,自动选最优阈值。`imageproc` 自带:

```rust
use imageproc::contrast::{threshold, ThresholdType, otsu_level};

let t = otsu_level(&gray);
let bin = threshold(&gray, t, ThresholdType::Binary);
println!("otsu chose t = {t}");
```

适合**双峰直方图**(目标和背景对比明显)。

### 自适应阈值(局部阈值)

根据每个像素邻域的均值/中值确定阈值。文档扫描、不均匀光照下必备。

```rust
use imageproc::contrast::adaptive_threshold;
let bin = adaptive_threshold(&gray, 15); // 邻域半径
```

### 三种阈值法对比(直觉)

```text
固定阈值     ─── 光照均匀的工业图(打光受控)
Otsu         ─── 直方图双峰场景
自适应阈值   ─── 自然光、文档、不均匀照明
```

## 工业实战提示

- 二值化结果很难"完美",通常后接**形态学开闭运算**(第 7 章)清理噪点
- **生产代码不要硬编码阈值**:加配置文件 + 可视化界面给现场工程师调
- Otsu 在**纯色/低对比度**场景会给出离谱阈值,要加合理性兜底
