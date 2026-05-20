# 6.3 轮廓提取与多边形拟合

边缘是"线",轮廓(Contour)是**封闭的连通边界**,可以计算面积、周长、形状。

## 连通区域 + 边界跟踪

`imageproc` 的 `find_contours` 实现 Suzuki '85 算法:

```rust
use imageproc::contours::find_contours;

let edges = imageproc::edges::canny(&blur, 50.0, 100.0);
let contours = find_contours::<u32>(&edges);

for c in &contours {
    println!("len={}, parent={:?}, type={:?}",
             c.points.len(), c.parent, c.border_type);
}
```

返回的每个 `Contour` 含:点列、父轮廓 id(树形结构)、内/外边界类型。

## 常用形状度量

```rust
fn polygon_area(pts: &[imageproc::point::Point<u32>]) -> f64 {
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

fn polygon_perimeter(pts: &[imageproc::point::Point<u32>]) -> f64 {
    let n = pts.len();
    let mut p = 0f64;
    for i in 0..n {
        let a = &pts[i]; let b = &pts[(i + 1) % n];
        p += (((a.x as f64 - b.x as f64).powi(2)
             + (a.y as f64 - b.y as f64).powi(2)).sqrt());
    }
    p
}
```

派生指标(工业 QC 常用):

- **圆度(circularity)** = `4π·Area / Perimeter²`,越接近 1 越圆
- **长宽比** = bbox 长 / 宽
- **凸度** = Area / ConvexHullArea

## 多边形拟合(Douglas-Peucker)

把折线轮廓简化成少量顶点,适合矩形、三角形等几何件识别:

```rust
// 简化 DP 实现
pub fn dp_simplify(pts: &[(f32, f32)], eps: f32) -> Vec<(f32, f32)> {
    fn dist(p: (f32, f32), a: (f32, f32), b: (f32, f32)) -> f32 {
        let (dx, dy) = (b.0 - a.0, b.1 - a.1);
        let len2 = dx * dx + dy * dy;
        if len2 < 1e-6 { return ((p.0 - a.0).powi(2) + (p.1 - a.1).powi(2)).sqrt(); }
        let t = (((p.0 - a.0) * dx + (p.1 - a.1) * dy) / len2).clamp(0.0, 1.0);
        let (px, py) = (a.0 + t * dx, a.1 + t * dy);
        ((p.0 - px).powi(2) + (p.1 - py).powi(2)).sqrt()
    }
    fn rec(pts: &[(f32, f32)], eps: f32, out: &mut Vec<(f32, f32)>) {
        if pts.len() < 2 { return; }
        let (a, b) = (pts[0], *pts.last().unwrap());
        let mut max_d = 0f32; let mut idx = 0;
        for (i, p) in pts.iter().enumerate().skip(1).take(pts.len() - 2) {
            let d = dist(*p, a, b);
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
```

`eps` 一般取 `0.01 ~ 0.05 * 周长`。**4 个顶点 → 矩形候选**,这是名片矫正、车牌定位的常用技术。

## 实战:从二值图找最大零件

```rust
pub fn largest_contour(bin: &GrayImage) -> Option<Vec<imageproc::point::Point<u32>>> {
    let cs = imageproc::contours::find_contours::<u32>(bin);
    cs.into_iter()
        .max_by(|a, b| a.points.len().cmp(&b.points.len()))
        .map(|c| c.points)
}
```
