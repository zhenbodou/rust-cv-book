# 2.3 第一个 Hello CV 程序

## 这一节做什么

我们要写一个 50 行 Rust 程序,把**整本书前 6 章的内容浓缩成一条流水线**:

```text
原图 ─→ 转灰度 ─→ 高斯模糊 ─→ Canny 边缘 ─→ 4 张图存盘
 RGB     去颜色     去噪        勾轮廓
```

跑完你会看到 4 张图依次"层层剥皮":彩色 → 灰度 → 糊一点 → 只剩线条。**这就是 80% 经典 CV 项目的开头**——后面无论做车牌识别、文档扫描、缺陷检测,起手都是这一套。

> 💡 第一次写不用追求看懂每一行,**先把它跑通**,看到 4 张图依次出现,这一节就值回票价了。后面的章节会再把每一步拆开讲。

## 第一步:建项目

```bash
cargo new --bin hello-cv
cd hello-cv
mkdir assets
```

`cargo new --bin hello-cv` 干了什么?它给你建了一个能编译运行的 Rust 项目骨架——就跟你 React 里 `npm create` 一个意思。

`Cargo.toml`(项目的"依赖清单"):

```toml
[package]
name = "hello-cv"
version = "0.1.0"
edition = "2021"

[dependencies]
image = "0.25"          # 读图写图
imageproc = "0.25"      # 滤波、边缘等算法
anyhow = "1"            # 让 ? 错误处理更省心,可选
```

## 第二步:放一张测试图

随便找张 jpg/png(自拍、风景、猫、表情包都行),命名为 `lena.png`,扔进刚建的 `assets/` 目录。**没图就没法跑——这是 99% 新手第一次跑不起来的原因**。

> 历史小八卦:`lena.png` 是 1972 年 Playboy 杂志一张人像照的截图,被 USC 学者拿去做 CV 测试,然后**全世界 CV 论文用了 50 年**。现在因为版权和性别政治原因正在被淘汰,你用任何一张图都行。

## 第三步:完整代码(每行注释)

`src/main.rs`,把里面 cargo 默认生成的 hello world 全删掉,贴这段:

```rust
use anyhow::Result;
use image::{open, GrayImage};
use imageproc::{edges::canny, filter::gaussian_blur_f32};
use std::path::Path;

fn main() -> Result<()> {
    let in_path = "assets/lena.png";
    let out_dir = Path::new("out");
    std::fs::create_dir_all(out_dir)?;          // 没有 out/ 就建一个

    // ─────── 步骤 1:读图 ───────
    // open() 自动按文件后缀选解码器(jpg/png/bmp...)
    // .to_rgb8() = 强制转成"每个像素 3 字节 RGB"的统一格式
    let rgb = open(in_path)?.to_rgb8();
    rgb.save(out_dir.join("01_origin.png"))?;
    println!("[1] origin saved: {}x{}", rgb.width(), rgb.height());

    // ─────── 步骤 2:转灰度 ───────
    // 把 3 个通道按权重压成 1 个亮度通道
    // 权重大约是 0.30R + 0.59G + 0.11B(后面 4.1 节会讲为什么)
    let gray: GrayImage = image::imageops::grayscale(&rgb);
    gray.save(out_dir.join("02_gray.png"))?;
    println!("[2] gray saved");

    // ─────── 步骤 3:高斯模糊(去噪)───────
    // sigma=1.4 是 Canny 论文里推荐的起手值
    // 模糊能"压住"小颗粒噪点,后面找边缘时不会被它们干扰
    let blurred = gaussian_blur_f32(&gray, 1.4);
    blurred.save(out_dir.join("03_blur.png"))?;
    println!("[3] blur saved");

    // ─────── 步骤 4:Canny 边缘检测 ───────
    // 50 / 100 是双阈值:亮度梯度低于 50 一定不是边,高于 100 一定是边,
    // 中间的看周围有没有"已确认的边"
    let edges = canny(&blurred, 50.0, 100.0);
    edges.save(out_dir.join("04_edges.png"))?;
    println!("[4] edges saved");

    // ─────── Bonus:打印一下灰度均值 ───────
    // CV 项目里这种小统计量是排查"图是不是全黑了/全白了"的廉价手段
    let total: u64 = gray.pixels().map(|p| p.0[0] as u64).sum();
    let mean = total as f64 / (gray.width() as u64 * gray.height() as u64) as f64;
    println!("gray mean = {:.2} (0=纯黑, 255=纯白)", mean);

    Ok(())
}
```

## 第四步:跑

```bash
cargo run --release
```

第一次会下载 + 编译 200+ 个 crate(`image` 和 `imageproc` 依赖一堆图像格式解码器),**大概 1–3 分钟,泡杯茶**。之后再跑就是秒级。

终端会打印:

```
[1] origin saved: 512x512
[2] gray saved
[3] blur saved
[4] edges saved
gray mean = 124.76
```

## 第五步:打开 `out/` 目录看结果

| 文件 | 你会看到什么 | 它叫什么(术语) |
|---|---|---|
| `01_origin.png` | 一模一样的原图 | RGB 彩图 |
| `02_gray.png` | 黑白照片版 | 灰度图(grayscale) |
| `03_blur.png` | 软掉的黑白照,像隔毛玻璃 | 高斯模糊后的图 |
| `04_edges.png` | **黑底白线**,只剩轮廓 | 二值边缘图 |

> 🎉 **恭喜**——你刚刚完整跑通了一条 CV 流水线。读图 / 颜色变换 / 滤波 / 边缘,**第二部分前 6 章每一章都会拿其中一步开刀讲透**。这一节是它们的"目录预告"。

## 为什么每一步都要做?(直觉版)

- **第 1 步读图**:废话,没图玩个啥。
- **第 2 步转灰度**:**颜色不重要,只看明暗变化**。Canny 找的是"亮度突然变了"的地方,通道多了反而干扰。
- **第 3 步模糊**:**先抹掉小颗粒**,再找边。不模糊的话,JPEG 压缩噪点会被当成"边缘"——你会看到一堆莫名其妙的小线条。
- **第 4 步 Canny**:**亮度变化最剧烈的地方就是物体的边**。Canny 是 1986 年的算法,现在还在你手机的"扫描文档"功能里跑。

---

## 练习(带答案)

### 练习 1:玩 sigma 看变化

把 `gaussian_blur_f32(&gray, 1.4)` 里的 `1.4` 依次改成 `0.5`、`3.0`、`6.0`,跑 4 次,对比 4 张 `04_edges.png`。

<details>
<summary>👀 点开看答案</summary>

**你会看到**:
- `sigma=0.5`:边缘图**线条多、毛糙**——因为没怎么去噪,连皮肤纹理、JPEG 压缩噪点都被当成边了。
- `sigma=1.4`(默认):清爽的轮廓,五官、衣服边都清晰。
- `sigma=3.0`:边缘**变少、变粗**——细节被磨平了,只剩"大轮廓"。
- `sigma=6.0`:几乎只剩头型外轮廓,**眉毛眼睛都模糊掉**了。

**为什么**:sigma 越大,模糊半径越大,小细节先消失,大轮廓才幸存。**调 sigma 本质是在调"我要看多大尺度的边"**——做工业缺陷检测要小 sigma(看小划痕),做"找文档四个角"要大 sigma(忽略文字纹理)。

</details>

### 练习 2:不模糊直接 Canny

把第 3 步注释掉,第 4 步改成 `canny(&gray, 50.0, 100.0)` 直接对原灰度图做 Canny。

<details>
<summary>👀 点开看答案</summary>

**你会看到**:`04_edges.png` 像被人撒了一把白胡椒——主轮廓还在,但**到处都是孤立的白点和小碎线**。这些就是 JPEG 压缩噪点 / 相机感光噪声被误判成的"假边缘"。

**为什么 Canny 一定要先模糊**:Canny 第一步就是算"梯度"(亮度变化率)。噪点的特点是**单像素亮度突变**——梯度爆表。不先用高斯模糊把它们抹平,Canny 会忠实地把每一个噪点都标成边。

**生产建议**:`imageproc::edges::canny` **没有内置模糊**,你必须自己先调 `gaussian_blur_f32`。OpenCV 的 `cv2.Canny` 也不内置——这是个全行业的"约定坑"。

</details>

### 练习 3:玩双阈值

保持 sigma=1.4,把第 4 步的 high 阈值从 `100.0` 依次改成 `50.0`(= low)、`200.0`、`500.0`。

<details>
<summary>👀 点开看答案</summary>

**你会看到**:
- `high=50` (= low):**边缘最多最杂**,弱边缘也保留。
- `high=100`:适中,主要轮廓清晰。
- `high=200`:**只剩对比强的边**(头发外轮廓、眼线),弱边缘被砍。
- `high=500`:几乎全黑——大部分边的梯度都不到 500。

**为什么**:Canny 的双阈值是"宁可漏不可错"。
- 梯度 ≥ high → **铁定是边**(强边缘)。
- 梯度 ≤ low → **铁定不是**(噪点)。
- low ~ high 之间 → **看它有没有挨着强边缘**,挨着就保留(连通性追踪)。

**经验值**:`low : high = 1 : 2 ~ 1 : 3`。先固定比例,再统调:边太多→两个都调高;边太少→两个都调低。

</details>

## 下一步

带着这三个练习的体感,我们进入第二部分。**第 4 章拆灰度化 + 二值化,第 5 章拆滤波(包括你刚用的高斯),第 6 章把 Canny 拆成 5 个独立小算法重新讲一遍**——这一节看不懂的地方,后面都会有更细的解释。

> 还有一个练习留作业:把上面这套流水线对**你自己手机里随便一张照片**跑一遍。看着熟悉的脸 / 风景被一步步"剥成线条画",CV 这件事就真的进了你的骨头里。
