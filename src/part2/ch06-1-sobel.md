# 6.1 Sobel / Scharr / Laplacian

## 先讲个故事

你有一张白纸黑字的合同照片。**字的边在哪里?**

人眼一看就懂——但电脑眼里只是一堆数字。**怎么用代码"看"到边?**

观察:**沿着字的边一个像素一个像素走**,亮度会突然从 250(白纸) 跳到 30(黑字)。**亮度突然变化的地方,就是边**。这一节我们用一个 3×3 卷积核,把"亮度变化的速度"算出来——这个东西叫**梯度(gradient)**。

> 💡 这一节的核心:**梯度 = 像素亮度的导数 = 边的强度**。学会它你就掌握了 6.2 Canny / 第 9 章 Harris 角点 / Part 4 CNN 都在用的同一个底层概念。

## 梯度:亮度的"导数"

数学课上你学过:导数 = 函数值的变化速度。**梯度 = 像素亮度沿 x、y 方向的变化速度**。

像素是离散的(一格一格的),导数用**差分**近似:

```text
水平方向变化: Gx ≈ I(x+1, y) − I(x−1, y)        (右邻 − 左邻)
垂直方向变化: Gy ≈ I(x, y+1) − I(x, y−1)        (下邻 − 上邻)
```

**白话**:
- 一段全白纸:Gx = 255 − 255 = 0(没变化,不是边)
- 字的左边缘:Gx = 30 (字) − 250 (纸) = −220(剧烈下降,**是边**)
- 字的右边缘:Gx = 250 − 30 = +220(剧烈上升,**还是边**)

**取绝对值或平方根**就能把"变化大小"提出来,不分正负。

## 但是有个坑:**直接差分对噪声敏感**

一个孤立噪点就能让 Gx 突然变大,被误判成边。Sobel 干的事就是:**先做差分,顺便平滑一下邻居**。这就是为什么 Sobel 的 kernel 长这样:

```text
Gx 方向(检测垂直边):     Gy 方向(检测水平边):
 -1  0  +1                 -1  -2  -1
 -2  0  +2                  0   0   0
 -1  0  +1                 +1  +2  +1
```

观察 Gx kernel:**右列 − 左列**,中间那行权重 2(表示"中间那行的差分更重要"),上下两行权重 1(顺便看一眼)。**它同时在做差分 + 平滑**——比裸差分鲁棒得多。

## **Sobel-X 检测的是什么方向的边?**(箭头图直觉)

```
图里某区域:
左白 | 右黑              左黑 | 右白
255  |  30                30  |  255
255  |  30                30  |  255
255  |  30                30  |  255

Sobel-X 响应:           Sobel-X 响应:
强负值(亮度从左到右降)  强正值(亮度从左到右升)
```

→ Sobel-X 检测的是 **"亮度沿水平方向变化"的地方**,也就是 **垂直方向的边**(竖线)。
→ Sobel-Y 同理检测 **水平方向的边**(横线)。

记忆口诀:**Sobel-X 找竖边,Sobel-Y 找横边**(因为 X 是水平方向求导,响应的是垂直边界)。

## Rust 实操

```rust
use image::{open, GrayImage};
use imageproc::gradients::{horizontal_sobel, vertical_sobel, sobel_gradients};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let gray = open("assets/photo.jpg")?.to_luma8();

    // 各自计算两个方向的梯度(类型是 ImageBuffer<Luma<i16>, _>,梯度可正可负)
    let gx = horizontal_sobel(&gray);
    let gy = vertical_sobel(&gray);

    // 梯度幅值 = sqrt(Gx² + Gy²),库已封装
    let mag = sobel_gradients(&gray);   // ImageBuffer<Luma<u16>, _>

    // 存盘看一下(把 i16/u16 压到 u8 显示)
    save_signed(&gx, "gx.png")?;
    save_signed(&gy, "gy.png")?;
    save_unsigned(&mag, "mag.png")?;
    Ok(())
}

// 把可正可负的梯度图加 128 平移到 0~255 显示
fn save_signed(g: &image::ImageBuffer<image::Luma<i16>, Vec<i16>>, path: &str)
    -> Result<(), Box<dyn std::error::Error>>
{
    let (w, h) = g.dimensions();
    let mut out = GrayImage::new(w, h);
    for (x, y, p) in g.enumerate_pixels() {
        let v = (p.0[0] / 4 + 128).clamp(0, 255) as u8;
        out.put_pixel(x, y, image::Luma([v]));
    }
    out.save(path)?;
    Ok(())
}

fn save_unsigned(g: &image::ImageBuffer<image::Luma<u16>, Vec<u16>>, path: &str)
    -> Result<(), Box<dyn std::error::Error>>
{
    let (w, h) = g.dimensions();
    let mut out = GrayImage::new(w, h);
    for (x, y, p) in g.enumerate_pixels() {
        // u16 可能很大,简单截断到 0~255
        out.put_pixel(x, y, image::Luma([p.0[0].min(255) as u8]));
    }
    out.save(path)?;
    Ok(())
}
```

打开三张图你会看到:

- `gx.png`:**竖直方向的边亮**(树干、电线杆、楼侧面),水平方向的边几乎看不见
- `gy.png`:**水平方向的边亮**(地平线、桌沿),反过来
- `mag.png`:**所有方向的边都亮**——这就是边缘的"总响应"

## 梯度方向(angle)也很有用

```rust
let theta = (gy_val as f32).atan2(gx_val as f32);  // 范围 -π .. π
```

`theta` 表示这个像素**亮度变化最快的方向**。在 9.1 节 Harris 角点和 9.2 节 SIFT/ORB 里这个方向是关键特征。**先有个印象就行**。

## Scharr:更精准的 Sobel

Sobel kernel 在 3×3 这么小的尺寸下**方向有点偏差**(对斜边响应不对称)。Scharr 通过调权重纠正:

```text
Gx (Scharr):
 -3   0  +3
-10   0 +10
 -3   0  +3
```

精度敏感场景(测量齿轮间距、亚像素定位)用 Scharr;**一般场景 Sobel 够**。`imageproc` 没内置 Scharr,生产里走 OpenCV(Part 3 ch10 才装)。

## Laplacian:**二阶导数**,各向同性

二阶导数 = "导数的导数" = "亮度变化的变化"。

```text
Laplacian kernel:
 0  1  0
 1 -4  1
 0  1  0
```

直觉:中心像素 × (-4),四邻 × (+1)。**完美匹配 = 0,不匹配 = 大响应**。

特点:
- ✅ **不分方向**(Sobel 要做 X 和 Y 两次,Laplacian 一次搞定)
- ❌ **对噪声非常敏感**(二阶导比一阶导更放大噪点)
- ❌ 输出**正负夹杂**(过零点 = 边),用起来比 Sobel 复杂

```rust
use imageproc::filter::laplacian_filter;
let lap = laplacian_filter(&gray);   // i16
```

> 工业里 Laplacian 几乎不直接拿来"找边"——**它最常见的用法是 3.3 节我们已经做过的"判断糊不糊"**(方差大 → 清晰)。如果非要用它找边,记得先 `gaussian_blur_f32` —— 这个组合叫 **LoG (Laplacian of Gaussian)**。

## 三者怎么选

| 算子 | 阶数 | 抗噪 | 用途 |
|---|---|---|---|
| **Sobel** | 1 阶 | 一般 | **通用梯度首选**,Canny 内部就用它 |
| **Scharr** | 1 阶 | 一般 | 高精度梯度,测量场景 |
| **Laplacian** | 2 阶 | 差 | 模糊检测(3.3 节)、艺术效果、LoG |

---

## 练习(带答案)

### 练习 1:**人造一张竖线图,验证 Sobel-X**

造一张 100×100 全白图,中间画一条 1 像素宽的竖直黑线,跑 Sobel-X 看响应。

<details>
<summary>👀 点开看答案</summary>

```rust
use image::{GrayImage, Luma};
use imageproc::gradients::horizontal_sobel;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut img = GrayImage::from_pixel(100, 100, Luma([255]));
    for y in 0..100 {
        img.put_pixel(50, y, Luma([0]));
    }
    img.save("00_input.png")?;

    let gx = horizontal_sobel(&img);
    println!("(49, 50) 处 gx = {}", gx.get_pixel(49, 50).0[0]);   // 强正值
    println!("(50, 50) 处 gx = {}", gx.get_pixel(50, 50).0[0]);   // 0(线上)
    println!("(51, 50) 处 gx = {}", gx.get_pixel(51, 50).0[0]);   // 强负值
    Ok(())
}
```

**期望**:`(49, 50) ≈ +1020`,`(50, 50) ≈ 0`,`(51, 50) ≈ -1020`。
**这就是"垂直边在 Sobel-X 上呈 + 然后 -"的双峰特征**——后续 Canny 的 NMS 步骤就靠这个。

</details>

### 练习 2:**梯度方向"指南针"**

随便找张图,在某个明显边的位置取一像素,打印 `(gx, gy, theta)`,看方向角对不对。

<details>
<summary>👀 点开看答案</summary>

```rust
fn main() -> Result<(), Box<dyn std::error::Error>> {
    let gray = image::open("assets/photo.jpg")?.to_luma8();
    let gx = imageproc::gradients::horizontal_sobel(&gray);
    let gy = imageproc::gradients::vertical_sobel(&gray);

    let (x, y) = (200, 100);   // 替换成图上某条明显边的坐标
    let gxv = gx.get_pixel(x, y).0[0] as f32;
    let gyv = gy.get_pixel(x, y).0[0] as f32;
    let mag = (gxv * gxv + gyv * gyv).sqrt();
    let deg = gyv.atan2(gxv).to_degrees();
    println!("Gx={:.0}  Gy={:.0}  幅值={:.1}  方向={:.0}°", gxv, gyv, mag, deg);
    Ok(())
}
```

**期望**:在一条**水平边**(地平线)上 → `Gx≈0, Gy≈大`,方向接近 ±90°;在一条**垂直边**(树干)上 → `Gx≈大, Gy≈0`,方向接近 0° 或 180°。

</details>

### 练习 3:**比较 Sobel 和 Laplacian 在噪点图上的表现**

读图 → 撒椒盐噪声 → 跑 Sobel 幅值 / Laplacian,对比两张响应图。

<details>
<summary>👀 点开看答案</summary>

```rust
// 复用 5.2 节的 add_salt_pepper
fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut gray = image::open("assets/photo.jpg")?.to_luma8();
    add_salt_pepper(&mut gray, 0.02);
    gray.save("00_noisy.png")?;

    let mag = imageproc::gradients::sobel_gradients(&gray);
    let lap = imageproc::filter::laplacian_filter(&gray);
    save_unsigned(&mag, "01_sobel.png")?;
    save_signed(&lap, "02_lap.png")?;
    Ok(())
}
```

**期望**:
- `01_sobel.png`:噪点变成"小亮点",**主要轮廓还在**
- `02_lap.png`:**满图全是噪点响应**,真正的边淹没在噪声里

**结论**:Laplacian 不模糊不能用。**这就是为什么 Canny 第一步死活要先高斯模糊**——下一节(6.2)我们正式拆 Canny。

</details>

## 下一节

下一节(6.2)讲 Canny——**5 步**把 Sobel 那张糊糊的"梯度幅值图"打磨成漂亮的**单像素清爽边缘线**。这是工业 CV 最常用的边缘算法,会用 Canny 你就赢一半了。
