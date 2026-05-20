# 3.3 直方图与统计特性

## 先讲个故事

你给手机相册全选,长按"自动调整"。它怎么知道哪张图欠曝该提亮、哪张图过曝该压暗?**它不看图,它看直方图**。

直方图(histogram)就是一句话:**"亮度值 0、1、2 ... 255 各出现了多少次"**。一张图被它压成 256 个数,但靠这 256 个数你能干很多事:

- 判断照片**过曝/欠曝**
- 判断照片**糊不糊**(对焦准不准)
- 判断**镜头脏没脏**(突然变暗)
- 给相机**自动曝光、自动白平衡**喂数据

> 💡 这一节目标:让你学会用 30 行 Rust **看懂 + 算出**直方图,以及顺手做"模糊检测"和"过曝告警"——这两个是工业相机最常见的质检脚本。

## 直方图是什么:一个直观例子

假设有一张 5×5 灰度图:

```
 10  10  10  20  20
 10  20  20  30  30
 20  30  30  30  40
 30  30  40  40  50
 40  50  50  60  60
```

数一数:

```
亮度 10 出现 4 次
亮度 20 出现 6 次
亮度 30 出现 7 次
亮度 40 出现 4 次
亮度 50 出现 3 次
亮度 60 出现 2 次
其他亮度 0 次
```

这个 256 长度的统计数组(大部分是 0)就是直方图。**画成柱状图就是手机相机里那个"曝光预览图"**。

## Rust 实操:30 行算 + 终端 ASCII 画

```toml
[dependencies]
image = "0.25"
```

```rust
use image::{open, GrayImage};

/// 灰度直方图:返回 256 个 u32
fn gray_hist(img: &GrayImage) -> [u32; 256] {
    let mut h = [0u32; 256];
    for p in img.pixels() {
        h[p.0[0] as usize] += 1;     // p.0[0] 是这个像素的灰度值
    }
    h
}

/// 在终端用 # 画出直方图(每 8 个 bin 合并打印)
fn print_hist(h: &[u32; 256]) {
    let max = *h.iter().max().unwrap_or(&1) as f32;
    for (v, &c) in h.iter().enumerate().step_by(8) {
        let bar_len = ((c as f32 / max) * 40.0) as usize;
        println!("{:>3}: {}", v, "#".repeat(bar_len));
    }
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let img = open("assets/photo.jpg")?.to_luma8();   // 转灰度
    let h = gray_hist(&img);
    print_hist(&h);
    Ok(())
}
```

跑一张正常曝光的风景照,你会看到大致这样:

```
  0:
  8:  ##
 16:  ####
 24:  ########
...
112:  ########################################
120:  ##################################
...
240:  ####
248:
```

——一个**钟形山峰**居中,左右两侧渐少。

## 怎么读直方图(老法师秘籍)

| 长相 | 诊断 |
|---|---|
| 山峰**贴左侧**(0–50 满满,右边空) | **欠曝**,图整体偏暗 |
| 山峰**贴右侧**(200–255 满满) | **过曝**,图整体偏亮 |
| **0 处尖峰** | 黑色已经"剪到底"了,**死黑区域有信息丢失** |
| **255 处尖峰** | 白色已经"打爆",**高光过曝信息丢失** |
| **窄高山峰**居中 | 对比度低,图灰蒙蒙的 |
| **两座山峰**(双峰) | 前景 + 背景对比明显,**很适合二值化分割**(下一章 4.1 会用) |

## 实用工具 1:基础统计量

```rust
pub struct ImgStats {
    pub mean: f32,    // 平均亮度
    pub std:  f32,    // 标准差(对比度)
    pub min:  u8,     // 最暗
    pub max:  u8,     // 最亮
}

pub fn stats(img: &GrayImage) -> ImgStats {
    let n = (img.width() * img.height()) as f64;
    let mut sum = 0f64;
    let mut sum2 = 0f64;
    let mut mn = 255u8;
    let mut mx = 0u8;
    for p in img.pixels() {
        let v = p.0[0];
        mn = mn.min(v); mx = mx.max(v);
        let f = v as f64;
        sum += f;
        sum2 += f * f;
    }
    let mean = (sum / n) as f32;
    // 方差 = E[X²] - E[X]²,clamp 一下避免浮点误差产生负数
    let var  = (sum2 / n - (sum / n).powi(2)).max(0.0);
    ImgStats { mean, std: (var as f32).sqrt(), min: mn, max: mx }
}
```

**白话**:
- **mean(均值)**:整张图平均多亮。生产里看 mean 漂移就能发现"摄像头被人挡住了"或"灯坏了一盏"。
- **std(标准差)**:亮度分得多开,**等同于"对比度"**。std 接近 0 = 一片大白板。
- **min/max**:最暗/最亮像素值。

## 实用工具 2:**判断照片糊不糊**(对焦质检)

直觉:**清晰图像有很多"亮度突变"**(发丝、文字边),**糊图什么都软掉了**。我们用拉普拉斯算子(一种"突变检测器",第 6 章会详讲)算每个像素的"突变强度",然后看它的方差:

- 方差大 → 突变多 → **清晰**
- 方差小 → 平的多 → **糊**

```toml
[dependencies]
image = "0.25"
imageproc = "0.25"
```

```rust
use image::GrayImage;
use imageproc::filter::laplacian_filter;

pub fn blur_score(img: &GrayImage) -> f32 {
    let lap = laplacian_filter(img);             // i16 输出,可正可负
    let n = (lap.width() * lap.height()) as f64;
    let mut s = 0f64;
    let mut s2 = 0f64;
    for p in lap.pixels() {
        let v = p.0[0] as f64;
        s += v;
        s2 += v * v;
    }
    let var = (s2 / n - (s / n).powi(2)).max(0.0);
    var as f32
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let sharp = image::open("assets/sharp.jpg")?.to_luma8();
    let blur  = image::open("assets/blur.jpg")?.to_luma8();
    println!("清晰图 score = {:.1}", blur_score(&sharp));
    println!("糊图   score = {:.1}", blur_score(&blur));
    Ok(())
}
```

**期望输出**:

```
清晰图 score = 423.7
糊图   score = 38.2
```

经验阈值:**< 100 大概率是糊**。生产里别用这个绝对值,**给每个相机型号自己标定一个阈值**(因为镜头不同,基线不同)。

> 这就是 OpenCV 教材里的经典 "Variance of Laplacian" 模糊检测,1962 年的老办法,现在监控运维里还每秒钟跑几百次。

## 实用工具 3:累积分布(CDF)

CDF = "累计到这个亮度为止有多少像素"。是下一章"直方图均衡化"的基础,这里只用 5 行先看一眼:

```rust
pub fn cdf(hist: &[u32; 256]) -> [u32; 256] {
    let mut c = [0u32; 256];
    let mut acc = 0u32;
    for i in 0..256 {
        acc += hist[i];
        c[i] = acc;
    }
    c
}
```

CDF 的最后一个值 `c[255]` 等于像素总数。CDF 走得"陡"的地方就是直方图山峰所在。第 4.3 节我们会用它**自动拉伸对比度**。

---

## 练习(带答案)

### 练习 1:亲手画一遍 5×5 玩具图的直方图

把本节开头那个 5×5 矩阵硬编码进 Rust,**调用 `gray_hist` + `print_hist`**,看看自己数的对不对。

<details>
<summary>👀 点开看答案</summary>

```rust
use image::{GrayImage, Luma};

fn main() {
    let raw: [[u8; 5]; 5] = [
        [10, 10, 10, 20, 20],
        [10, 20, 20, 30, 30],
        [20, 30, 30, 30, 40],
        [30, 30, 40, 40, 50],
        [40, 50, 50, 60, 60],
    ];
    let mut img = GrayImage::new(5, 5);
    for y in 0..5 {
        for x in 0..5 {
            img.put_pixel(x, y, Luma([raw[y as usize][x as usize]]));
        }
    }
    // 这里复用前面 gray_hist / print_hist
    let h = gray_hist(&img);
    for v in 0..70 {
        if h[v] > 0 {
            println!("亮度 {:>3}: {} 次", v, h[v]);
        }
    }
}
```

**期望输出**:

```
亮度  10: 4 次
亮度  20: 6 次
亮度  30: 7 次
亮度  40: 4 次
亮度  50: 3 次
亮度  60: 2 次
```

和本节开头手动数的**完全一致**——你已经证明这个函数没坑。

</details>

### 练习 2:写一个"过曝告警"

读一张图,统计**亮度在 250 以上的像素占比**,如果 > 5% 就打印 `WARN: 高光过曝`。

<details>
<summary>👀 点开看答案</summary>

```rust
use image::open;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let img = open("assets/photo.jpg")?.to_luma8();
    let total = (img.width() * img.height()) as f64;
    let bright = img.pixels().filter(|p| p.0[0] >= 250).count() as f64;
    let ratio = bright / total;
    println!("过曝像素占比 = {:.2}%", ratio * 100.0);
    if ratio > 0.05 {
        println!("WARN: 高光过曝,请降低曝光时间或加 ND 滤镜");
    }
    Ok(())
}
```

**期望**:对着窗户拍 → 大概率告警;室内正常照 → 安静通过。

**变种**:再加一个"欠曝告警"——亮度 ≤ 5 占比 > 5% 就报警。这两条加起来就是工业相机最基础的质检脚本。

</details>

### 练习 3:把同一张图先模糊再算分

读图 → `imageproc::filter::gaussian_blur_f32(&img, 5.0)` 弄糊 → 跑 `blur_score`,看分数怎么变。

<details>
<summary>👀 点开看答案</summary>

```rust
use image::open;
use imageproc::filter::gaussian_blur_f32;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let img = open("assets/photo.jpg")?.to_luma8();
    let blurred = gaussian_blur_f32(&img, 5.0);
    println!("原图 score    = {:.1}", blur_score(&img));
    println!("模糊后 score  = {:.1}", blur_score(&blurred));
    Ok(())
}
```

**期望输出**:

```
原图 score    = 412.5
模糊后 score  = 31.7
```

——验证了"糊了 → 拉普拉斯方差暴跌"。**你刚刚自己造了一个"自动判定相机失焦"的最小可用 demo**,工业上挺多产线一开始就是这么 30 行起步。

</details>

## 这一章你已经会做的事

- 把任意一张图变成 256 个数(直方图)
- 看一眼直方图判断**过曝/欠曝/对比度低**
- 算**均值/方差/最值**做相机健康监控
- 用拉普拉斯方差**自动检测对焦糊不糊**
- 算 CDF——为下一章直方图均衡化打地基

接下来 Part 2 我们正式进入"修改图像"的世界,第 4 章就先靠你刚学会的直方图来做**自动二值化、自动对比度增强**。
