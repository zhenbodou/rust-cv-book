# 9.1 Harris 角点

## 先讲个故事

回忆扉页那个直觉:**好特征点 = 角点**——任何方向挪窗口都会变化。

但**电脑怎么打分**说一个像素是不是角点?Chris Harris 在 1988 年想到一个聪明办法:**看这个像素周围的"梯度"(亮度变化)在 X、Y 两个方向上是不是都很活跃**。

- 平坦区域:Gx ≈ 0,Gy ≈ 0 → **两边都不活跃** → 不是角
- 水平边:Gx ≈ 0,Gy 大 → **只有一个方向活跃** → 不是角
- 垂直边:Gx 大,Gy ≈ 0 → **只有一个方向活跃** → 不是角
- **角**:Gx 大,Gy 大 → **两个方向都活跃** → 是角!

> 💡 这一节我们看 Harris 用什么数学量打这个分,然后 Rust 跑一遍。**实战中 Harris 已经被 FAST 算法取代**(下一节 9.2),但理解 Harris 是理解所有特征点检测的入门。

## Harris 打分公式

把窗口内**所有像素**的梯度乘积累加起来,得到一个 2×2 矩阵 M(数学叫"二阶矩阵"):

```text
        | Σ Ix²    Σ IxIy |
M  =    |                  |       (Σ 是窗口内所有像素求和)
        | Σ IxIy   Σ Iy²  |
```

**白话**:
- `Σ Ix²` = X 方向梯度的"总活跃度"
- `Σ Iy²` = Y 方向梯度的"总活跃度"
- `Σ IxIy` = X、Y 两个方向"一起活跃"的程度

然后 Harris 用一个简洁公式打分:

```text
R = det(M) − k · trace(M)²

det(M)   = (Σ Ix²)(Σ Iy²) − (Σ IxIy)²
trace(M) = Σ Ix² + Σ Iy²
k        ≈ 0.04 ~ 0.06         (经验常数)
```

打分含义:

| R | 这个点是 |
|---|---|
| **大正数** | **角点** ✅ |
| 大负数 | 边 |
| 接近 0 | 平坦区域 |

> **直觉**:`det(M)` 大 = 两个方向都活跃;`trace(M)²` 是惩罚项防止"只有一个方向超活跃"被误判为角。

## Rust 实操:用 `imageproc` 的 FAST(更快)

`imageproc` 没直接给 Harris,**给了它的快速替代品 FAST**(Features from Accelerated Segment Test,2006)。FAST 的思路完全不同(看圆周像素是否连续比中心亮 / 暗),但**结果几乎等价于 Harris**,而且**快几十倍**。生产中默认用它。

```rust
use imageproc::corners::{corners_fast9, Corner};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let gray = image::open("assets/photo.jpg")?.to_luma8();
    // threshold = 30:中心和圆周像素亮度差至少 30 才算角
    let corners: Vec<Corner> = corners_fast9(&gray, 30);
    println!("找到 {} 个角点", corners.len());
    for c in corners.iter().take(5) {
        println!("  ({}, {})  score={:.1}", c.x, c.y, c.score);
    }
    Ok(())
}
```

把它们画在原图上看一眼:

```rust
use imageproc::drawing::draw_cross_mut;
use image::{open, Rgb, RgbImage};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let gray = open("assets/photo.jpg")?.to_luma8();
    let mut rgb: RgbImage = image::open("assets/photo.jpg")?.to_rgb8();

    let corners = imageproc::corners::corners_fast9(&gray, 30);
    for c in &corners {
        draw_cross_mut(&mut rgb, Rgb([255, 0, 0]), c.x as i32, c.y as i32);
    }
    rgb.save("corners.png")?;
    Ok(())
}
```

打开 `corners.png`——红色十字会落在**桌角、窗角、文字转折处、瓷砖交点**——所有"两个方向亮度都变化"的位置。

## 一定要 Harris 怎么办?走 OpenCV

如果你做学术 / 必须用 Harris,**Part 3 ch10 装好 `opencv` crate 后**:

```rust
use opencv::{imgproc, prelude::*, core::*};
let mut harris = Mat::default();
imgproc::corner_harris(
    &gray_mat,
    &mut harris,
    3,            // block size = 邻域大小
    3,            // ksize = Sobel 核大小
    0.04,         // k
    BORDER_DEFAULT,
)?;
```

输出是个 f32 矩阵,后面自己阈值化 + 非极大抑制。

## 手写 Harris(对照公式)

不依赖 opencv,自己用 Sobel + 高斯做出来:

```rust
use image::GrayImage;
use imageproc::filter::gaussian_blur_f32;
use imageproc::gradients::{horizontal_sobel, vertical_sobel};

/// 返回每个像素的 Harris 响应 R 值
pub fn harris_response(img: &GrayImage, k: f32) -> Vec<Vec<f32>> {
    let (w, h) = (img.width(), img.height());
    let gx = horizontal_sobel(img);
    let gy = vertical_sobel(img);

    // 算 Ix², Iy², IxIy(注意:用 GrayImage 存 u8 会丢精度,
    // 演示用,生产请用 ImageBuffer<Luma<f32>, _>)
    let mut ixx = GrayImage::new(w, h);
    let mut iyy = GrayImage::new(w, h);
    let mut ixy = GrayImage::new(w, h);
    for y in 0..h {
        for x in 0..w {
            let dx = gx.get_pixel(x, y).0[0] as f32 / 4.0;
            let dy = gy.get_pixel(x, y).0[0] as f32 / 4.0;
            ixx.put_pixel(x, y, image::Luma([(dx * dx).min(255.0) as u8]));
            iyy.put_pixel(x, y, image::Luma([(dy * dy).min(255.0) as u8]));
            ixy.put_pixel(x, y, image::Luma([((dx * dy).abs()).min(255.0) as u8]));
        }
    }

    // 用高斯当"窗口求和"——加权平均比硬窗口更平滑
    let ixx = gaussian_blur_f32(&ixx, 1.5);
    let iyy = gaussian_blur_f32(&iyy, 1.5);
    let ixy = gaussian_blur_f32(&ixy, 1.5);

    let mut r = vec![vec![0f32; w as usize]; h as usize];
    for y in 0..h {
        for x in 0..w {
            let a = ixx.get_pixel(x, y).0[0] as f32;
            let b = iyy.get_pixel(x, y).0[0] as f32;
            let c = ixy.get_pixel(x, y).0[0] as f32;
            let det = a * b - c * c;
            let tr = a + b;
            r[y as usize][x as usize] = det - k * tr * tr;
        }
    }
    r
}
```

后续:**对 r 矩阵阈值化 + 非极大抑制(NMS)** 得到角点列表。手写完整版超出本节范围,直接 `corners_fast9` 即可。

## Harris / FAST 用在哪

- **早期视觉里程计**(VO)、SLAM 前端
- **工业**:金属、纹理稀少的物体定位(光滑表面没纹理,角是唯一锚点)
- **棋盘格相机标定**:`findChessboardCorners` 内部用类似算法找棋盘交点
- **视频跟踪**:跟踪一组角点的运动

**但**:Harris 只告诉你"哪里是角",**不告诉你"这个角长啥样"**——所以无法在两张图之间认出"同一个角"。下一节 SIFT / ORB 解决这个问题。

---

## 练习(带答案)

### 练习 1:**人造图验证 Harris 直觉**

造一张图:左上一个白方块、右下一个白方块。跑 `corners_fast9`,看 8 个角是不是都被找到。

<details>
<summary>👀 点开看答案</summary>

```rust
use image::{GrayImage, Luma};
use imageproc::corners::corners_fast9;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut img = GrayImage::from_pixel(100, 100, Luma([0]));
    // 左上方块 [10..30, 10..30]
    for y in 10..30 { for x in 10..30 {
        img.put_pixel(x, y, Luma([255]));
    }}
    // 右下方块 [60..90, 60..90]
    for y in 60..90 { for x in 60..90 {
        img.put_pixel(x, y, Luma([255]));
    }}
    img.save("two_squares.png")?;

    let corners = corners_fast9(&img, 30);
    println!("找到 {} 个角点", corners.len());
    for c in &corners {
        println!("  ({}, {})", c.x, c.y);
    }
    Ok(())
}
```

**期望**:打印 ≈ 8 个角点(每个方块 4 个角),坐标接近 (10,10) (29,10) (10,29) (29,29) 和 (60,60)...(89,89)。

**意义**:验证 FAST 真的"两方向都活跃才发声"——边的中段、平坦区域都不会出现。

</details>

### 练习 2:**threshold 调节**

同一张图,把 `corners_fast9(&gray, 30)` 的 30 改成 10、50、100,看角点数量怎么变。

<details>
<summary>👀 点开看答案</summary>

**期望**:
- threshold = 10:**几百个**角点(噪点也被当角)
- threshold = 30:几十个,刚刚好
- threshold = 100:**只剩最强烈的 5~10 个**(楼角、明显桌角)

**经验**:1080p 摄像头图像 threshold = 30~50 是常用起手值。光照昏暗调低,阳光强烈调高。

</details>

### 练习 3:**为什么不直接用 Sobel 找角?**

跑 `sobel_gradients` 然后阈值化,**对比** FAST 的输出。看哪种好。

<details>
<summary>👀 点开看答案</summary>

```rust
fn main() -> Result<(), Box<dyn std::error::Error>> {
    let gray = image::open("assets/photo.jpg")?.to_luma8();
    let mag = imageproc::gradients::sobel_gradients(&gray);

    // 简单阈值化看"梯度强烈处"
    let mut sobel_strong = image::GrayImage::new(mag.width(), mag.height());
    for (x, y, p) in mag.enumerate_pixels() {
        let v = if p.0[0] > 100 { 255 } else { 0 };
        sobel_strong.put_pixel(x, y, image::Luma([v]));
    }
    sobel_strong.save("01_sobel.png")?;

    // FAST 角点
    // ……(按练习 1 的画十字代码可视化)
    Ok(())
}
```

**期望**:
- `01_sobel.png`:**所有边都亮**——包括长长的水平边、垂直边
- FAST 输出:只有**边的拐角处**亮

**结论**:**Sobel 找的是"边",Harris/FAST 找的是"角"**——后者是 Sobel 在 X、Y 同时活跃的子集。**为什么我们要角不要边?** 边太多(图里几乎处处是边),没法用来"认点";角少而独特,适合做匹配。

</details>

## 下一节

Harris 告诉你"哪里是角",但没告诉你"这个角长啥样"。下一节(9.2)讲 **SIFT / SURF / ORB**——它们在角点之外**附加一个"指纹"**,这样**两张不同图片里的同一个角能被认出来**。这是全景拼接、SLAM 的基础。
