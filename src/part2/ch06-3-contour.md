# 6.3 轮廓提取与多边形拟合

## 先讲个故事

你拍了张合同照片,想做"扫描 App"那种**自动找出 4 个角并矫正成方正图**。前面我们学了 Canny 能拿到合同的边——但 Canny 给你的是**一堆白像素**,你怎么知道"哪些像素属于合同的外框、哪些是字、哪些是噪点"?

更关键的:**怎么从那堆白像素里**,找出 4 个角的(x, y)坐标?

这一节就是答案:**轮廓提取**——把"二值图里的白像素群"变成**一组有顺序的坐标点列**,你才能算面积、周长,以及最关键的——**简化成 4 个角点**。

> 💡 这一节学完,你就能写出"自动找文档四个角"的核心代码——配合下一章 8.2 的透视变换,你就实现了一个 100 行的扫描 App。

## 边缘 vs 轮廓:一个坑

新手常混:**边缘(Edge)和轮廓(Contour)不是一回事**。

| | 长啥样 | 数据结构 |
|---|---|---|
| **边缘** | 二值图,一堆白像素 | `GrayImage`(像素阵列) |
| **轮廓** | **有顺序的坐标点列** | `Vec<Point>`(坐标列表) |

```text
边缘图(像素):           轮廓(坐标点列,有顺序):
. . . . . .              [(2,1), (3,1), (4,1), (4,2),
. # # # . .   →           (4,3), (3,3), (2,3), (2,2)]
. # . # . .              ← 沿着白色边界绕一圈
. # # # . .
. . . . . .
```

**为什么要点列?**
- 算**面积**(像素阵列要数白点;点列直接 shoelace 公式)
- 算**周长**(点列依次相加距离)
- 简化成 **4 个顶点**(点列才能跑 Douglas-Peucker)

## Rust 实操:`find_contours`

`imageproc::contours::find_contours` 实现的是 **Suzuki & Abe 1985 算法**——把二值图遍历成一棵"轮廓树"(外轮廓 → 它内部的孔 → 孔里的小岛……)。

```rust
use imageproc::{
    edges::canny,
    filter::gaussian_blur_f32,
    contours::find_contours,
};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let gray = image::open("assets/document.jpg")?.to_luma8();
    let blur = gaussian_blur_f32(&gray, 1.4);
    let edges = canny(&blur, 50.0, 100.0);

    // 注意:find_contours 期望"白色 = 前景, 黑色 = 背景"
    let contours = find_contours::<u32>(&edges);
    println!("找到 {} 个轮廓", contours.len());
    for (i, c) in contours.iter().enumerate().take(10) {
        println!("#{}: 点数={}, parent={:?}", i, c.points.len(), c.parent);
    }
    Ok(())
}
```

每个 `Contour` 里有:
- `points: Vec<Point<u32>>`:**有序坐标点列**
- `parent: Option<usize>`:父轮廓 id(树形)
- `border_type`:外边界 / 孔边界

## 派生指标:形状一眼看出来

有了点列,可以算各种"形状度量",工业质检直接拿这些当判别特征。

```rust
use imageproc::point::Point;

/// Shoelace(鞋带)公式算多边形面积
fn polygon_area(pts: &[Point<u32>]) -> f64 {
    let n = pts.len();
    if n < 3 { return 0.0; }
    let mut s = 0f64;
    for i in 0..n {
        let p = &pts[i];
        let q = &pts[(i + 1) % n];
        s += p.x as f64 * q.y as f64 - q.x as f64 * p.y as f64;
    }
    (s * 0.5).abs()
}

/// 周长 = 相邻点距离之和
fn polygon_perimeter(pts: &[Point<u32>]) -> f64 {
    let n = pts.len();
    let mut p = 0f64;
    for i in 0..n {
        let a = &pts[i];
        let b = &pts[(i + 1) % n];
        let dx = a.x as f64 - b.x as f64;
        let dy = a.y as f64 - b.y as f64;
        p += (dx * dx + dy * dy).sqrt();
    }
    p
}
```

**工业最常用 3 个度量**:

| 指标 | 公式 | 意义 |
|---|---|---|
| **圆度(circularity)** | `4π · Area / Perimeter²` | 越接近 1 越圆;0.95+ = 圆;< 0.6 = 不圆 |
| **长宽比** | bbox 长 / 宽 | 区分"细长零件"和"方形零件" |
| **凸度** | `Area / ConvexHullArea` | 1 = 实心凸物;< 0.8 = 有凹陷或洞 |

应用例:**判断流水线上的零件是螺丝(细长)还是螺母(接近圆)**——一行长宽比就够,根本不用神经网络。

## **多边形拟合**:Douglas-Peucker 算法

轮廓点列动辄几百个点,但你想找的"合同四个角"只需 **4 个**。Douglas-Peucker(DP) 简化算法:

> **保留"远离当前折线"超过 ε 的点,其他全删**。

直觉:沿轮廓走,如果某段几乎是直线,就把中间所有点丢掉,只留两端。**重复递归**。

```text
原始 ─.─.─.─.─.─.─.─.─.─        DP 简化(ε=2px)
      ╲                          ╲
       ╲                           ╲
        .─.─.─.─.─.─.─.─.─.        ─.
                                       \
                                        \
                                         .─.

10 个点  →  4 个点(只剩转折角)
```

```rust
/// Douglas-Peucker 多边形简化
/// pts: 有序点列,eps: 容差(单位像素),返回简化后的点列
pub fn dp_simplify(pts: &[(f32, f32)], eps: f32) -> Vec<(f32, f32)> {
    fn perp_dist(p: (f32, f32), a: (f32, f32), b: (f32, f32)) -> f32 {
        let (dx, dy) = (b.0 - a.0, b.1 - a.1);
        let len2 = dx * dx + dy * dy;
        if len2 < 1e-6 {
            return ((p.0 - a.0).powi(2) + (p.1 - a.1).powi(2)).sqrt();
        }
        let t = (((p.0 - a.0) * dx + (p.1 - a.1) * dy) / len2).clamp(0.0, 1.0);
        let (px, py) = (a.0 + t * dx, a.1 + t * dy);
        ((p.0 - px).powi(2) + (p.1 - py).powi(2)).sqrt()
    }
    fn rec(pts: &[(f32, f32)], eps: f32, out: &mut Vec<(f32, f32)>) {
        if pts.len() < 2 { return; }
        let (a, b) = (pts[0], *pts.last().unwrap());
        // 找最远点
        let mut max_d = 0f32;
        let mut idx = 0;
        for (i, p) in pts.iter().enumerate().skip(1).take(pts.len().saturating_sub(2)) {
            let d = perp_dist(*p, a, b);
            if d > max_d { max_d = d; idx = i; }
        }
        if max_d > eps {
            // 远 → 保留这个点,递归两段
            rec(&pts[..=idx], eps, out);
            out.pop();
            rec(&pts[idx..], eps, out);
        } else {
            // 近 → 这一段拉直,只留两端
            out.push(a);
            out.push(b);
        }
    }
    let mut out = Vec::new();
    rec(pts, eps, &mut out);
    out
}
```

**经验值**:`eps = 0.01 ~ 0.05 × 周长`。

**关键应用**:**找四边形(矩形)候选** —— DP 简化后剩 4 个点的轮廓,大概率是个矩形(合同、车牌、二维码外框)。

```rust
let simple = dp_simplify(&pts_f32, 0.02 * perimeter as f32);
if simple.len() == 4 {
    println!("找到一个矩形候选,4 个角是 {:?}", simple);
}
```

这就是**手机扫描 App 找文档四角**的核心 5 行代码。

## 实战 demo:**找图里最大的轮廓**

应用:从一张乱图里抠出"最大的物体"——通常就是合同 / 主物体。

```rust
use image::GrayImage;
use imageproc::point::Point;
use imageproc::contours::find_contours;

pub fn largest_contour(bin: &GrayImage) -> Option<Vec<Point<u32>>> {
    let cs = find_contours::<u32>(bin);
    cs.into_iter()
        // 这里按"点数最多" 当作"最大",简单粗暴
        // 更准的做法是按面积排序
        .max_by(|a, b| a.points.len().cmp(&b.points.len()))
        .map(|c| c.points)
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let gray = image::open("assets/document.jpg")?.to_luma8();
    let blur = imageproc::filter::gaussian_blur_f32(&gray, 1.4);
    let edges = imageproc::edges::canny(&blur, 50.0, 100.0);

    if let Some(pts) = largest_contour(&edges) {
        let pts_f: Vec<(f32, f32)> = pts.iter()
            .map(|p| (p.x as f32, p.y as f32)).collect();
        let perim = polygon_perimeter(&pts);
        let simple = dp_simplify(&pts_f, 0.02 * perim as f32);
        println!("最大轮廓 {} 个点,简化后 {} 个角", pts.len(), simple.len());
        if simple.len() == 4 {
            println!("4 个角:{:?}", simple);
            println!("(下一章 8.2 用这 4 个角矫正成方正图)");
        }
    }
    Ok(())
}
```

---

## 练习(带答案)

### 练习 1:**数硬币**

练习 4.1 的硬币图,跑二值化 → 找轮廓 → 数。

<details>
<summary>👀 点开看答案</summary>

```rust
use imageproc::contrast::{otsu_level, threshold as ip_threshold, ThresholdType};
use imageproc::contours::find_contours;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let gray = image::open("assets/coins.jpg")?.to_luma8();
    let t = otsu_level(&gray);
    let bin = ip_threshold(&gray, t, ThresholdType::Binary);

    let contours = find_contours::<u32>(&bin);
    // 过滤掉太小的(噪点)和最外面那个画布边框
    let coins: Vec<_> = contours.iter()
        .filter(|c| {
            let area = polygon_area(&c.points);
            area > 200.0 && area < 1e6      // 经验阈值
        })
        .collect();
    println!("数到 {} 枚硬币", coins.len());
    Ok(())
}
```

**期望**:打印的硬币数和你眼睛数的一致(可能 ±1,因为粘连硬币会被算成一个)。

**进阶**:对每个轮廓算圆度,**圆度 > 0.85** 才算"是硬币",滤掉粘连的。

</details>

### 练习 2:**圆度筛选**

随便生成一些图形(圆、三角、方),用圆度判别哪些是圆。

<details>
<summary>👀 点开看答案</summary>

```rust
fn classify(pts: &[Point<u32>]) -> &'static str {
    let area = polygon_area(pts);
    let perim = polygon_perimeter(pts);
    let circ = 4.0 * std::f64::consts::PI * area / (perim * perim);
    match circ {
        c if c > 0.85 => "圆",
        c if c > 0.6  => "椭圆/多边形",
        _              => "细长 / 不规则",
    }
}
```

**期望**:
- 真圆:circ ≈ 0.95
- 正方形:circ ≈ 0.78
- 三角形:circ ≈ 0.6
- 细长矩形:circ ≈ 0.3

**这就是 OpenCV 老法师的"用 5 个特征做形状分类"** —— 不学神经网络也能干 80% 的工业活。

</details>

### 练习 3:**找文档 4 个角**

拍一张合同/书页的照片,跑完整 pipeline:Canny → 找最大轮廓 → DP 简化 → 期望得到 4 个角。

<details>
<summary>👀 点开看答案</summary>

直接跑上面 "实战 demo" 的代码即可。**期望终端打印**:

```
最大轮廓 1287 个点,简化后 4 个角
4 个角:[(45.0, 38.0), (812.0, 52.0), (798.0, 1102.0), (62.0, 1115.0)]
(下一章 8.2 用这 4 个角矫正成方正图)
```

**调参经验**:
- 简化结果 < 4 角 → eps 太大,调小到 `0.01 * perim`
- 结果 > 4 角(5、6 个)→ eps 太小,或者 Canny 漏检某条边、形态学闭运算补一下(下一章)
- 结果只有 1~2 个 → 大概率"最大轮廓"不是合同,可能是图里其他大物体——加面积下限或圆度上限筛掉

**这就是手机扫描 App 的核心 50 行**。下一章把 4 个角喂进透视变换,合同就方正了。

</details>

## 第 6 章总结

| 节 | 你学会了 |
|---|---|
| **6.1** | Sobel/Scharr/Laplacian——梯度是边的"强度" |
| **6.2** | Canny 5 步流水线——把粗糙梯度打磨成单像素边 |
| **6.3** | 轮廓提取 + DP 简化——从像素到坐标点列到几何形状 |

**关键飞跃**:从"修像素"(第 4-5 章)到"提取几何信息"(第 6 章)。下一章(第 7 章)讲**形态学**——只用 8 行代码就能"擦掉小斑点 / 补字洞 / 接断线"——配合本章 Canny 用,生产 pipeline 就完整了。
