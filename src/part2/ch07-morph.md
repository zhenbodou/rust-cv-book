# 第 7 章 形态学操作

形态学(Morphology)处理的是**二值图**,核心思想是用一个"结构元素"去探测图像形状。看似简单,工业里几乎每个 pipeline 都用得到。

## 四个基本操作

| 操作 | 直觉 | 用途 |
|------|------|------|
| **腐蚀(Erode)** | 边界向内收缩 | 去毛刺、断开粘连 |
| **膨胀(Dilate)** | 边界向外扩张 | 填小洞、连断口 |
| **开运算(Open)** = 先腐蚀再膨胀 | 去除细小噪点 | 噪声清理 |
| **闭运算(Close)** = 先膨胀再腐蚀 | 填小孔、连接 | 边缘连接、字符黏合 |

## Rust 调用

```rust
use imageproc::morphology::{erode, dilate, open, close};
use imageproc::distance_transform::Norm;

let er = erode(&bin, Norm::LInf, 2);   // 半径 2 的方形结构元
let di = dilate(&bin, Norm::LInf, 2);
let op = open(&bin, Norm::LInf, 2);
let cl = close(&bin, Norm::LInf, 2);
```

`Norm::LInf` 即切比雪夫距离 → 方形;`Norm::L1` → 菱形。

## 顶帽 / 底帽

- **Top-hat** = `original - open(original)`:提取比背景亮的小亮点
- **Black-hat** = `close(original) - original`:提取比背景暗的小暗点

工业里检测**亮污点 / 暗划痕**的标准武器。

```rust
pub fn top_hat(bin: &GrayImage, r: u8) -> GrayImage {
    let opened = imageproc::morphology::open(bin, Norm::LInf, r);
    image_diff(bin, &opened)
}
fn image_diff(a: &GrayImage, b: &GrayImage) -> GrayImage {
    let (w, h) = a.dimensions();
    let mut out = GrayImage::new(w, h);
    for (x, y, p) in a.enumerate_pixels() {
        let v = (p.0[0] as i16 - b.get_pixel(x, y).0[0] as i16).max(0) as u8;
        out.put_pixel(x, y, image::Luma([v]));
    }
    out
}
```

## 应用流水线模板

工业二值图清理:

```rust
pub fn clean_mask(bin: &GrayImage) -> GrayImage {
    // 1. open 去掉孤立噪点
    let m1 = imageproc::morphology::open(bin, Norm::LInf, 1);
    // 2. close 把目标内部小洞填上
    imageproc::morphology::close(&m1, Norm::LInf, 2)
}
```

## 注意事项

- 结构元半径越大,效果越激进,要根据像素尺寸调
- 多次小半径 ≠ 一次大半径(数学上一致,但效率/边缘效应不同)
- 形态学是 O(N·k²),可分离/积分图实现能加速
