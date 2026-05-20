# 3.1 像素、通道与颜色空间

## 一张图在内存里就是一个数组

最常见的彩图,在内存中是一个三维数组:`[H, W, C]`,即 高×宽×通道。

```rust
// 一个 3x4 的 RGB 图,在内存里(行优先,interleaved):
// R G B  R G B  R G B  R G B    <- 第 0 行
// R G B  R G B  R G B  R G B    <- 第 1 行
// R G B  R G B  R G B  R G B    <- 第 2 行
// 总字节数 = 3 * 4 * 3 = 36
```

像素值通常用 `u8`(0~255),也可能是 `u16`、`f32`(深度图、HDR)。

## 通道(Channel)

| 通道数 | 含义 | 例子 |
|--------|------|------|
| 1 | 灰度 | 黑白照片 |
| 3 | RGB / BGR / HSV | 普通彩图 |
| 4 | RGBA / RGB+depth | 带透明度,RGB-D 相机 |

> **坑提醒**:OpenCV 默认是 **BGR**,而 `image` crate、PIL、PyTorch、ONNX 模型一般是 **RGB**。混了顺序,模型推理结果会全错(蓝衣服识成红衣服),且不会报错。

## 颜色空间

不同任务用不同空间:

### RGB

最直观,显示器原生。但**不利于"颜色"的判断**——红色橙色相邻像素差很大。

### HSV / HSL

- **H** Hue 色相(0~360°,红=0/360,绿=120,蓝=240)
- **S** Saturation 饱和度
- **V** Value 明度

适合做**颜色分割**(比如"找出图里所有红色物体")。

### YUV / YCbCr

- **Y** 亮度
- **U/V** 或 **Cb/Cr** 色度

视频编码(H.264、H.265)的内部空间。摄像头出图很多直接是 YUV420。

### Lab

- **L** 亮度
- **a** 红-绿
- **b** 蓝-黄

接近人眼感知,色差测量、印刷业常用。

## Rust 实操:RGB ↔ HSV

```rust
use image::{open, Rgb};

fn rgb_to_hsv(r: u8, g: u8, b: u8) -> (f32, f32, f32) {
    let (r, g, b) = (r as f32 / 255.0, g as f32 / 255.0, b as f32 / 255.0);
    let max = r.max(g).max(b);
    let min = r.min(g).min(b);
    let d = max - min;
    let h = if d == 0.0 {
        0.0
    } else if max == r {
        60.0 * (((g - b) / d) % 6.0)
    } else if max == g {
        60.0 * ((b - r) / d + 2.0)
    } else {
        60.0 * ((r - g) / d + 4.0)
    };
    let s = if max == 0.0 { 0.0 } else { d / max };
    (if h < 0.0 { h + 360.0 } else { h }, s, max)
}

fn main() -> anyhow::Result<()> {
    let img = open("assets/lena.png")?.to_rgb8();
    let Rgb([r, g, b]) = *img.get_pixel(100, 100);
    println!("RGB ({},{},{}) -> HSV {:?}", r, g, b, rgb_to_hsv(r, g, b));
    Ok(())
}
```

## 一个非常实用的小例子:用 HSV 抠出"红色物体"

```rust
use image::{GrayImage, Luma, RgbImage};

fn red_mask(rgb: &RgbImage) -> GrayImage {
    let (w, h) = rgb.dimensions();
    let mut mask = GrayImage::new(w, h);
    for (x, y, p) in rgb.enumerate_pixels() {
        let (h_, s, v) = rgb_to_hsv(p.0[0], p.0[1], p.0[2]);
        // 红色横跨 0/360,需要两段
        let is_red = (h_ < 15.0 || h_ > 345.0) && s > 0.4 && v > 0.3;
        mask.put_pixel(x, y, Luma([if is_red { 255 } else { 0 }]));
    }
    mask
}
```

工业里"颜色筛选"常作为第一步快速 ROI 定位,比走神经网络便宜得多。
