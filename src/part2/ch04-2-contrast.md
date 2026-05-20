# 4.2 对比度、亮度与 Gamma 校正

## 先讲个故事

你晚上手机拍下面那盘菜——出来一片昏暗,根本看不清是啥。你点了"亮度+",图变亮了,但**白盘子直接变成纯白一片**,菜更看不清了。

为什么?**"提亮"不只一种**。这一节我们讲三种"动亮度"的方式,以及它们各自适合救哪种烂图:

| 操作 | 一句话 | 救什么图 |
|---|---|---|
| **亮度 β** | 整张图加个常数 | 整体偏暗一点点 |
| **对比度 α** | 整张图乘个常数 | 灰蒙蒙、缺反差 |
| **Gamma 校正** | 对每个像素做幂运算 | **只想让暗部变亮,不想让亮部跟着爆** |

> 💡 这一节的精华:学会用 Gamma **救夜里手机拍的图**——它能把阴影里的细节捞出来,同时不让高光过曝。

## 像素级公式总览

逐像素操作的统一形式:

```text
out[x, y] = f( in[x, y] )
```

`f` 是什么?

| 名字 | 公式 | 直觉 |
|---|---|---|
| 加亮度 | `out = in + β` | 整体上下平移 |
| 加对比度 | `out = α · in` | 暗的更暗,亮的更亮(α>1) |
| 线性变换 | `out = α · in + β` | 上面两个合起来 |
| Gamma | `out = 255 · (in/255)^γ` | **非线性**——只动暗部不动亮部 |

最后一定要 `clamp(0, 255)`,不然超出 0–255 范围会溢出。

## 第 1 个工具:线性变换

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

// 把暗图整体提亮 30、对比度 ×1.2
linear(&gray, 1.2, 30.0).save("brighter.png")?;
```

**记忆点**:
- `α=1, β=+30` → **平移**(整体提亮 30)
- `α=1.5, β=0` → **拉伸**(对比度增强 50%)
- `α<1` → 压对比度,`β<0` → 整体压暗

**坑**:`α` 太大会让本来就接近 255 的像素**爆白**;`β` 太大同理。线性变换是个钝刀,救轻症行,救重症不行。

## 第 2 个工具:Gamma 校正(夜景救星)

### 为什么需要 Gamma?

人眼有个特性:**对暗部敏感,对亮部不敏感**。同样亮 50% 的两块灰,你眼里有明显差;但 95% 和 100% 你几乎看不出区别。

显示器/相机为了和这特性匹配,内部存的不是真亮度,而是 `(真亮度)^(1/2.2)`。这就是为什么手机相册偶尔出现莫名色调——Gamma 没匹配好。

### Gamma 在做什么?

公式:`out = 255 · (in/255)^γ`

把它画出来:

```
γ < 1 :  曲线弯向左上     →  暗部被抬亮,亮部几乎不动  ★ 救欠曝
γ = 1 :  对角线直线       →  啥都不变
γ > 1 :  曲线弯向右下     →  亮部被压暗,暗部几乎不动     压过曝
```

**白话翻译**:Gamma 就是一根"非线性的橡皮筋"——你拽一头(暗部),另一头(亮部)几乎不动。这是它和线性变换最大的区别。

### Rust 实现(用查表加速)

```rust
pub fn gamma(img: &GrayImage, g: f32) -> GrayImage {
    // 256 个像素值的输出预先算出来,叫 Look-Up Table (LUT,查找表)
    // 每张图大小可能上百万像素,如果对每个像素都 powf 一次,太慢
    // 算 256 次 powf,然后查表 = 几十倍提速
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

// 救欠曝照片
gamma(&gray, 0.5).save("brighter.png")?;
```

> 🛠️ **工程提醒**:**任何"逐像素的非线性变换",都先建 LUT**。这是工业里 CPU 提速最便宜、最不容易写错的招——下一章高斯模糊、4.3 直方图均衡化都用这个套路。

### 直觉对比:同样把图调亮,β=+50 vs γ=0.5

| 方式 | 暗部(原值 30) | 中部(原值 128) | 亮部(原值 220) |
|---|---|---|---|
| `+50` | 80 | 178 | **255 (爆白)** |
| `γ=0.5` | **87** | **180** | 234 |

——Gamma 漂亮地把暗部抬到 87,但亮部只动了一点,**没爆白**。这就是为什么手机"自动 HDR" 内部用的是 Gamma 类型变换,不是简单加亮度。

## 第 3 个工具:对比度拉伸

如果你的灰度像素**只占了 [50, 200]** 这段,就把这段**线性拉到 [0, 255]** 占满。和 Gamma 不同,这是**线性**地"把东西分得更开"。

```rust
pub fn stretch(img: &GrayImage) -> GrayImage {
    let (mn, mx) = img.pixels().fold((255u8, 0u8), |(a, b), p| {
        (a.min(p.0[0]), b.max(p.0[0]))
    });
    let scale = if mx == mn { 1.0 } else { 255.0 / (mx - mn) as f32 };

    let lut: [u8; 256] = std::array::from_fn(|i| {
        if (i as u8) < mn { 0 }
        else if (i as u8) > mx { 255 }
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

**用例**:工业相机拍灰蒙蒙的金属件,直方图集中在 [80, 180],跑一下 stretch,瑕疵立刻看清。

**实战配方**:**先 stretch 拉开,再 Gamma 抬暗部**——这是低光照监控最常用的"双管齐下"。

---

## 练习(带答案)

### 练习 1:把欠曝照片救回来

找一张**晚上拍的太暗的照片**。分别用 `linear(α=1, β=+60)`、`gamma(γ=0.5)`、`stretch` 各救一次,肉眼对比。

<details>
<summary>👀 点开看答案</summary>

```rust
use image::open;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let gray = open("assets/dark.jpg")?.to_luma8();
    gray.save("00_origin.png")?;
    linear(&gray, 1.0, 60.0).save("01_plus60.png")?;
    gamma (&gray, 0.5     ).save("02_gamma05.png")?;
    stretch(&gray         ).save("03_stretch.png")?;
    Ok(())
}
```

**期望**:
- `01_plus60.png`:整体抬亮,但**原本亮一点的天空 / 灯光直接死白**
- `02_gamma05.png`:暗部被捞起来(脸 / 衣服可见),**亮部几乎不变,没爆白**——最舒服
- `03_stretch.png`:**对比度变好**,但如果原图本身就有 1 个亮点像素,拉伸效果失效

实际生产里夜景增强默认上 Gamma,**不是因为它比另两个高级,而是因为它最不容易把图毁掉**。

</details>

### 练习 2:压过曝(雪景太白)

下次出去玩拍雪景,大概率出来"白茫茫一片连地表细节都没"。用 `gamma(γ=2.0)` 试试压暗。

<details>
<summary>👀 点开看答案</summary>

```rust
gamma(&snowy_gray, 2.0).save("snow_recovered.png")?;
```

**期望**:雪原从死白变成有层次的灰白,你能看到雪的颗粒纹理。**但**:如果连相机感光元件都已经把高光"剪掉"了(直方图 255 处尖峰),Gamma 也救不回——硬件丢的信息软件不可能凭空造出来。

</details>

### 练习 3:对比 LUT 和逐像素 powf 的速度

写两个版本的 Gamma:**带 LUT** 和**每像素 powf**,跑一张 4K 图测耗时。

<details>
<summary>👀 点开看答案</summary>

```rust
use std::time::Instant;

pub fn gamma_slow(img: &GrayImage, g: f32) -> GrayImage {
    let (w, h) = img.dimensions();
    let mut out = GrayImage::new(w, h);
    for (x, y, p) in img.enumerate_pixels() {
        let v = ((p.0[0] as f32 / 255.0).powf(g) * 255.0).round() as u8;
        out.put_pixel(x, y, Luma([v]));
    }
    out
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let img = image::open("assets/big.jpg")?.to_luma8();

    let t = Instant::now();
    let _ = gamma_slow(&img, 0.5);
    println!("无 LUT: {:.2}ms", t.elapsed().as_secs_f32() * 1000.0);

    let t = Instant::now();
    let _ = gamma(&img, 0.5);
    println!("有 LUT: {:.2}ms", t.elapsed().as_secs_f32() * 1000.0);

    Ok(())
}
```

**期望(典型 4K 图)**:

```
无 LUT: 180.4ms
有 LUT:   8.3ms
```

**~20× 提速**,而且代码只多了 4 行。LUT 是 CV 工程师的"无脑加速第一招"。

</details>

## 下一节

线性变换 / Gamma 都需要**人选参数**(α、β、γ)。下一节(4.3)讲的**直方图均衡化**会用上 3.3 的 CDF,**全自动**地把对比度拉好——不再需要人调旋钮。
