# 5.3 锐化与边缘增强

## 先讲个故事

你手机相册有个滑块叫**"清晰度"**——往右拖,图变"硬",每一根头发都清楚;往左拖,图变软。它在干什么?

直觉上"锐化是模糊的反义词",但**电脑实际怎么做**?答案非常神奇:

> **锐化 = 用减法把"细节"抠出来,再反着加回去**。

听起来像绕口令。我们用一行公式说清楚:

```text
锐化图 = 原图 + 系数 × (原图 − 模糊图)
                       ↑
                这一项就是"细节"
```

为什么 `原图 − 模糊图` 是细节?因为**模糊图丢失的就是细节**。被丢掉的部分,反过来就是"细节本身"。把它加权再贴回原图,**细节就被加重了**。

> 💡 这一节末尾你会做一个"先减去模糊得到细节图,再加回去"的实验,**亲眼看到"细节图"长什么样**——一旦看过,你这辈子都忘不了 USM 锐化在干什么。

## 核心公式:Unsharp Masking(USM)

> "Unsharp Masking" 字面是**"反锐化掩模"**——名字源自胶片暗房时代,听上去像反义词,但它确实是 PS / 手机后期 / 工业 OCR 用的**最经典的锐化算法**。

```text
sharp = original + amount × (original − blurred)
```

**白话三步**:
1. 把原图轻微模糊(高斯)
2. 原图 − 模糊图 = **细节图**(高频成分)
3. 原图 + amount × 细节图 = **锐化结果**

参数:
- `sigma`(高斯模糊的 σ):决定"什么尺度算细节"。σ 小 → 抓最细节(发丝);σ 大 → 抓中等结构(轮廓)
- `amount`:加多少回去。0 = 不加(原图);1 = 标准锐化;2 = 过分锐化(出"光晕")

## Rust 实操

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
        // 原图 + amount × (原图 - 模糊)
        let v = (o + amount * (o - b)).clamp(0.0, 255.0) as u8;
        out.put_pixel(x, y, Luma([v]));
    }
    out
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let img = image::open("assets/photo.jpg")?.to_luma8();
    unsharp(&img, 1.5, 1.0).save("sharp.png")?;
    Ok(())
}
```

**经验值**:`sigma = 1.0~2.0`,`amount = 0.5~1.5`。过头出**光晕**(亮边外面又一圈更亮的边),典型的"PS 锐化过分"画面。

## **细节图长什么样?**(本节最重要的可视化)

```rust
use image::{GrayImage, Luma};
use imageproc::filter::gaussian_blur_f32;

fn detail_image(img: &GrayImage, sigma: f32) -> GrayImage {
    let blurred = gaussian_blur_f32(img, sigma);
    let (w, h) = img.dimensions();
    let mut out = GrayImage::new(w, h);
    for (x, y, p) in img.enumerate_pixels() {
        let o = p.0[0] as i32;
        let b = blurred.get_pixel(x, y).0[0] as i32;
        // 差值范围 -255~255,加 128 平移到 0~255 才能看
        let v = (o - b + 128).clamp(0, 255) as u8;
        out.put_pixel(x, y, Luma([v]));
    }
    out
}
```

跑出来的"细节图"长啥样?**整体是平的中等灰**,只在**边缘附近** 出现亮带和暗带——这就是被高斯模糊"抹掉"的高频信息。USM 把它加回原图,边缘就被强化了。

## 拉普拉斯锐化:直接用 kernel 干

不绕弯,直接拿一个"中心 5,四邻 -1"的 kernel(回忆 5.1 节那个 sharpen kernel):

```text
 0 -1  0
-1  5 -1
 0 -1  0
```

为什么这个 kernel 是锐化?**展开**它:

```
out = 5·中心 - (上+下+左+右)
    = 中心 + 4·(中心 - 4邻平均)
       ↑       ↑
      原图    "细节"近似
```

——本质还是"原图 + 细节"。只不过 USM 的"细节"是用高斯算的,这个 kernel 是用"4 邻居均值"近似的(更糙更激进)。

```rust
use imageproc::filter::filter3x3;
let k: [i32; 9] = [0, -1, 0, -1, 5, -1, 0, -1, 0];
let sharp = filter3x3::<_, i16, u8>(&gray, &k);
sharp.save("laplacian_sharp.png")?;
```

**何时用拉普拉斯而非 USM**:
- **已经很糊**的扫描件、低分辨率图——拉普拉斯更激进
- **不想调参**——没有 sigma 选择困难

**何时用 USM**:
- 高质量照片后期——能精细控制 sigma 和 amount
- **大部分情况**

## ⚠️ 最重要的警告:**先去噪 → 再锐化**,反了等于自杀

锐化是**放大高频信息**——但**噪声也是高频**。所以锐化会顺手放大噪点。

```rust
use image::GrayImage;
use imageproc::filter::median_filter;

pub fn enhance(img: &GrayImage) -> GrayImage {
    // ① 先除噪点(中值)
    let denoised = median_filter(img, 1, 1);
    // ② 再锐化
    unsharp(&denoised, 1.2, 0.8)
}
```

**反过来**(先锐化再去噪)的话:
1. 锐化把每个噪点变成"亮 + 暗"的光晕对
2. 去噪此时已经救不回——光晕被认作"边缘"保留
3. 结果:**满图小光晕,看着像油画 / 廉价 HDR**

## 锐化的工业用途

- **OCR 预处理**:文字边缘锐化能让 Tesseract 准确率提升 5–10%
- **缺陷检测**:把微小划痕的对比度提上来,方便后续二值化
- **超分前处理**:CNN 超分(放大 4 倍)前先 USM,稳定提升 PSNR
- **医学影像**:增强血管 / 骨骼边界

---

## 练习(带答案)

### 练习 1:看见"细节图"

跑上面的 `detail_image` 函数,sigma 分别取 1.0、3.0,**对比两张细节图**。

<details>
<summary>👀 点开看答案</summary>

```rust
fn main() -> Result<(), Box<dyn std::error::Error>> {
    let img = image::open("assets/photo.jpg")?.to_luma8();
    detail_image(&img, 1.0).save("detail_s1.png")?;
    detail_image(&img, 3.0).save("detail_s3.png")?;
    Ok(())
}
```

**期望**:
- `detail_s1.png`:中等灰底色,**头发丝、皮肤纹理、织物经纬** 这种最细节的高频清晰可见
- `detail_s3.png`:头发丝看不见了,但**鼻梁轮廓、下巴线**这种中等结构反而清晰——因为 σ=3 的"模糊图"丢了更大尺度的信息,差出来就是这些

**这就是 USM 的 sigma 真正在控制的**:**你想强化"多大尺度"的细节**。OCR 选小 σ(强化字边),美颜选大 σ(强化轮廓不强化毛孔)。

</details>

### 练习 2:故意过分锐化看光晕

跑 `unsharp(&img, 1.5, 3.0)`(amount = 3,远超推荐),保存观察。

<details>
<summary>👀 点开看答案</summary>

**期望**:每条边变成 "亮线 - 黑线" 的对比强对——**亮边外面跟着一圈不自然的"亮光晕",暗边外面跟着一圈"过暗光晕"**。这就是过分 USM 的标志,业内叫"halo artifact(光晕伪影)"。

**生产准则**:`amount > 1.5` 几乎一定出问题。**如果还想更锐,先 stretch 拉对比度**(回忆 4.2),不要继续加 amount。

</details>

### 练习 3:**完整 pipeline:噪点 + 模糊烂图 → 救回来**

故意造一张"既糊又脏"的图(高斯模糊 σ=2,再撒椒盐噪声),然后用"中值 → USM" 救回来,对比原图。

<details>
<summary>👀 点开看答案</summary>

```rust
use image::{GrayImage, Luma};
use imageproc::filter::{gaussian_blur_f32, median_filter};
use rand::{Rng, SeedableRng, rngs::StdRng};

fn add_salt_pepper(img: &mut GrayImage, ratio: f32) {
    let mut rng = StdRng::seed_from_u64(0);
    let n = (img.width() * img.height()) as f32 * ratio;
    for _ in 0..n as u32 {
        let x = rng.gen_range(0..img.width());
        let y = rng.gen_range(0..img.height());
        let v = if rng.gen_bool(0.5) { 0 } else { 255 };
        img.put_pixel(x, y, Luma([v]));
    }
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let orig = image::open("assets/photo.jpg")?.to_luma8();
    orig.save("00_orig.png")?;

    // 故意做坏:先糊再撒
    let mut bad = gaussian_blur_f32(&orig, 2.0);
    add_salt_pepper(&mut bad, 0.04);
    bad.save("01_bad.png")?;

    // 救:先中值,再 USM
    let m = median_filter(&bad, 1, 1);
    let recovered = unsharp(&m, 1.0, 1.2);
    recovered.save("02_recovered.png")?;
    Ok(())
}
```

**期望**:`02_recovered.png` 比 `01_bad.png` 干净很多,**接近(但不可能完全等于)** 原图——丢的信息真没了,锐化只能"提示边在哪"。**这就是 CV 工程师的日常**:能救多少救多少,生产里效果≈80% 已经很满意。

</details>

## 第 5 章总结

到这里,**第 5 章三节**全部讲完。你已经能:

| 操作 | 用什么 |
|---|---|
| 通用模糊 | `gaussian_blur_f32` |
| 杀椒盐 | `median_filter` |
| 救糊图 | `unsharp` |
| 任意自定义滤镜 | `conv3x3` + 你自己的 kernel |

**关键认知升级**:你已经把图像从"调色"(第 4 章)升级到了"邻域处理"(第 5 章)。下一章(第 6 章)用同样的卷积机制干**更聪明的事**:**找物体的边界**,这是 CV 从"修图"迈向"理解"的第一步。
