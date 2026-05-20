# 3.1 像素、通道与颜色空间

## 先讲个故事

你拍了张红苹果。打开 PS 想"把所有红色都换成绿色"——你怎么告诉电脑"什么叫红色"?

你可能会说"R 通道值大的就是红色"。**错了**。一个亮粉色像素 R=255、G=180、B=180,R 也很大——但它不是"红"是"粉"。一个暗红 R=80、G=10、B=10,R 没多大——但它**是红**。

问题出在:**RGB 不是给"颜色"设计的,是给"显示器三种灯泡"设计的**。要做颜色相关的任务,得换一个"以颜色为本位"的坐标系——这就是这一节要讲的 **HSV / Lab** 等"颜色空间"。

> 💡 这一节的目标:让你看完之后,**碰到"找红色物体""自动调白平衡""相机出来是 YUV"这类问题不再发懵**——知道该换哪个色彩空间,以及怎么用 Rust 转。

## 像素到底是什么:就一堆数字

回忆一下 ch01-1 那个 3×3 灰度矩阵。彩图无非是**每个格子里塞 3 个数**(R/G/B)而不是 1 个:

```text
3x4 RGB 图,在内存里(行优先,逐像素 RGB 紧挨着):

[R G B][R G B][R G B][R G B]    <- 第 0 行 (y=0)
[R G B][R G B][R G B][R G B]    <- 第 1 行 (y=1)
[R G B][R G B][R G B][R G B]    <- 第 2 行 (y=2)

总字节数 = 高 × 宽 × 通道 = 3 × 4 × 3 = 36
```

记忆点:**`[H, W, C]`** —— 高、宽、通道。这个排序后面深度学习还会反复出现(到时候会变成 `[N, C, H, W]`,N 是 batch)。

像素值常见类型:

| 类型 | 范围 | 用在哪 |
|---|---|---|
| `u8` | 0–255 | 99% 的 jpg/png 普通图 |
| `u16` | 0–65535 | 医学影像、工业相机 |
| `f32` | 任意 | 深度图(米数)、HDR、神经网络张量 |

## 通道:1 / 3 / 4 各是什么意思

| 通道数 | 含义 | 生活里的例子 |
|---|---|---|
| **1** | 灰度,只有亮度 | 黑白照片、超声/CT 切片 |
| **3** | RGB / BGR / HSV / YUV 等 | 普通彩照 |
| **4** | RGB**A**(A=alpha 透明度) | PNG 图标、抠图素材 |
| **4** | RGB + Depth | 微软 Kinect、iPhone 原深感相机 |

> ⚠️ **新手第一坑:RGB 还是 BGR?**
> - `image` crate / PIL / PyTorch / ONNX 模型 → **RGB**
> - **OpenCV** → **BGR**(这是 90 年代历史遗留)
>
> 把 BGR 当成 RGB 喂给模型,**红蓝互换**,蓝衣服识别成红衣服,而且**不会报错**。这是工业里 debug 一整天才发现的经典 bug。

---

## 颜色空间:同一个颜色的 4 种"坐标系"

把"颜色"想成空间里的一个点。**RGB 是一种坐标系,HSV 是另一种,Lab 又是另一种**——同一个点,坐标不一样,但能互相换算。换坐标系是为了让"我关心的事"变好做。

### 1️⃣ RGB:显示器原生

红绿蓝三盏灯泡各点多亮。**显示器能直接吃**,但不适合判断"颜色"。

### 2️⃣ HSV:**做颜色筛选首选**

- **H (Hue) 色相**:0~360°,**就是色环上的角度**
  - 0° / 360° = 红, 60° = 黄, 120° = 绿, 180° = 青, 240° = 蓝, 300° = 紫
- **S (Saturation) 饱和度**:0~1,**颜色多"浓"**
  - S=0 是灰色,S=1 是最艳的纯色
- **V (Value) 明度**:0~1,**亮度**

直觉:HSV 把"什么颜色"(H)、"多浓"(S)、"多亮"(V)拆成 3 个独立的旋钮——**调谁不影响别人**。判断"是不是红色",只看 H 在不在红色那一段就够了,不用管它多亮多浓。

> 工业里"找出图里所有红色物体"几乎全用 HSV,**比神经网络便宜 1000 倍**。

### 3️⃣ YUV / YCbCr:**视频编码用**

- **Y** = 亮度,**U/V (= Cb/Cr)** = 颜色偏移

为什么有它?**人眼对亮度敏感、对颜色不敏感**。视频压缩(H.264/H.265)就利用这点——Y 留全分辨率,U/V 砍一半甚至 1/4(就是大名鼎鼎的 YUV420),**眼睛几乎看不出差**,文件却小一半。

摄像头硬件直出常常就是 YUV,你拿到后才转 RGB。

### 4️⃣ Lab:**最接近人眼感受**

- **L** 亮度,**a** 红↔绿轴,**b** 蓝↔黄轴

最大特点:Lab 里**两点的欧氏距离 ≈ 人眼感觉的"色差"**。印刷厂判断"印出来和样品差多少"用 Lab,你做"两张图颜色像不像"的相似度比较也常用 Lab。

### 选哪个?决策树

```text
你想干什么
├── 显示给人看 ──────────→ RGB
├── 找特定颜色 / 抠红色 ──→ HSV       ★ 本节实战用它
├── 视频编解码 ──────────→ YUV
└── 算"颜色相似度" ──────→ Lab
```

---

## Rust 实操 1:取一个像素,RGB 转 HSV

`Cargo.toml`:

```toml
[dependencies]
image = "0.25"
```

`src/main.rs`:

```rust
use image::open;

/// RGB(每个 0~255)→ HSV(H: 0~360°, S: 0~1, V: 0~1)
fn rgb_to_hsv(r: u8, g: u8, b: u8) -> (f32, f32, f32) {
    // 先归一化到 0~1,数学上更舒服
    let (r, g, b) = (r as f32 / 255.0, g as f32 / 255.0, b as f32 / 255.0);
    let max = r.max(g).max(b);                    // V 就是 max
    let min = r.min(g).min(b);
    let d = max - min;                            // "颜色浓度"

    // H = 用 max 是哪个通道,决定我们落在色环哪一段
    let h = if d == 0.0 {
        0.0                                       // 灰色,H 没意义,赋 0
    } else if max == r {
        60.0 * (((g - b) / d) % 6.0)
    } else if max == g {
        60.0 * ((b - r) / d + 2.0)
    } else {
        60.0 * ((r - g) / d + 4.0)
    };

    let s = if max == 0.0 { 0.0 } else { d / max };
    let h = if h < 0.0 { h + 360.0 } else { h };  // 折回 0~360
    (h, s, max)
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let img = open("assets/lena.png")?.to_rgb8();
    let p = img.get_pixel(100, 100);              // 取第 (100,100) 像素
    let (r, g, b) = (p.0[0], p.0[1], p.0[2]);
    let (h, s, v) = rgb_to_hsv(r, g, b);
    println!("RGB({:3},{:3},{:3})  →  H={:5.1}°  S={:.2}  V={:.2}",
             r, g, b, h, s, v);
    Ok(())
}
```

**白话翻译那段公式**:`max - min` 是这个像素"最亮通道和最暗通道差多远"——差越大,颜色越浓(S 越高);具体在色环哪个位置(H),由"哪个通道最亮"决定:R 最亮 → 红色那一段,G 最亮 → 绿色那一段,B 最亮 → 蓝色那一段。

> 这个函数 `imageproc` 没封装,我们自己写——一是简单,二是"看清楚每一行在干啥"对你的色彩感比直接调库强。

## Rust 实操 2:**找出图里所有红色物体**(HSV 经典套路)

需求:你给一张图,我返回一张同样大小的"红色 mask"——红色区域是白(255),其他全黑(0)。

```rust
use image::{GrayImage, Luma, RgbImage};

fn red_mask(rgb: &RgbImage) -> GrayImage {
    let (w, h) = rgb.dimensions();
    let mut mask = GrayImage::new(w, h);
    for (x, y, p) in rgb.enumerate_pixels() {
        let (hue, s, v) = rgb_to_hsv(p.0[0], p.0[1], p.0[2]);
        // 红色色相横跨 0°/360°(色环首尾相接),所以分两段
        // 同时要求 S>0.4 排除"灰红/粉"、V>0.3 排除"暗到看不见"
        let is_red = (hue < 15.0 || hue > 345.0) && s > 0.4 && v > 0.3;
        mask.put_pixel(x, y, Luma([if is_red { 255 } else { 0 }]));
    }
    mask
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let img = image::open("assets/photo.jpg")?.to_rgb8();
    let mask = red_mask(&img);
    mask.save("red_mask.png")?;
    Ok(())
}

# 把上面那个 rgb_to_hsv 函数也复制进来
```

跑完打开 `red_mask.png`:**原图所有红色物体变成白色斑块,其余全黑**。这就是工业里"颜色 ROI 定位"的最常见前处理——比如找传送带上的红色塑料瓶,先 HSV 筛色,再用第 6 章的轮廓提取数个数。

---

## 练习(带答案)

### 练习 1:取整张图的"平均颜色"

写个程序,读一张照片,打印它平均的 R/G/B 值。海边夕阳和雨天森林,平均色应该差很多。

<details>
<summary>👀 点开看答案</summary>

```rust
use image::open;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let img = open("assets/photo.jpg")?.to_rgb8();
    let n = (img.width() as u64) * (img.height() as u64);
    let (mut sr, mut sg, mut sb) = (0u64, 0u64, 0u64);
    for p in img.pixels() {
        sr += p.0[0] as u64;
        sg += p.0[1] as u64;
        sb += p.0[2] as u64;
    }
    println!("平均 RGB = ({}, {}, {})", sr / n, sg / n, sb / n);
    Ok(())
}
```

**期望输出**:对夕阳照片大概 R 最高;雨天森林 G 最高、整体偏暗。**这就是最简单的"图像分析"——不学神经网络也能干**。

</details>

### 练习 2:把红色物体替换成绿色

在 `red_mask` 基础上,**直接修改原图**:被认定为红的像素,把它的 H 平移 +120°(红 → 绿),再转回 RGB。

<details>
<summary>👀 点开看答案</summary>

需要一个 `hsv_to_rgb` 反向函数:

```rust
fn hsv_to_rgb(h: f32, s: f32, v: f32) -> (u8, u8, u8) {
    let c = v * s;
    let h6 = (h / 60.0).rem_euclid(6.0);
    let x = c * (1.0 - (h6 % 2.0 - 1.0).abs());
    let (r1, g1, b1) = match h6 as i32 {
        0 => (c, x, 0.0),
        1 => (x, c, 0.0),
        2 => (0.0, c, x),
        3 => (0.0, x, c),
        4 => (x, 0.0, c),
        _ => (c, 0.0, x),
    };
    let m = v - c;
    let to_u8 = |v: f32| ((v + m) * 255.0).clamp(0.0, 255.0) as u8;
    (to_u8(r1), to_u8(g1), to_u8(b1))
}

use image::{Rgb, RgbImage};
fn red_to_green(rgb: &mut RgbImage) {
    for p in rgb.pixels_mut() {
        let (h, s, v) = rgb_to_hsv(p.0[0], p.0[1], p.0[2]);
        let is_red = (h < 15.0 || h > 345.0) && s > 0.4 && v > 0.3;
        if is_red {
            // H 平移 120°,模 360
            let new_h = (h + 120.0) % 360.0;
            let (r, g, b) = hsv_to_rgb(new_h, s, v);
            *p = Rgb([r, g, b]);
        }
    }
}
```

**期望输出**:红苹果变绿苹果,但**苹果的明暗、阴影、高光都保留**——因为我们只动了 H,S 和 V 没碰。这就是 HSV 解耦的威力,RGB 直接搞会把阴影也染绿。

</details>

### 练习 3:验证 BGR/RGB 坑

**故意**把 R 和 B 通道交换后存盘,看图变什么样。

<details>
<summary>👀 点开看答案</summary>

```rust
use image::{Rgb, RgbImage};

fn swap_rb(rgb: &mut RgbImage) {
    for p in rgb.pixels_mut() {
        let r = p.0[0];
        p.0[0] = p.0[2];
        p.0[2] = r;
    }
}
```

**期望输出**:夕阳变蓝、海变红、人脸发青。这就是你**把 OpenCV 读出来的 BGR 当成 RGB 直接喂给 PyTorch 模型时**模型看到的画面——它当然识别错。

**生产对策**:每次跨 crate 传图,**首行写注释**说明通道顺序。`opencv` ↔ `image` 互转时显式 swap。

</details>

## 下一节

下一节(3.2)讲**怎么把这些像素安全地存进文件、怎么读出来不出错**——包括 JPEG / PNG / WebP 该用哪个,以及"反复存 JPEG 会越来越糊"的实验。
