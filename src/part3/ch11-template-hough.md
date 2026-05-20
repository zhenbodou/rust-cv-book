# 第 11 章 模板匹配与 Hough 变换

## 模板匹配(Template Matching)

最朴素的"找东西":把一个小模板在大图上滑窗,计算相似度。

### 相似度度量

| 名字 | 公式 | 特点 |
|------|------|------|
| SSD | Σ(I-T)² | 小=匹配 |
| SAD | Σ\|I-T\| | 抗少量噪声 |
| NCC | 归一化互相关 | **抗亮度变化**,工业首选 |

### Rust(opencv)

```rust
use opencv::{imgproc, prelude::*, core::*};

let mut result = Mat::default();
imgproc::match_template(
    &gray, &template, &mut result,
    imgproc::TM_CCOEFF_NORMED, &Mat::default())?;

let mut min_v = 0f64; let mut max_v = 0f64;
let mut min_loc = Point::default(); let mut max_loc = Point::default();
core::min_max_loc(&result, Some(&mut min_v), Some(&mut max_v),
                  Some(&mut min_loc), Some(&mut max_loc), &Mat::default())?;
println!("best match at {:?}, score {:.3}", max_loc, max_v);
```

### 多尺度模板匹配

模板大小如果固定,稍微缩放就匹配不上。生产做法:对模板/输入做金字塔,多尺度搜:

```rust
let scales = [1.0, 0.9, 0.8, 0.7, 1.1, 1.2];
let mut best = None;
for s in scales {
    let resized = resize(&template, /* ... */);
    // match_template 取最大分数,记录 (scale, loc, score)
}
```

### 何时用模板匹配

- 模板**形态固定**(LOGO、固定标签、PCB Mark 点)
- 光照可控
- 不需要旋转 / 缩放(否则用 SIFT/ORB)

## Hough 直线 / 圆变换

把"图像空间的曲线"映射到"参数空间的点",用投票找曲线。

### 直线 Hough

每条直线 `ρ = x cos θ + y sin θ`,每个边缘点对所有可能的 (ρ, θ) 投票,峰值即为直线。

```rust
use opencv::imgproc;

let mut lines = Vector::<Vec2f>::new();
imgproc::hough_lines(
    &edges, &mut lines,
    1.0, std::f64::consts::PI / 180.0, 100,
    0.0, 0.0, 0.0, std::f64::consts::PI)?;
```

`hough_lines_p`(概率 Hough)返回线段端点,工程上更好用。

### 圆 Hough

```rust
let mut circles = Vector::<Vec3f>::new();
imgproc::hough_circles(
    &gray, &mut circles, imgproc::HOUGH_GRADIENT,
    1.0, 30.0, 100.0, 30.0, 10, 100)?;
// 每个圆 = (cx, cy, r)
```

### 应用

- **车道线检测**(直线 Hough)
- **车牌矫正**(找牌缘直线)
- **瓶口检测、硬币计数、瞳孔定位**(圆 Hough)
- **工业上料盘格子定位**(直线交点)

### 现代替代

深度学习时代,**LSD / DeepHough / 端到端 lane detection** 已经超越经典 Hough。但在**资源受限的嵌入式** + **明确几何先验**场景,Hough 依然是最简单可靠的方案。
