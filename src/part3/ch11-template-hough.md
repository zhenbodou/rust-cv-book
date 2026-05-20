# 第 11 章 模板匹配与 Hough 变换

## 先讲个故事

两个非常工程的需求:

1. **"在一张大图里找小 logo"** —— 你的 App 想检测某张游戏截图里有没有 Steam logo
2. **"在一张图里找直线 / 圆"** —— 自动驾驶的车道线检测、硬币计数、瓶口定位

这两件事用 9-10 章的 ORB 也能做,但**杀鸡用牛刀**——它们各有更轻的专门套路:

| 任务 | 老办法 | 用 ORB 比起来 |
|---|---|---|
| 找 logo / 固定模板 | **模板匹配** | 10 行代码,不需要装 OpenCV 的 features2d |
| 找直线 / 圆 | **Hough 变换** | 直接出几何参数,不用画连线 |

> 💡 这一章学完,你就有了**经典 CV 的全套武器**——Part 3 完结撒花。后面 Part 4 开始进入深度学习的世界,但**这些经典套路至今是工业首选**,因为它们便宜、可解释、不用训练数据。

## 第一部分:模板匹配(Template Matching)

最朴素的"找东西":**拿一个小模板,在大图上一格一格地滑,每个位置算个相似度,选最像的位置**。

```text
大图(haystack):              模板(needle):
■■■■■■■■■■                      ▤▤
■■■▤▤■■■■■  ←  滑窗找         ▤▤
■■■▤▤■■■■■
■■■■■■■■■■
```

### 4 种相似度度量

每个位置怎么"算像不像"?

| 名字 | 公式直觉 | 特点 | 何时用 |
|---|---|---|---|
| **SSD** (Sum of Squared Diff) | `Σ(I − T)²` | 小 = 匹配 | 速度优先 |
| **SAD** (Sum of Abs Diff) | `Σ\|I − T\|` | 抗少量噪声 | 嵌入式 |
| **CC** (Cross-Correlation) | `Σ(I · T)` | 大 = 匹配 | 一般场景 |
| **NCC** (Normalized CC) | 归一化版本 | **抗亮度变化** | **工业首选** ⭐ |

**NCC** 的精髓:**先减去各自均值再算**,所以模板和图整体一起变亮变暗,**它不在乎**——只看"花纹是否一致"。生产里默认上 NCC。

OpenCV 里对应的常量:

| Rust 枚举 | 度量 | 找极值 |
|---|---|---|
| `TM_SQDIFF` | SSD | min |
| `TM_SQDIFF_NORMED` | NCC 的 SSD 版 | min |
| `TM_CCORR` | CC | max |
| `TM_CCORR_NORMED` | NCC | max |
| **`TM_CCOEFF_NORMED`** | 改进 NCC ⭐ | max |

### Rust 实操

```rust
use opencv::{imgproc, prelude::*, core::*, imgcodecs};

fn main() -> opencv::Result<()> {
    let gray = imgcodecs::imread("big.png", imgcodecs::IMREAD_GRAYSCALE)?;
    let templ = imgcodecs::imread("logo.png", imgcodecs::IMREAD_GRAYSCALE)?;

    let mut result = Mat::default();
    imgproc::match_template(
        &gray, &templ, &mut result,
        imgproc::TM_CCOEFF_NORMED,
        &Mat::default(),
    )?;

    // 在响应图里找峰值
    let (mut min_v, mut max_v) = (0f64, 0f64);
    let (mut min_loc, mut max_loc) = (Point::default(), Point::default());
    core::min_max_loc(
        &result,
        Some(&mut min_v), Some(&mut max_v),
        Some(&mut min_loc), Some(&mut max_loc),
        &Mat::default(),
    )?;

    println!("最佳匹配位置 = ({}, {}), 得分 = {:.3}",
             max_loc.x, max_loc.y, max_v);
    Ok(())
}
```

`match_template` 输出一张比大图小一圈的"响应图"——每个像素表示"模板放在这个位置的相似度"。**峰值位置 = 找到的目标的左上角**。

经验阈值:**TM_CCOEFF_NORMED 得分 > 0.8 才算可信**。低于 0.6 一般是"图里其实没有"。

### 模板匹配的死穴

| 问题 | 表现 |
|---|---|
| **目标缩放了** | 模板 100×100,图里目标 80×80 → 死活找不到 |
| **目标旋转了** | 模板正着,图里目标歪 10° → 完蛋 |
| **光照剧变** | 用了 NCC 缓解,但**逆光** / 高光过曝还是崩 |

**对策**:
- 多尺度 + 多角度:**对模板做金字塔 + 几个旋转角,每个都 match 一遍取最大**
- 死活搞不定 → **换 ORB(ch10)**

### 多尺度模板匹配

```rust
use opencv::imgproc::resize as cv_resize;
use opencv::core::Size;

fn multi_scale_match(
    gray: &Mat,
    templ: &Mat,
) -> opencv::Result<(f64, Point, f32)> {
    let mut best = (-1.0_f64, Point::default(), 1.0_f32);
    for &s in &[1.2_f32, 1.1, 1.0, 0.9, 0.8, 0.7] {
        let new_w = (templ.cols() as f32 * s) as i32;
        let new_h = (templ.rows() as f32 * s) as i32;
        if new_w < 10 || new_h < 10 { continue; }
        let mut scaled = Mat::default();
        cv_resize(templ, &mut scaled,
                  Size::new(new_w, new_h), 0.0, 0.0, imgproc::INTER_AREA)?;

        let mut result = Mat::default();
        imgproc::match_template(gray, &scaled, &mut result,
            imgproc::TM_CCOEFF_NORMED, &Mat::default())?;

        let (mut min_v, mut max_v) = (0f64, 0f64);
        let (mut min_loc, mut max_loc) = (Point::default(), Point::default());
        core::min_max_loc(&result,
            Some(&mut min_v), Some(&mut max_v),
            Some(&mut min_loc), Some(&mut max_loc), &Mat::default())?;

        if max_v > best.0 {
            best = (max_v, max_loc, s);
        }
    }
    Ok(best)
}
```

工业里 logo / Mark 点检测的标准 50 行。

### 何时用模板匹配

- ✅ **形态固定的 logo / Mark / 二维码定位框**
- ✅ **光照可控的产线**
- ✅ **PCB Mark 点**(对位用)
- ❌ 用户拍的随手图(各种缩放旋转)→ 用 ORB

---

## 第二部分:Hough 变换(找直线 / 圆 / 任意几何)

### 核心思想:**投票**

直线 Hough 的灵魂一句话:

> **图像空间里的一个像素 = 参数空间里一条曲线;参数空间里峰值 = 图像空间里一条线**。

具体:每条直线可以写成 `ρ = x · cosθ + y · sinθ`(用法向距离 ρ 和角度 θ 表示)。**给定一个边缘像素 (x, y),所有过它的直线对应参数空间里一条正弦曲线**。

**算法**:
1. 准备一个二维"投票箱" `vote[ρ][θ]`
2. 对每个边缘像素 (x, y),给所有 (ρ, θ) 满足 `ρ = x·cosθ + y·sinθ` 的格子 +1
3. 投票箱里**峰值高的格子** = 图里真正存在的直线

```text
图像空间:                参数空间(投票后):
. . . . #                     ╱─────╲
. . . # .                    │ 高峰  │ ← 这个峰对应图像里那条斜线
. . # . .         →           ╲─────╱
. # . . .
# . . . .
```

### Rust(走 OpenCV)

`imageproc` 也有 Hough 直线,但 OpenCV 更稳。

```rust
use opencv::{imgproc, prelude::*, core::*, imgcodecs};
use opencv::core::Vec2f;

fn main() -> opencv::Result<()> {
    let gray = imgcodecs::imread("road.png", imgcodecs::IMREAD_GRAYSCALE)?;
    let mut edges = Mat::default();
    imgproc::canny(&gray, &mut edges, 50.0, 150.0, 3, false)?;

    let mut lines = Vector::<Vec2f>::new();
    imgproc::hough_lines(
        &edges,
        &mut lines,
        1.0,                                 // ρ 分辨率(像素)
        std::f64::consts::PI / 180.0,        // θ 分辨率(1°)
        100,                                  // 投票阈值,越大越严
        0.0, 0.0,                             // (srn, stn) 默认 0
        0.0, std::f64::consts::PI,            // θ 范围
    )?;

    for line in lines.iter() {
        let (rho, theta) = (line[0], line[1]);
        println!("直线: ρ={:.0}, θ={:.2}° ({:.2} rad)",
                 rho, theta.to_degrees(), theta);
    }
    Ok(())
}
```

**注意**:`hough_lines` 输入**必须是边缘图**(Canny 输出),不是原图。

### 概率 Hough:**实战首选**

普通 Hough 返回**整条直线**(无穷长),工程里更想要**线段端点**(知道线开始 / 结束在哪)。**概率 Hough**(`hough_lines_p`)随机采样像素投票,**直接输出线段**:

```rust
let mut segments = Vector::<Vec4i>::new();
imgproc::hough_lines_p(
    &edges, &mut segments,
    1.0,
    std::f64::consts::PI / 180.0,
    50,        // 投票阈值
    30.0,      // 最小线段长度(像素)
    10.0,      // 同一直线上间断 ≤ 10 像素就接上
)?;

for seg in segments.iter() {
    let (x1, y1, x2, y2) = (seg[0], seg[1], seg[2], seg[3]);
    println!("线段: ({},{}) → ({},{})", x1, y1, x2, y2);
}
```

**车道线检测、车牌矫正、文档检测**几乎全用 `hough_lines_p`。

### 圆 Hough

参数变成 `(cx, cy, r)`——**三维投票箱**(贵,所以圆 Hough 通常做不大)。

```rust
use opencv::core::Vec3f;

let mut circles = Vector::<Vec3f>::new();
imgproc::hough_circles(
    &gray,                    // ⚠ 圆 Hough 直接吃灰度图,内部自己算梯度
    &mut circles,
    imgproc::HOUGH_GRADIENT,
    1.0,                       // dp,累加器与图像分辨率比
    30.0,                      // minDist,圆心之间最小距离
    100.0,                     // param1 = Canny 高阈值
    30.0,                      // param2 = 投票阈值
    10, 100,                   // min/max 半径
)?;

for c in circles.iter() {
    println!("圆: 中心 ({:.0}, {:.0}), 半径 {:.0}", c[0], c[1], c[2]);
}
```

### Hough 的典型应用

| 应用 | 用直线 还是 圆 |
|---|---|
| **车道线** | 直线(概率版) |
| **车牌矫正** | 找牌缘 4 条直线 → 算旋转角 |
| **瓶口 / 硬币 / 瞳孔** | 圆 |
| **工业上料盘** | 直线交点定位格子 |
| **铅笔 / 棒形物体** | 概率直线 |

### 现代替代

深度学习时代:
- **LSD(Line Segment Detector)** 2012:更精准的线段(经典非学习)
- **DeepHough / LineNet** 2019+:端到端神经网络直线检测
- 自动驾驶车道线:几乎全换成 **LaneNet / Ultra-Fast-Lane** 之类的 CNN

但**资源受限的嵌入式(MCU)+ 明确几何先验**场景,Hough 依然是最简单可靠的方案。

---

## 练习(带答案)

### 练习 1:**模板匹配找 logo**

截一张游戏截图当大图,从图里**截一小块**当模板(比如某个图标),跑 `match_template` 看能不能找到。

<details>
<summary>👀 点开看答案</summary>

```rust
fn main() -> opencv::Result<()> {
    let gray = imgcodecs::imread("game.png", imgcodecs::IMREAD_GRAYSCALE)?;
    let templ = imgcodecs::imread("icon.png", imgcodecs::IMREAD_GRAYSCALE)?;

    let mut result = Mat::default();
    imgproc::match_template(&gray, &templ, &mut result,
        imgproc::TM_CCOEFF_NORMED, &Mat::default())?;

    let (mut min_v, mut max_v) = (0f64, 0f64);
    let (mut min_loc, mut max_loc) = (Point::default(), Point::default());
    core::min_max_loc(&result,
        Some(&mut min_v), Some(&mut max_v),
        Some(&mut min_loc), Some(&mut max_loc), &Mat::default())?;

    println!("匹配位置 = ({}, {}), 得分 = {:.3}",
             max_loc.x, max_loc.y, max_v);
    // 期望 max_v ≈ 1.0(因为模板就是从大图里截的)
    Ok(())
}
```

**期望**:`max_v ≈ 0.99`,位置就是你截图的那个位置。

**继续玩**:把图整体调亮 30(用 4.2 的 `linear`),再跑——**NCC 仍然能匹配上**(得分稍降到 0.95)。**这就是 NCC 抗亮度的威力**。

</details>

### 练习 2:**车道线检测**

找一张高速公路前视照片,跑 Canny + `hough_lines_p`,画出找到的直线。

<details>
<summary>👀 点开看答案</summary>

```rust
use opencv::{imgproc, prelude::*, core::*, imgcodecs};
use opencv::core::Vec4i;

fn main() -> opencv::Result<()> {
    let bgr = imgcodecs::imread("road.jpg", imgcodecs::IMREAD_COLOR)?;
    let mut gray = Mat::default();
    imgproc::cvt_color(&bgr, &mut gray, imgproc::COLOR_BGR2GRAY, 0)?;

    let mut edges = Mat::default();
    imgproc::canny(&gray, &mut edges, 50.0, 150.0, 3, false)?;

    let mut segs = Vector::<Vec4i>::new();
    imgproc::hough_lines_p(&edges, &mut segs,
        1.0, std::f64::consts::PI / 180.0,
        80, 60.0, 10.0)?;
    println!("找到 {} 条线段", segs.len());

    let mut canvas = bgr.clone();
    for s in segs.iter() {
        imgproc::line(
            &mut canvas,
            Point::new(s[0], s[1]),
            Point::new(s[2], s[3]),
            Scalar::new(0.0, 255.0, 0.0, 0.0),
            2, imgproc::LINE_AA, 0,
        )?;
    }
    imgcodecs::imwrite("lanes.jpg", &canvas, &Vector::new())?;
    Ok(())
}
```

**期望**:`lanes.jpg` 里**车道线被绿线标出**——同时也会有树枝、栏杆、车窗的边被标出。**生产里要加 ROI(只看下半屏)+ 角度筛选(车道线在透视下接近垂直)** 才能干净——这一步留作扩展。

</details>

### 练习 3:**硬币计数**

练习 4.1 / 6.3 那张硬币图,跑 `hough_circles`。

<details>
<summary>👀 点开看答案</summary>

```rust
fn main() -> opencv::Result<()> {
    let mut gray = imgcodecs::imread("coins.jpg", imgcodecs::IMREAD_GRAYSCALE)?;

    // 先模糊一下(圆 Hough 内部 Canny 会很敏感)
    let blurred = {
        let mut out = Mat::default();
        imgproc::gaussian_blur(&gray, &mut out,
            Size::new(5, 5), 1.5, 0.0, BORDER_DEFAULT)?;
        out
    };

    let mut circles = Vector::<Vec3f>::new();
    imgproc::hough_circles(
        &blurred, &mut circles, imgproc::HOUGH_GRADIENT,
        1.0,        // dp
        30.0,       // minDist(避免重叠检测)
        100.0,      // Canny 高阈值
        30.0,       // 投票阈值
        15, 80,     // 半径范围(根据图调)
    )?;
    println!("数到 {} 枚硬币", circles.len());
    for c in circles.iter() {
        println!("  中心 ({:.0},{:.0})  半径 {:.0}",
                 c[0], c[1], c[2]);
    }
    Ok(())
}
```

**期望**:打印的硬币数和你眼睛数的一致(可能 ±1,粘连硬币偶尔会被算成一个大圆或漏)。

**调参经验**:
- 数得太多 → minDist 调大,投票阈值调大
- 数得太少 → 投票阈值调小,半径范围检查对不对

**对比 6.3**:6.3 用"找轮廓 + 面积筛"数硬币,这里用"圆 Hough"——**两种思路各有适用**:轮廓法适合任意形状的物体,Hough 适合**几何形状已知**(圆 / 直线)且**对粘连相对鲁棒**。

</details>

---

## 🎉 Part 3 完结撒花

恭喜你读完 Part 3。你现在拥有了**经典 CV 工程师的完整技能树**:

| 章 | 能力 |
|---|---|
| **9** | 找特征点(Harris / FAST),给点起指纹(SIFT / ORB) |
| **10** | 两张图之间认出同一点(BF + Ratio + RANSAC),做全景拼接 |
| **11** | 模板匹配找固定 logo,Hough 找直线 / 圆 |

**到这里为止,你已经能独立完成的实战项目**:

- 📑 **扫描 App**(6.3 + 8.2)
- 🪙 **硬币 / 颗粒计数**(4.1 + 6.3 / 11)
- 🛣️ **车道线检测**(6.2 + 11)
- 📸 **全景拼接**(9 + 10)
- 🔍 **logo 检测 / Mark 点对位**(11 模板)
- 🚙 **基础 SLAM 前端**(10 的 ORB 匹配 + RANSAC)

**这些是 2010 年之前 CV 圈 80% 的工作内容,且至今仍是工业首选**。

> 💡 接下来 Part 4 进入**深度学习**——同样的任务(检测、分割、识别)被神经网络以"训数据 → 出模型"的全新方式做。**但你这一段经典基础不会浪费**:Part 4 每个深度学习方法都建立在你已学的概念上(卷积、特征点、滤波、变换),且**深度学习不是替代,是补充**——经典方法在小数据 / 无 GPU / 高可解释性场景永远活着。
>
> **休息一下再开始 Part 4。你已经走完了 CV 学习曲线最陡的一段。**
