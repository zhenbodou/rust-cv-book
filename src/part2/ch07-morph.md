# 第 7 章 形态学操作

## 先讲个故事

你跑完 6.2 的 Canny,得到一张零件外形的边缘图。但是:

- 有几个**小白点**散在画面里(噪声残留)
- 零件轮廓上有**两个像素的小断口**(Canny 漏检)
- 字的中间偶尔有**1 像素的小洞**(扫描不均)

怎么办?**形态学(Morphology)** 是 4 个超简单算子,**专治这些"小毛病"**:

| 想做的事 | 用哪个 |
|---|---|
| 擦掉小白点 | **开运算 Open** |
| 接上断口 / 填小洞 | **闭运算 Close** |
| 让线条变粗 / 变细 | **膨胀 Dilate / 腐蚀 Erode** |
| 找比背景亮 / 暗的"瑕疵" | **Top-hat / Black-hat** |

每个都只是"一个小方块在二值图上扫一遍",代码一行调库搞定,但**几乎所有工业 CV pipeline 都离不开它们**。

> 💡 这一章学完,你就会 Canny + 形态学这条工业最常用的"边缘清理流水线"。

## 直觉:**一个小方块在二值图上扫**

形态学的核心:一个**结构元素(structuring element,简称 SE)** 在二值图上滑窗——就像你用一块小邮票盖在图上检查它周围的像素。

最常用的 SE 是 **3×3 方形** 或 **5×5 方形**:

```
SE = ▢ ▢ ▢       中心位置(粗体)
     ▢ █ ▢       是当前正在判断的像素
     ▢ ▢ ▢
```

四个基本操作就是问:**"SE 罩住的 9 个像素里,白色像素的情况是怎样?"**

## ① 腐蚀(Erode)——白色边界向内缩

**规则**:**SE 罩住的 9 个像素必须全是白**,中心才输出白;否则输出黑。

```text
腐蚀前:                   腐蚀后(SE = 3×3):
. . . . . .              . . . . . .
. # # # # .              . . . . . .       (左上角的白被吃掉,因为左上角的 SE 不全白)
. # # # # .       →      . . # # . .
. # # # # .              . . # # . .
. . . . . .              . . . . . .
```

**结果**:**白色区域向内"缩"了一圈**(像被腐蚀)。

**用途**:
- **去毛刺**(白色凸起的小尖刺会被吃光)
- **断开粘连**(两个差点连在一起的物体被掰开)

## ② 膨胀(Dilate)——白色边界向外扩

**规则**:**SE 罩住的 9 个像素只要有一个白**,中心就输出白。

```text
膨胀前:                   膨胀后:
. . . . . .              . # # # . .
. # # . . .              # # # # . .
. # # . . .       →      # # # # . .
. . . . . .              . # # # . .
```

**用途**:
- **填小洞**(物体内部的小黑点被周围白色"漫"过来)
- **接断口**(两段差点连接的线被接上)

## ③ 开运算(Open) = **先腐蚀,再膨胀**

直觉:**先把毛刺腐蚀掉,再恢复主体大小**。

**用途**:**去除小噪点 / 孤立白点 / 细毛刺**,**保留主体形状不变**。

```text
原图:                     开运算后:
. # . . . #              . . . . . .
. # # # . .              . # # # . .       (孤立白点消失,主体保留)
. . . # . .       →      . . . # . .
. # . . . #              . . . . . .
```

## ④ 闭运算(Close) = **先膨胀,再腐蚀**

直觉:**先膨胀填洞 / 接口子,再腐蚀回主体大小**。

**用途**:**填内部小洞 / 接小断口 / 字符黏合**(把分开的字符接成一个字)。

```text
原图(中间有洞):           闭运算后:
. # # # # .              . # # # # .
. # . . # .              . # # # # .       (内部小洞被填)
. # . . # .       →      . # # # # .
. # # # # .              . # # # # .
```

## 4 大算子记忆口诀

| | 想缩 | 想扩 |
|---|---|---|
| **干一次** | 腐蚀 Erode | 膨胀 Dilate |
| **干一次完恢复主体大小** | **开 Open**(去小白点) | **闭 Close**(填小黑点) |

## Rust 调用(超简单)

```rust
use image::GrayImage;
use imageproc::morphology::{erode, dilate, open, close};
use imageproc::distance_transform::Norm;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let bin = image::open("assets/binary.png")?.to_luma8();

    // Norm::LInf = 切比雪夫距离 = 方形 SE(最常用)
    // Norm::L1   = 曼哈顿距离 = 菱形 SE
    // 第二个数 = SE "半径",2 表示 5x5 方形(2*r+1)

    let er = erode (&bin, Norm::LInf, 2);
    let di = dilate(&bin, Norm::LInf, 2);
    let op = open  (&bin, Norm::LInf, 2);
    let cl = close (&bin, Norm::LInf, 2);

    er.save("erode.png")?;
    di.save("dilate.png")?;
    op.save("open.png")?;
    cl.save("close.png")?;
    Ok(())
}
```

**就这么几行**,你已经会了工业 CV 90% 的形态学操作。

## ⑤ 进阶:Top-hat / Black-hat

**Top-hat** = `原图 − open(原图)`

直觉:开运算把"小亮点"擦掉了。**原图减开运算 = 那些被擦掉的小亮点**。

**用途**:**找比背景亮的细小瑕疵 / 颗粒**(印刷品上的小亮点污渍)。

**Black-hat** = `close(原图) − 原图`

对偶:**找比背景暗的细小划痕 / 暗孔**(金属表面的微小划痕)。

```rust
fn image_diff(a: &GrayImage, b: &GrayImage) -> GrayImage {
    let (w, h) = a.dimensions();
    let mut out = GrayImage::new(w, h);
    for (x, y, p) in a.enumerate_pixels() {
        let v = (p.0[0] as i16 - b.get_pixel(x, y).0[0] as i16).max(0) as u8;
        out.put_pixel(x, y, image::Luma([v]));
    }
    out
}

pub fn top_hat(img: &GrayImage, r: u8) -> GrayImage {
    let opened = imageproc::morphology::open(img, Norm::LInf, r);
    image_diff(img, &opened)
}
```

> 工业里检测"灰色金属面上的细小亮污点"——直接 top-hat,把背景的渐变光照剥掉,只剩瑕疵。比训神经网络省 100× 成本。

## 工业模板:**二值图清理标准 pipeline**

```rust
use image::GrayImage;
use imageproc::morphology::{open, close};
use imageproc::distance_transform::Norm;

pub fn clean_mask(bin: &GrayImage) -> GrayImage {
    // 1. open(半径 1)清掉孤立噪点
    let m1 = open(bin, Norm::LInf, 1);
    // 2. close(半径 2)填上目标内部小洞
    close(&m1, Norm::LInf, 2)
}
```

**这 5 行可能是工业 CV 出现频率最高的代码**。任何"二值化 → 后续算法"流程,中间都该插一下这个清理。

## 一些注意事项

- **SE 半径越大效果越激进**——根据**像素尺寸**调:1080p 图用半径 1~3,4K 图可能用 3~6
- **多次小半径 ≠ 一次大半径**:数学上等价,但**多次小半径更稳**(边缘锯齿少,且每次结果可观察)
- 形态学复杂度 `O(N·k²)`,大图大半径会慢——SIMD 实现 / 积分图可加速,Part 5 会讲

---

## 练习(带答案)

### 练习 1:**人造小白点和小洞,看 4 算子表现**

造一张 50×50 的图:中间一个 20×20 白方块、内部挖个 3×3 黑洞、周围撒几个孤立白点。分别跑 erode / dilate / open / close 看效果。

<details>
<summary>👀 点开看答案</summary>

```rust
use image::{GrayImage, Luma};
use imageproc::morphology::{erode, dilate, open, close};
use imageproc::distance_transform::Norm;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut img = GrayImage::from_pixel(50, 50, Luma([0]));
    // 主体方块 [15..35, 15..35]
    for y in 15..35 {
        for x in 15..35 {
            img.put_pixel(x, y, Luma([255]));
        }
    }
    // 内部小洞 [23..26, 23..26]
    for y in 23..26 {
        for x in 23..26 {
            img.put_pixel(x, y, Luma([0]));
        }
    }
    // 孤立白点
    for &(x, y) in &[(5, 5), (45, 45), (5, 40)] {
        img.put_pixel(x, y, Luma([255]));
    }
    img.save("00_origin.png")?;

    erode (&img, Norm::LInf, 1).save("01_erode.png")?;
    dilate(&img, Norm::LInf, 1).save("02_dilate.png")?;
    open  (&img, Norm::LInf, 1).save("03_open.png")?;
    close (&img, Norm::LInf, 1).save("04_close.png")?;
    Ok(())
}
```

**期望**:
- `01_erode`:方块缩 1 圈,孤立白点全没,**洞变大**
- `02_dilate`:方块扩 1 圈,孤立白点变成 3×3 块,**洞被填上**
- `03_open`:**孤立白点消失,主体大小不变**(但内部洞变大!)
- `04_close`:**洞被填,主体大小不变**(孤立白点也涨了一点)

**记忆点**:open 灭小白,close 填小黑。

</details>

### 练习 2:**Canny 边缘断了 → 闭运算救回**

跑 6.2 的 Canny,如果边缘有断口,**闭运算半径 1** 看是否接上。

<details>
<summary>👀 点开看答案</summary>

```rust
use imageproc::{
    distance_transform::Norm,
    edges::canny,
    filter::gaussian_blur_f32,
    morphology::close,
};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let gray = image::open("assets/photo.jpg")?.to_luma8();
    let blur = gaussian_blur_f32(&gray, 1.4);
    let edges = canny(&blur, 50.0, 100.0);
    edges.save("01_canny.png")?;
    close(&edges, Norm::LInf, 1).save("02_canny_close.png")?;
    Ok(())
}
```

**期望**:`02_canny_close` 比 `01_canny` 边缘**更连贯**,小断口被接上。

**注意**:不要无脑用大半径,会让本来不该连的边缘黏到一起。**1~2** 是工业默认值。

</details>

### 练习 3:**Top-hat 找小亮点**

找一张"渐变光照背景上有几个小亮污点"的图(没有就用 PS 自己造),跑 top-hat 看小亮点被分离出来。

<details>
<summary>👀 点开看答案</summary>

```rust
fn main() -> Result<(), Box<dyn std::error::Error>> {
    let img = image::open("assets/dirty.png")?.to_luma8();
    img.save("00_origin.png")?;
    top_hat(&img, 5).save("01_tophat.png")?;
    Ok(())
}
```

**期望**:`00_origin` 一片渐变灰,你看不清污点;`01_tophat` **黑底上几个亮点**——污点被精确分离出来,**渐变背景被减干净**。

**用途**:接下来对 `01_tophat` 跑 4.1 的 Otsu 二值化 + 6.3 的 find_contours,**就能数出污点个数 + 各自位置 + 大小**。这就是工业表面瑕疵检测最经典的 60 行代码 pipeline。

</details>

## 下一节

下一章(第 8 章)讲**几何变换**——平移 / 旋转 / 缩放 / 仿射 / 透视。学完之后,你就能用 6.3 找到的"合同四个角"配合 8.2 的透视矫正,实现一个**完整的扫描 App**。
