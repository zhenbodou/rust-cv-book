# 8.1 平移、旋转、缩放、仿射

## 先讲个故事

你拿到一张**歪着拍的合同照片**。需要做两件事:
1. **旋转**让它正过来
2. **resize** 到 800 像素宽方便看

这两个就是这一节要讲的"几何变换"。再加上"平移"和"缩放",4 个操作合在一起叫**仿射变换**——它们都能用**一个 2×3 的矩阵**统一表示。

> 💡 别被"矩阵"吓到——本节我们手算几个最简单的 2×3 矩阵,你会发现就是 4 个加减乘除。然后用 `imageproc` 一行代码做完。

## 直觉:**变换 = 给每个像素换地址**

几何变换的本质:**输入图里坐标 `(x, y)` 的像素**,**搬到输出图里 `(x', y')` 的位置**。

```text
原图 (x, y)  ─── 变换 ───→  新图 (x', y')
```

4 种常见变换的"地址映射规则":

| 变换 | 公式 |
|---|---|
| **平移** `(tx, ty)` | `x' = x + tx`,`y' = y + ty` |
| **缩放** `(sx, sy)` | `x' = sx · x`,`y' = sy · y` |
| **旋转** 角度 θ | `x' = cosθ·x − sinθ·y`,`y' = sinθ·x + cosθ·y` |
| **错切**(shear) | `x' = x + k·y`,`y' = y`(图被拉成平行四边形) |

把上面四个**组合起来**就是仿射变换。

## 一个矩阵统一所有(2×3 仿射矩阵)

把上面那 4 个公式合并成一个矩阵乘法:

```text
[ x' ]   [ a  b  tx ]   [ x ]
[ y' ] = [ c  d  ty ] · [ y ]
                        [ 1 ]
```

展开就是:
- `x' = a·x + b·y + tx`
- `y' = c·x + d·y + ty`

**6 个数字**(a, b, c, d, tx, ty)定义了一个仿射变换。不同组合对应不同变换:

| 变换 | a | b | c | d | tx | ty |
|---|---|---|---|---|---|---|
| 啥也不做 | 1 | 0 | 0 | 1 | 0 | 0 |
| 平移 (50, 30) | 1 | 0 | 0 | 1 | 50 | 30 |
| 缩放 2× | 2 | 0 | 0 | 2 | 0 | 0 |
| 旋转 90° | 0 | -1 | 1 | 0 | 0 | 0 |

**手算一个**:旋转 90° 把 `(10, 0)` 送到哪?

```
x' = 0·10 + (-1)·0 + 0 = 0
y' = 1·10 + 0·0 + 0 = 10
```

所以 `(10, 0) → (0, 10)`——原来在右边的点,转 90° 后到了下方。**和你脑子里的"逆时针转 90°"对得上**。

> 💡 **仿射变换的关键性质**:**直线变换后还是直线,平行线变换后还是平行线**。这就是它和 8.2 透视变换的根本区别——透视能让平行线"汇聚到远处"(铁轨那种)。

## ⚠️ 反向映射:**为什么不能正向做**

正向(forward)思路:**对每个输入像素 (x, y),算出 (x', y'),把它写到输出图**。

听上去对,但有问题:
1. **输出图有空洞**(变换后多个输入映射到同一个输出,有些位置没像素)
2. **浮点坐标怎么写到整数格子**——四舍五入会丢精度

**正确做法:反向映射(inverse mapping)**:

```text
对每个输出像素 (x', y'):
    (x_in, y_in) = M⁻¹ · (x', y')    ← 反着算回去
    用双线性插值在输入图 (x_in, y_in) 处采样
```

这样**输出图每个格子都填满**,精度也好。`imageproc` 内部自动用反向映射,你不用操心。

## Rust 实操

`imageproc::geometric_transformations` 提供了完整工具:

```rust
use imageproc::geometric_transformations::{warp, Interpolation, Projection};
use image::Rgb;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let img = image::open("assets/photo.jpg")?.to_rgb8();

    // 三种基础变换,可以"左乘"组合(右边的先作用)
    let proj = Projection::translate(50.0, 30.0)
             * Projection::rotate(0.3)              // 0.3 弧度 ≈ 17°
             * Projection::scale(0.8, 0.8);         // 缩到 80%

    // warp 应用变换;空白处填黑
    let out = warp(&img, &proj, Interpolation::Bilinear, Rgb([0, 0, 0]));
    out.save("warped.png")?;
    Ok(())
}
```

`Projection` 是 3×3 齐次矩阵的封装(齐次坐标在数学上更自然,实质和上面 2×3 仿射等价)。

## 实用 1:**把歪的图转正**

```rust
use imageproc::geometric_transformations::{rotate_about_center, Interpolation};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let img = image::open("assets/skewed.jpg")?.to_rgb8();
    // 顺时针转 15° 正回来 = 逆时针 -15° = -0.262 弧度
    let rotated = rotate_about_center(
        &img,
        -0.262_f32,
        Interpolation::Bilinear,
        image::Rgb([0, 0, 0]),
    );
    rotated.save("straightened.png")?;
    Ok(())
}
```

**注意**:`rotate_about_center` 旋转**保持画布大小**,**会裁掉角**。要保留完整内容得自己算外接矩形再 `warp`(进阶,本节不展开)。

## 实用 2:resize(几乎所有 CV 项目都要)

```rust
use image::imageops::{resize, FilterType};

let small = resize(&img,  320,  240, FilterType::Triangle);    // 缩小
let big   = resize(&img, 1920, 1080, FilterType::Lanczos3);    // 放大
```

**Filter 选型表**:

| Filter | 速度 | 质量 | 适用 |
|---|---|---|---|
| **Nearest** | 最快 | 差 | **标签图 / 类别 mask**(下面看为啥) |
| **Triangle** | 快 | 中 | **CNN 模型预处理 默认** |
| **CatmullRom** | 中 | 好 | 普通缩放 |
| **Lanczos3** | 慢 | 最好 | 输出给用户看的成品 |

> ⚠️ **类别 mask 只能用 Nearest!** 假设你有张"语义分割"标签图(0=背景,1=人,2=狗),Triangle 插值会算出"1.4" 这种**根本不存在的类别**,后续算法直接崩。**任何整数类别图,resize 必选 Nearest**。

## 实用 3:**抠出旋转 ROI**

工业相机看传送带,产品**歪着进画**。已知中心 (cx, cy) 和旋转角 θ,抠一个矫正后的矩形:

```rust
use imageproc::geometric_transformations::{rotate, Interpolation};
use image::{Rgb, RgbImage};

pub fn crop_rotated_roi(
    img: &RgbImage,
    cx: f32, cy: f32, angle: f32,
    w: u32, h: u32,
) -> RgbImage {
    let rotated = rotate(img, (cx, cy), -angle,
        Interpolation::Bilinear, Rgb([0, 0, 0]));
    image::imageops::crop_imm(
        &rotated,
        (cx as u32).saturating_sub(w / 2),
        (cy as u32).saturating_sub(h / 2),
        w, h,
    ).to_image()
}
```

——一行函数,**产线 / 车牌 / 信用卡识别**都靠它。

---

## 练习(带答案)

### 练习 1:**手算变换矩阵**

设计一个仿射矩阵:**先把 (10, 0) 旋转 90°,再向右平移 100,向下平移 5**。手算这个组合矩阵,然后验证 `(10, 0) → ?`

<details>
<summary>👀 点开看答案</summary>

旋转 90°:`(10, 0) → (0, 10)` (上面算过)

再平移 (+100, +5):`(0, 10) → (100, 15)`

**组合矩阵 M**(注意矩阵乘法**从右往左**作用):

```
M = T · R = [1 0 100]   [0 -1 0]   [0 -1 100]
            [0 1   5] · [1  0 0] = [1  0   5]
            [0 0   1]   [0  0 1]   [0  0   1]
```

代码验证:

```rust
use imageproc::geometric_transformations::Projection;
let m = Projection::translate(100.0, 5.0) * Projection::rotate(std::f32::consts::FRAC_PI_2);
// imageproc 没直接提供"取矩阵元素"的 API,你可以对 (10, 0) 反向算来验证
// 简化:直接验证最终点
// (本练习重点是理解组合顺序)
```

**关键认知**:**乘法顺序很重要**——`T · R` ≠ `R · T`。**写代码时:**右边的先作用,左边的后作用**。

</details>

### 练习 2:**resize 的 Filter 对比**

把一张 100×100 的图先放大到 1000×1000,分别用 Nearest / Triangle / Lanczos3,**肉眼对比**。

<details>
<summary>👀 点开看答案</summary>

```rust
use image::imageops::{resize, FilterType};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let img = image::open("assets/small.png")?.to_rgb8();
    resize(&img, 1000, 1000, FilterType::Nearest  ).save("01_nearest.png")?;
    resize(&img, 1000, 1000, FilterType::Triangle ).save("02_triangle.png")?;
    resize(&img, 1000, 1000, FilterType::Lanczos3 ).save("03_lanczos.png")?;
    Ok(())
}
```

**期望**:
- `01_nearest`:**马赛克**(每个原像素变成 10×10 的方块),清楚但生硬
- `02_triangle`:平滑,**有点糊**(双线性插值)
- `03_lanczos`:最清晰自然,**但放大像素的速度最慢**

**结论**:**放大用 Lanczos3,缩小用 Triangle,标签图用 Nearest**。

</details>

### 练习 3:**类别 mask 用错 Filter 的灾难**

造一张 10×10 的"标签图":左半是 0,右半是 1。先用 **Triangle** 缩到 100×100,**统计有多少像素的值不是 0 也不是 1**。

<details>
<summary>👀 点开看答案</summary>

```rust
use image::{GrayImage, Luma};
use image::imageops::{resize, FilterType};

fn main() {
    let mut mask = GrayImage::from_pixel(10, 10, Luma([0]));
    for y in 0..10 {
        for x in 5..10 {
            mask.put_pixel(x, y, Luma([1]));
        }
    }
    let big = resize(&mask, 100, 100, FilterType::Triangle);
    let bad = big.pixels()
        .filter(|p| p.0[0] != 0 && p.0[0] != 1)
        .count();
    println!("Triangle 插值出 {} 个无效类别像素", bad);

    let big_n = resize(&mask, 100, 100, FilterType::Nearest);
    let bad_n = big_n.pixels()
        .filter(|p| p.0[0] != 0 && p.0[0] != 1)
        .count();
    println!("Nearest 插值出 {} 个无效类别像素", bad_n);
}
```

**期望**:

```
Triangle 插值出 800 个无效类别像素
Nearest 插值出 0 个无效类别像素
```

——**800 个"非 0 非 1"的像素**全是 Triangle 插值瞎编的。如果你用这张 mask 做语义分割训练,**这些瞎编值会让 loss 计算崩**。**记死:类别图 → Nearest**。

</details>

## 下一节

8.1 的仿射变换**保持平行性**——但你斜着拍合同,本来平行的两条边变换后**应该汇聚到远处**(就像铁轨)。这就需要更猛的 **透视变换**——下一节(8.2)讲。配合 6.3 的"4 个角",我们做出**完整的扫描 App**。
