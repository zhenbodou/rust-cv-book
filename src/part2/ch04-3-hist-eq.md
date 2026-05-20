# 4.3 直方图均衡化

## 先讲个故事

医院给你拍了张胸片,**整张图是一片中等灰**——医生说"对比度不够,看不清肺纹理,得重拍"。但**重拍要再吃一次 X 光**。

有没有办法**软件**把这张图的对比度自动拉好?

——有,叫**直方图均衡化(Histogram Equalization)**。它不需要你像 4.2 节那样手调 α、β、γ,而是**让算法自己看直方图,自动决定怎么映射**。这是 CV 里第一个让你感觉"哇,自动"的算法。

> 💡 这一节我们用**8 个像素的玩具例子手算一遍**直方图均衡化,你会看到它把"挤在中间的灰"摊开成"覆盖整个 0–255",对比度立刻就上来了。

## 直觉:把直方图"摊平"

回忆 3.3 节:直方图就是"每个亮度出现多少次"。一张**对比度低**的图,直方图长这样:

```
山峰挤在 [80, 180] 之间,两边几乎没东西
↓ 想要的效果
山峰均匀分布在 [0, 255]
```

均衡化干的就是:**找一个映射 T**,把原来 80 的像素送到 0 附近,180 的像素送到 255 附近,中间的均匀分散。

**关键技巧**:用 **CDF(累积分布函数)** 当映射。

## 数学公式 + 白话翻译

```text
T(v) = round( 255 · CDF(v) / N )
```

- `v`:原像素值(0–255)
- `CDF(v)`:**累计到 v 为止有多少像素**(3.3 节我们已经会算了)
- `N`:总像素数

**白话翻译**:对每个亮度 v,看"图里 ≤ v 的像素占了百分之多少",就把它映射到 0–255 上对应那个百分位的位置。

举例:
- 中位数(50% 的像素 ≤ 它) → 映射到 128(0–255 的中间)
- 90 百分位 → 映射到 230

听不懂?我们用 8 个像素手算一遍。

## 手算:**8 个像素**的直方图均衡化

假设你有一张 8 像素的"图",像素值依次是:

```
[ 50, 60, 70, 80, 80, 90, 100, 130 ]
```

**步骤 1**:数直方图(只列出现过的)。

| v | 50 | 60 | 70 | 80 | 90 | 100 | 130 |
|---|---|---|---|---|---|---|---|
| 次数 | 1 | 1 | 1 | 2 | 1 | 1 | 1 |

**步骤 2**:CDF(累加)。

| v | 50 | 60 | 70 | 80 | 90 | 100 | 130 |
|---|---|---|---|---|---|---|---|
| CDF | 1 | 2 | 3 | 5 | 6 | 7 | 8 |

**步骤 3**:套公式 `T(v) = round(255 · CDF(v) / 8)`。

| v | 50 | 60 | 70 | 80 | 90 | 100 | 130 |
|---|---|---|---|---|---|---|---|
| T(v) | 32 | 64 | 96 | **159** | 191 | 223 | 255 |

**结果图**:`[32, 64, 96, 159, 159, 191, 223, 255]`

对比一下:**原图占的范围 [50, 130],映射后占 [32, 255]**——不仅范围拉宽到几乎满,**值的分布也更均匀**(8 个值几乎等距分布在 0–255 上)。

> 这就是均衡化在做的事:**重新分配亮度,让每一档亮度的像素数尽量相等**。

## Rust 实现(就 30 行)

```rust
use image::{GrayImage, Luma};

pub fn hist_equalize(img: &GrayImage) -> GrayImage {
    let (w, h) = img.dimensions();
    let n = (w * h) as f32;

    // ① 直方图
    let mut hist = [0u32; 256];
    for p in img.pixels() {
        hist[p.0[0] as usize] += 1;
    }

    // ② CDF
    let mut cdf = [0u32; 256];
    let mut acc = 0u32;
    for i in 0..256 {
        acc += hist[i];
        cdf[i] = acc;
    }

    // ③ 套公式建 LUT(还是回到 4.2 那个 LUT 套路)
    let lut: [u8; 256] = std::array::from_fn(|i| {
        ((cdf[i] as f32 / n) * 255.0).round() as u8
    });

    // ④ 应用 LUT
    let mut out = GrayImage::new(w, h);
    for (x, y, p) in img.enumerate_pixels() {
        out.put_pixel(x, y, Luma([lut[p.0[0] as usize]]));
    }
    out
}
```

或者直接用 `imageproc` 的封装:

```rust
use imageproc::contrast::equalize_histogram;
let out = equalize_histogram(&gray);
```

跑在一张灰蒙蒙的图上——**整张图突然变"通透"**,X 光的肺纹理、模糊照片里的字、傍晚阴影里的人,全都跳出来了。

## 它的缺点(以及怎么救)

均衡化是**全局算法**——它把"全图的"直方图摊平。坏处:

| 问题 | 表现 |
|---|---|
| **过头** | 天空被拉成苍白,云的细节反而消失 |
| **放大噪点** | 暗角里本来不明显的相机噪声被一起拉亮 |
| **丢质感** | 漂亮的傍晚渐变可能变成生硬色块 |

### 救星:**CLAHE(对比度受限自适应直方图均衡化)**

思路三步:
1. **分块**:把图切成 8×8 个小块,每块独立做均衡化(局部对比度更准)
2. **限幅**:某个亮度 bin 太高的"剪掉",防止噪点被无限放大
3. **插值**:块和块之间用双线性插值平滑过渡

**医学影像、低光监控、内窥镜首选**——这就是为什么医院 PACS 系统的影像看起来"自然又清楚"。

`imageproc` 暂时没有 CLAHE,生产里走 OpenCV(Part 3 ch10 我们会装):

```rust
// 等到 Part 3 装好 opencv crate 后再跑
// use opencv::{imgproc, prelude::*, core::Size};
// let clahe = imgproc::create_clahe(2.0, Size::new(8, 8))?;  // 限幅 2.0
// let mut out = opencv::core::Mat::default();
// clahe.apply(&gray_mat, &mut out)?;
```

## 何时不该用均衡化

- **图本来曝光就好** —— 别瞎动它,会把一张漂亮的图毁了
- **彩图直接对 RGB 三通道分别做** —— **会变色**(每个通道独立映射,色相全乱)
  - 正确做法:**转 YUV 或 Lab → 只对 Y / L 通道做 → 转回 RGB**,这样只动亮度不动颜色

---

## 练习(带答案)

### 练习 1:把手算结果写成代码,验证那 8 个值

把 `[50, 60, 70, 80, 80, 90, 100, 130]` 这 8 个像素硬编码成 8×1 灰度图,跑均衡化,**确认输出和手算的 `[32, 64, 96, 159, 159, 191, 223, 255]` 一致**。

<details>
<summary>👀 点开看答案</summary>

```rust
use image::{GrayImage, Luma};

fn main() {
    let raw = [50u8, 60, 70, 80, 80, 90, 100, 130];
    let mut img = GrayImage::new(8, 1);
    for (i, &v) in raw.iter().enumerate() {
        img.put_pixel(i as u32, 0, Luma([v]));
    }
    let out = hist_equalize(&img);
    let result: Vec<u8> = (0..8).map(|i| out.get_pixel(i, 0).0[0]).collect();
    println!("{:?}", result);
}
```

**期望输出**:`[32, 64, 96, 159, 159, 191, 223, 255]` —— 和手算一字不差。

> 这就是 CV 学习的甜蜜时刻:**手算和代码对上**,你就完整地"懂"了这个算法。

</details>

### 练习 2:救一张灰蒙蒙的雾天照

找一张大雾天 / 阴天 / 内窥镜风格的图,跑 `hist_equalize` 看效果。

<details>
<summary>👀 点开看答案</summary>

```rust
fn main() -> Result<(), Box<dyn std::error::Error>> {
    let gray = image::open("assets/foggy.jpg")?.to_luma8();
    gray.save("00_origin.png")?;
    hist_equalize(&gray).save("01_eq.png")?;
    Ok(())
}
```

**期望**:雾里的建筑轮廓、人影一下子清楚了。**但**:如果原图天空是大片均匀灰,均衡化后会出现明显**色块/阶梯**——这就是"过头"的副作用。

</details>

### 练习 3:**彩图均衡化的正确姿势**

需求:对一张彩图做均衡化,**只增强对比度,不改颜色**。

<details>
<summary>👀 点开看答案</summary>

错误做法(三个通道分别均衡):

```rust
// ❌ 别这样,色相会乱
for c in 0..3 {
    let chan: GrayImage = ...;     // 取出第 c 通道
    let eq = hist_equalize(&chan);
    // 写回……
}
```

正确做法(转 YUV → 只均衡 Y → 转回):

```rust
use image::{Rgb, RgbImage};

// 复用 3.1 节那两个 rgb_to_hsv / hsv_to_rgb,
// 这里用更标准的 YUV(BT.601):
fn rgb_to_y(r: u8, g: u8, b: u8) -> u8 {
    (0.299 * r as f32 + 0.587 * g as f32 + 0.114 * b as f32) as u8
}

fn equalize_color(img: &RgbImage) -> RgbImage {
    let (w, h) = img.dimensions();

    // 1. 抽出 Y 通道
    let mut y_chan = GrayImage::new(w, h);
    for (x, y, p) in img.enumerate_pixels() {
        y_chan.put_pixel(x, y, Luma([rgb_to_y(p.0[0], p.0[1], p.0[2])]));
    }

    // 2. 均衡 Y
    let y_eq = hist_equalize(&y_chan);

    // 3. 用"亮度比例"修原图(简化版,不用真转回 YUV)
    let mut out = RgbImage::new(w, h);
    for (x, y, p) in img.enumerate_pixels() {
        let y_old = y_chan.get_pixel(x, y).0[0] as f32;
        let y_new = y_eq.get_pixel(x, y).0[0] as f32;
        let scale = if y_old < 1.0 { 1.0 } else { y_new / y_old };
        let r = (p.0[0] as f32 * scale).clamp(0.0, 255.0) as u8;
        let g = (p.0[1] as f32 * scale).clamp(0.0, 255.0) as u8;
        let b = (p.0[2] as f32 * scale).clamp(0.0, 255.0) as u8;
        out.put_pixel(x, y, Rgb([r, g, b]));
    }
    out
}
```

**期望**:对比度被拉好,**颜色保持原样**——红衣服还是红,绿草还是绿,只是亮度分布被摊开了。

> 这是工业里"彩图增强"的标准套路:**亮度通道做事,色度通道别动**。

</details>

## Part 1+2 第一阶段总结

到这里,**像素级操作**(只看一个像素的算法)就讲完了。你已经能:

- 把彩图变黑白(灰度化)
- 把黑白变 0/255(三种二值化挑一个)
- 救欠曝/过曝(线性 / Gamma)
- 自动拉对比度(直方图均衡)

下一章(第 5 章)我们进入**邻域操作**——输出像素需要看周围一圈邻居的算法。**卷积、滤波、模糊、锐化**全都在那里。**这是从"图像调色"迈向"图像理解"的关键一步**。
