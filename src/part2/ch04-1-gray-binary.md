# 4.1 灰度化与二值化

## 先讲个故事

你拍了一张白纸黑字的合同照片,想做"扫描 App" 那种**清爽的黑白文档输出**。需要两步:

1. **灰度化**:彩图 → 黑白照(还有 256 级灰)
2. **二值化**:黑白照 → 纯黑纯白(只剩 0 和 255 两种)

听起来很傻——但这两步一弄不好,扫出来的合同要么字断了,要么背景乌漆嘛黑。这一节我们把它们搞清楚。

> 💡 这一节末尾你会写出一个**3 种二值化方法对比**的小程序,跑完就知道为什么手机扫描 App 的"黑白模式"非用自适应阈值不可。

## 第 1 步:灰度化

### 为什么 G 通道权重最大?

最常用的灰度化公式:

```text
Y = 0.299·R + 0.587·G + 0.114·B          (BT.601 标准, OpenCV/PIL 默认)
Y = 0.2126·R + 0.7152·G + 0.0722·B       (BT.709 标准, HDTV)
```

**白话翻译**:把 R、G、B 三个数按比例加起来当作"亮度"。**G(绿色)权重最大,因为人眼里负责绿光的视锥细胞最多**——同样亮度的纯绿,你会觉得比纯蓝亮 5 倍以上。

> 这两个标准公式数字差一点点,99% 场合用哪个都不影响。`image` crate 内部用的是接近 BT.601 的版本。

### 玩具例子:一个像素的灰度化

假设有个粉色像素 RGB = (255, 100, 150):

```
Y = 0.299·255 + 0.587·100 + 0.114·150
  = 76.2     +  58.7      +  17.1
  = 152.0  → 灰度值 152
```

——所以这个粉色在黑白照里是中等亮度的灰。

### Rust 实操:**手写**一遍灰度化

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

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let img = image::open("assets/photo.jpg")?.to_rgb8();
    rgb_to_gray(&img).save("gray.png")?;
    Ok(())
}
```

> 一行库调用就能干同样的事:`image::imageops::grayscale(&img)`。我们这里手写,是让你**看见**那 3 个权重在干活——以后再听到 BT.601 就不会发懵。

---

## 第 2 步:二值化(Thresholding)

把每个像素和**一个阈值 t** 比较:

```text
out = 255 if 像素 ≥ t else 0
```

听起来弱智,但**怎么选 t** 就是 50 年来的学问。下面给你 3 种,从最笨到最聪明。

### 方法 ①:全局固定阈值——最笨,但快

```rust
use image::{GrayImage, Luma};

pub fn threshold(img: &GrayImage, t: u8) -> GrayImage {
    let (w, h) = img.dimensions();
    let mut out = GrayImage::new(w, h);
    for (x, y, p) in img.enumerate_pixels() {
        let v = if p.0[0] >= t { 255 } else { 0 };
        out.put_pixel(x, y, Luma([v]));
    }
    out
}

// 用法
let bin = threshold(&gray, 128);     // 大于 128 的当白,其他当黑
```

**它在哪好用**:**打光受控的工业产线**(光稳定、背景干净)。
**它在哪烂**:**光照不均**——窗户那一侧的字成功变黑,屋角那一块字直接被划成"全黑背景"。

### 方法 ②:Otsu 自动阈值——直方图双峰场景之友

`imageproc` 自带,核心思想:**让"前景类"和"背景类"组内差小、组间差大**。它扫一遍 256 个候选阈值,选最佳那个。

```rust
use imageproc::contrast::{threshold as ip_threshold, ThresholdType, otsu_level};

let t = otsu_level(&gray);                              // 自动选阈值
println!("Otsu 选了 t = {}", t);
let bin = ip_threshold(&gray, t, ThresholdType::Binary);
```

**它在哪好用**:**直方图明显双峰**——比如黑字白纸、传送带上深色零件配浅色背景。
**它在哪烂**:**纯色 / 单峰**(全是天空)——它会乱选一个阈值给你切两半。

### 方法 ③:自适应阈值——文档扫描必备

每个像素**只看自己附近一小块**(比如周围 15×15 像素),用那一块的局部均值当阈值。这样**光照在不同区域不一样也没关系**。

```rust
use imageproc::contrast::adaptive_threshold;
let bin = adaptive_threshold(&gray, 15);    // 15 = 邻域半径
```

**它在哪好用**:**手机拍合同**——光照从左到右渐变,固定/Otsu 全废,自适应稳。
**它在哪烂**:**完全没字的纯白区域** 会因为局部噪点产生杂点(后面 7 章形态学清掉)。

### 三选一速查

```text
打光受控 + 背景干净       → 固定阈值     (最快)
直方图明显双峰             → Otsu        (最聪明的"自动")
自然光 / 不均匀光照 / 文档 → 自适应阈值  (默认上它)
```

---

## 综合 demo:**同一张图,3 种二值化对比**

```rust
use image::open;
use imageproc::contrast::{threshold as ip_threshold, ThresholdType,
                          otsu_level, adaptive_threshold};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let gray = open("assets/document.jpg")?.to_luma8();
    gray.save("00_gray.png")?;

    // ① 固定阈值 = 128
    ip_threshold(&gray, 128, ThresholdType::Binary)
        .save("01_fixed.png")?;

    // ② Otsu 自动阈值
    let t = otsu_level(&gray);
    println!("Otsu 选了 t = {}", t);
    ip_threshold(&gray, t, ThresholdType::Binary)
        .save("02_otsu.png")?;

    // ③ 自适应阈值,邻域半径 15
    adaptive_threshold(&gray, 15)
        .save("03_adaptive.png")?;

    Ok(())
}
```

把 `assets/document.jpg` 换成**你手机随手拍的一张合同/书页**(故意拍得**光照不均**),跑完肉眼对比 3 张图。**期望**:`01_fixed` 一边能看一边全黑,`02_otsu` 比较平衡但暗角依然糊,`03_adaptive` **从头到尾字都清清楚楚**。

---

## 工业实战提示

- 二值化结果**几乎不可能完美**,后面通常接**形态学开闭运算**(第 7 章)做"擦小斑点 / 补字洞"
- **生产代码绝对不要硬编码阈值**——给个配置文件,产线工人自己调
- Otsu 在纯色 / 低对比度图上**会给离谱阈值**,加个兜底:`if std < 20 { 不做二值化 }`

---

## 练习(带答案)

### 练习 1:玩具图灰度化手算

像素 (50, 200, 30)、(255, 0, 0)、(0, 0, 255) 用 BT.601 公式分别算出灰度值,再用代码验证。

<details>
<summary>👀 点开看答案</summary>

手算:
- (50, 200, 30) → 0.299·50 + 0.587·200 + 0.114·30 = **135**
- (255, 0, 0)(纯红) → 0.299·255 + 0 + 0 = **76**(只有 30% 亮)
- (0, 0, 255)(纯蓝) → 0 + 0 + 0.114·255 = **29**(只有 11%,所以蓝色在黑白照里看起来很暗)

代码:

```rust
fn y(r: u8, g: u8, b: u8) -> u8 {
    (0.299 * r as f32 + 0.587 * g as f32 + 0.114 * b as f32) as u8
}
fn main() {
    println!("{}", y( 50, 200,  30));   // 135
    println!("{}", y(255,   0,   0));   //  76
    println!("{}", y(  0,   0, 255));   //  29
}
```

**这就是为什么蓝色 LOGO 印成黑白名片会变成"几乎看不见的灰块"**——你设计名片时要预留色盲灰度备份。

</details>

### 练习 2:用 Otsu 数硬币

找张白底面散落黑色硬币的图。Otsu → 数白色斑块(暂时用眼睛数)。

<details>
<summary>👀 点开看答案</summary>

```rust
use image::open;
use imageproc::contrast::{threshold as ip_threshold, ThresholdType, otsu_level};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let gray = open("assets/coins.jpg")?.to_luma8();
    let t = otsu_level(&gray);
    let bin = ip_threshold(&gray, t, ThresholdType::Binary);
    bin.save("coins_bin.png")?;
    println!("Otsu t = {}, 现在打开 coins_bin.png 数硬币", t);
    Ok(())
}
```

**期望**:得到清爽黑白图,每枚硬币是一个独立白斑。**第 6.3 节**会教你用"连通域 / 轮廓提取"自动数 → 这个 demo 就升级成了"硬币计数器"。

</details>

### 练习 3:故意做坏 Otsu

对一张**全是天空**的照片跑 Otsu。观察 Otsu 选了什么阈值、二值化结果是什么。

<details>
<summary>👀 点开看答案</summary>

```rust
let gray = image::open("assets/sky_only.jpg")?.to_luma8();
let t = otsu_level(&gray);
println!("Otsu 给纯天空选了 t = {}", t);
// 比如打印出 t = 187
```

**期望**:Otsu 往往选到山峰中间某个看似随机的值,二值化结果是"上半云白下半云黑"——**完全没意义**,因为根本就没"前景背景"两类。

**生产对策**:Otsu 之前加个 `stats(&img).std`(回忆 3.3 节那个统计函数),如果方差太小就**直接跳过 Otsu** 或退化到固定阈值。

</details>

## 下一节

灰度化 + 二值化只是**最简单**的"逐像素 f(x)"——下一节(4.2)我们用稍微复杂的 `f`(线性 + Gamma)来**调亮度和对比度**,把欠曝照片救回来。
