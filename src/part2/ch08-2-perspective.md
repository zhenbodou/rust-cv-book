# 8.2 透视变换与文档矫正

## 先讲个故事

你坐在桌前,**斜着**给一张 A4 合同拍照。出来的图里:

- 合同的**左右两条边不再平行**——上面窄、下面宽(或反过来)
- 合同**不是矩形了**,变成了一个**任意四边形**

这就是"透视(Perspective)"——**摄像头不正对平面时的变形**。8.1 的仿射变换搞不定它(仿射保持平行,透视不保持)。

这一节我们做一件很爽的事:**把斜拍的合同矫正回正面方正图**。配合 6.3 找到的 4 个角,你就有了**完整的扫描 App 核心算法**。

> 💡 这一节末尾你会得到一个 80 行的 `rectify_document` 函数——拍合同 → 一键矫正,这就是手机里"扫描"功能的底层。

## 透视变换:**3×3 矩阵 + 8 个自由度**

回忆 8.1 的仿射:`2×3` 矩阵,**6 个自由度**,**保持平行性**。

透视升级到 `3×3` 矩阵 **H**(也叫**单应矩阵 / Homography**),**8 个自由度**(最后一个元素归一化掉),**不保持平行**:

```text
[ x' ]      [ h11 h12 h13 ]   [ x ]
[ y' ]  ~   [ h21 h22 h23 ] · [ y ]
[ w' ]      [ h31 h32 h33 ]   [ 1 ]

实际输出坐标:  x_out = x' / w',  y_out = y' / w'
```

**关键点是最后一行 `[h31 h32 h33]`**——仿射这一行永远是 `[0 0 1]`(没透视效果),透视这里可以是任意值,**让平行线"汇聚"到远处**。

## **8 个自由度需要 4 对点**

每对 `(x,y) → (x',y')` 给 2 个方程(x' 和 y' 各一个)。**4 对对应点 = 8 个方程 → 解出 H 的 8 个未知数**。

直觉:**给我合同的 4 个角(原图位置)和它们应该去哪(矩形 4 个角),我就能算出唯一的透视矩阵**。

## Rust 实操:`Projection::from_control_points`

```rust
use imageproc::geometric_transformations::{warp, Interpolation, Projection};
use image::Rgb;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let img = image::open("assets/skewed.jpg")?.to_rgb8();

    // 输入图里合同的 4 个角(左上、右上、右下、左下顺序)
    let from = [
        ( 50.0,  30.0),
        (600.0,  80.0),
        (620.0, 470.0),
        ( 40.0, 420.0),
    ];
    // 想把它们送到哪(标准 640×480 矩形)
    let to = [
        (  0.0,   0.0),
        (640.0,   0.0),
        (640.0, 480.0),
        (  0.0, 480.0),
    ];

    // imageproc 内部解 8 元线性方程组,得到 H
    let proj = Projection::from_control_points(from, to)
        .ok_or("4 个点退化(共线 / 重合)了")?;

    // ⚠ warp 用反向映射(8.1 解释过),所以传 invert
    let out = warp(&img, &proj.invert(),
                   Interpolation::Bilinear, Rgb([0, 0, 0]));
    out.save("rectified.png")?;
    Ok(())
}
```

跑完打开 `rectified.png`——**斜拍的合同变成了正面方正图**。

> 🎉 这就是透视变换的全部魔法。**真正难的不是算 H,而是上一节(6.3)那个"自动找出 4 个角"**。

## 完整 demo:**自动扫描合同**

把 6.3 的"找最大轮廓 + DP 简化到 4 个角"**接上**这节的"透视矫正",**端到端的扫描 App** 就成了:

```rust
use image::{GrayImage, RgbImage};
use imageproc::{
    contours::find_contours,
    edges::canny,
    filter::gaussian_blur_f32,
    geometric_transformations::{warp, Interpolation, Projection},
    point::Point,
};

/// 把斜拍的文档矫正成正面方正图
pub fn rectify_document(rgb: &RgbImage)
    -> Result<RgbImage, Box<dyn std::error::Error>>
{
    // 1. 灰度 + 模糊 + Canny
    let gray: GrayImage = image::imageops::grayscale(rgb);
    let blur = gaussian_blur_f32(&gray, 1.5);
    let edges = canny(&blur, 60.0, 180.0);

    // 2. 找最大轮廓(假设就是文档外框)
    let contours = find_contours::<u32>(&edges);
    let big = contours.into_iter()
        .max_by_key(|c| c.points.len())
        .ok_or("没找到任何轮廓")?;

    let pts: Vec<(f32, f32)> = big.points.iter()
        .map(|p| (p.x as f32, p.y as f32)).collect();
    let perim = polygon_perimeter(&big.points);

    // 3. DP 简化到 4 个角(eps 自适应递增,直到正好 4 个)
    let mut eps = (0.01 * perim) as f32;
    let mut quad = pts.clone();
    for _ in 0..20 {
        quad = dp_simplify(&pts, eps);
        if quad.len() == 4 { break; }
        eps *= 1.3;
    }
    if quad.len() != 4 {
        return Err("简化后不是 4 个角".into());
    }

    // 4. 排序角点为 [左上, 右上, 右下, 左下]
    let quad = order_quad(&quad);

    // 5. 计算"输出图应该多大"(取对边的长边)
    let (w, h) = target_size(&quad);
    let to = [(0.0, 0.0), (w, 0.0), (w, h), (0.0, h)];

    // 6. 解 H 并 warp
    let proj = Projection::from_control_points(quad, to)
        .ok_or("4 个角退化")?;
    Ok(warp(rgb, &proj.invert(),
            Interpolation::Bilinear, image::Rgb([0, 0, 0])))
}

/// 把 4 个角按 [左上, 右上, 右下, 左下] 排序
/// 思路:左上 = (x+y) 最小;右下 = (x+y) 最大
///       右上 = (y-x) 最小;左下 = (y-x) 最大
fn order_quad(pts: &[(f32, f32)]) -> [(f32, f32); 4] {
    let tl = *pts.iter().min_by(|a, b|
        (a.0 + a.1).partial_cmp(&(b.0 + b.1)).unwrap()).unwrap();
    let br = *pts.iter().max_by(|a, b|
        (a.0 + a.1).partial_cmp(&(b.0 + b.1)).unwrap()).unwrap();
    let tr = *pts.iter().min_by(|a, b|
        (a.1 - a.0).partial_cmp(&(b.1 - b.0)).unwrap()).unwrap();
    let bl = *pts.iter().max_by(|a, b|
        (a.1 - a.0).partial_cmp(&(b.1 - b.0)).unwrap()).unwrap();
    [tl, tr, br, bl]
}

/// 输出图应该多大:取上下边的较长者作宽,左右边的较长者作高
fn target_size(quad: &[(f32, f32); 4]) -> (f32, f32) {
    let d = |a: (f32, f32), b: (f32, f32)|
        ((a.0 - b.0).powi(2) + (a.1 - b.1).powi(2)).sqrt();
    let w = d(quad[0], quad[1]).max(d(quad[3], quad[2]));
    let h = d(quad[0], quad[3]).max(d(quad[1], quad[2]));
    (w, h)
}

// 复用 6.3 的 polygon_perimeter / dp_simplify
fn polygon_perimeter(pts: &[Point<u32>]) -> f64 {
    /* ... 见 6.3 ... */
    let n = pts.len();
    let mut p = 0f64;
    for i in 0..n {
        let a = &pts[i]; let b = &pts[(i + 1) % n];
        let dx = a.x as f64 - b.x as f64;
        let dy = a.y as f64 - b.y as f64;
        p += (dx * dx + dy * dy).sqrt();
    }
    p
}

fn dp_simplify(pts: &[(f32, f32)], eps: f32) -> Vec<(f32, f32)> {
    /* ... 见 6.3 ... */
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
        let mut max_d = 0f32; let mut idx = 0;
        for (i, p) in pts.iter().enumerate().skip(1).take(pts.len().saturating_sub(2)) {
            let d = perp_dist(*p, a, b);
            if d > max_d { max_d = d; idx = i; }
        }
        if max_d > eps {
            rec(&pts[..=idx], eps, out);
            out.pop();
            rec(&pts[idx..], eps, out);
        } else {
            out.push(a); out.push(b);
        }
    }
    let mut out = Vec::new();
    rec(pts, eps, &mut out);
    out
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let img = image::open("assets/document.jpg")?.to_rgb8();
    let rectified = rectify_document(&img)?;
    rectified.save("scanned.png")?;
    Ok(())
}
```

> 🎉 **80 行 Rust = 一个手机扫描 App 的核心**。再加一个二值化(4.1)就是黑白文档输出。

## 透视变换的其他用途

- **车牌矫正**:LPR(车牌识别)流水线必经一步——拍歪的车牌矫正成方正,OCR 才认得
- **AR 把虚拟物体贴到桌面**:已知桌面的 4 个角,算 H,把贴图按 H 变形
- **工业上料盘位置矫正**:相机不能保证完全对正,先透视到"理论位置"再做后续算法
- **运动相机拼接全景**:相邻两张图找匹配点,算 H,再拼接

---

## 练习(带答案)

### 练习 1:**手指 4 个角矫正**

不用自动找轮廓——**手动**用 PS / 看图工具读出合同 4 个角的像素坐标,直接喂给 `rectify_document` 内部的 `Projection::from_control_points`。这是测试 demo 是否能跑通的最小路径。

<details>
<summary>👀 点开看答案</summary>

```rust
fn main() -> Result<(), Box<dyn std::error::Error>> {
    let img = image::open("assets/skewed.jpg")?.to_rgb8();

    // 你用 Mac 预览 / Windows 画图工具读出来的 4 个角(左上→右上→右下→左下)
    let from = [
        ( 120.0,   80.0),
        (1000.0,  150.0),
        (1080.0,  900.0),
        (  60.0,  820.0),
    ];
    let (w, h) = (1000.0, 800.0);
    let to = [(0.0, 0.0), (w, 0.0), (w, h), (0.0, h)];

    let proj = Projection::from_control_points(from, to).unwrap();
    let out = warp(&img, &proj.invert(),
                   Interpolation::Bilinear, image::Rgb([0, 0, 0]));
    out.save("manual.png")?;
    Ok(())
}
```

**期望**:`manual.png` 是个干净的 1000×800 矩形输出,**和你斜拍的合同几乎一样,但是正面方正了**。

</details>

### 练习 2:**端到端跑扫描 App**

跑完整的 `rectify_document` 函数。

<details>
<summary>👀 点开看答案</summary>

直接跑上面 main。**期望**:你拍的歪合同一键变方正。

**调试 tip**:经常**找不到 4 个角**——失败原因 90% 是:
1. 合同**外面**没干净边界(背景太杂)→ 在拍照时把合同放在纯色台面上
2. Canny 阈值不对 → 调到 (40, 120)
3. DP 自适应 eps 没收敛到 4 个 → 把循环范围放大

如果到处找不到 4 个角,先**打印每次 DP 的结果**看看数量怎么变,再调参。

</details>

### 练习 3:**对比仿射 vs 透视**——为什么仿射救不了

只用 8.1 的**仿射**(`Projection::from_control_points` 用 3 个点也能解仿射)矫正同一张斜合同,**对比**透视输出。

<details>
<summary>👀 点开看答案</summary>

仿射只有 6 个自由度,**不能让平行线汇聚到远处**。结果:

- 透视:合同 → 完美方正矩形
- 仿射(假设你硬给前 3 个角拟合):合同 → **平行四边形**(因为仿射保持平行),无法把"上边窄下边宽"拉成一致

**这就是为什么扫描 App 必须用透视,不能用仿射**——拍照透视是 3D 成像的固有性质,2D 仿射搞不定。

</details>

## 第 8 章 + Part 2 总结

到这里,**Part 2(经典图像处理)** 全部讲完。回顾你已经会做的事:

| 章 | 能力 |
|---|---|
| 4 | 像素级:灰度 / 二值 / 对比度 / 直方图均衡 |
| 5 | 邻域:卷积 / 模糊 / 锐化 |
| 6 | 边缘:Sobel / Canny / 轮廓 / 多边形 |
| 7 | 形态学:开/闭/Top-hat 清理二值图 |
| 8 | 几何:仿射 / 透视 / **完整扫描 App** |

**这些是 2010 年之前 CV 工程师的全部武器,至今 80% 工业项目仍在用**。Part 3 我们升级到"特征点 + 匹配",这是 SLAM、全景拼接、扫地机器人定位的基础;Part 4 再升级到深度学习。

> 💡 真正的 CV 高手 = **会用经典方法把任务做到 80%,只在最后 20% 上深度学习**——因为经典方法**便宜、可解释、不要 GPU、不要训练数据**。Part 2 学会了,你已经踏进了门。继续 Part 3 →
