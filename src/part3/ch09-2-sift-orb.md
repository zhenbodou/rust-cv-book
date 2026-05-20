# 9.2 SIFT / SURF / ORB 概述

## 先讲个故事

你拍**两张同一本书的照片**:
- 照片 A:**正面**拍,光照亮
- 照片 B:**侧面 30°**拍,**离远了一点**,光照偏暗

人眼一看就知道"这是同一本书"——书脊、封面 logo、文字的角点都能对上。

但 9.1 节那个 FAST/Harris 帮不了你太多——它只告诉你"哪里是角",**不告诉你"这个角长什么样"**。在两张图里它都各自检测出几百个角点,**但谁是谁的同一个,它不知道**。

> 💡 这一节讲三个伟大算法 **SIFT / SURF / ORB**,它们干的事就是:**给每个角点附加一段"指纹"(描述子,descriptor)**——一段固定长度的二进制或浮点向量,**两张图里同一物理点的指纹应该几乎一样**。这样我们就能在两张图之间**认出同一个点**。

## 检测器 vs 描述子(关键术语)

CV 里这两个词新手经常混:

| | 干啥 | 输出 |
|---|---|---|
| **检测器(Detector)** | 找出"哪里有特征点" | 一组坐标 (x, y) |
| **描述子(Descriptor)** | 给每个点起个"指纹" | 每个点一串数字(一段向量) |

**特征提取 = 检测器 + 描述子**,缺一不可。SIFT/SURF/ORB 都是**两件套**。

## SIFT(Lowe, 1999/2004)—— 王者级精度

**SIFT** = Scale-Invariant Feature Transform(尺度不变特征变换)。David Lowe 论文被引 7 万+,经典中的经典。

| 部件 | 怎么做 |
|---|---|
| 检测器 | **DoG 金字塔** —— 把原图缩小成多个尺度,每个尺度做"高斯差分",找极值点。这样**远拍近拍同一物体也能匹配** |
| 描述子 | 关键点周围 16×16 邻域 → 4×4 个 cell × 8 个梯度方向 = **128 维浮点向量** |
| 不变性 | **尺度 ✅、旋转 ✅、亮度 ✅、轻微视角变化 ✅** |

**优点**:**精度王者**,2025 年依然是学术 baseline 的金标准。

**缺点**:**慢**——一张 1080p 图算 SIFT 要几百毫秒,不能实时。

> 📜 SIFT 曾经有专利限制商用,**2020-03 专利过期**,现在 OpenCV 主分支默认带它了。

## SURF(2006)—— SIFT 的加速版

**SURF** = Speeded-Up Robust Features。用**积分图 + Hessian 矩阵**把 SIFT 加速 3 倍左右。

**致命伤**:**有专利,商用受限**(至 2025 年仍然)。**生产中几乎没人用了**。本书提一下你认识就行。

## ORB(2011)—— 工业首选 ★★★

**ORB** = **O**riented FAST + **R**otated **B**RIEF。OpenCV 团队 2011 年发明,**专门为了"免费 + 快 + 够用"**。

| 部件 | 怎么做 |
|---|---|
| 检测器 | **FAST 角点**(9.1 已用)+ 给每个角加上"主方向" |
| 描述子 | **BRIEF**:对关键点周围 256 对像素做"亮度比较",每对生成 1 bit → **256 位二进制描述子** |
| 不变性 | 旋转 ✅、亮度 ✅、有限尺度(通过图像金字塔扩) |

**优点三连击**:
- **免费** —— 无专利,无脑商用
- **快** —— 比 SIFT 快 10~100 倍
- **二进制描述子** —— 匹配用 **汉明距离**(就是异或后数 1 的位数),CPU 一条 SIMD 指令搞定

**世界级 SLAM 系统 ORB-SLAM3 的 "O" 就是 ORB**。**抖音 / 小红书相册的人脸 / 物体跟踪、Mac 照片"重复图查找"、扫地机器人定位**——绝大多数都是 ORB。

> 💡 **本书生产代码默认用 ORB**。下一节(ch10)的特征匹配 demo 也用 ORB。

## Rust 调用(用 OpenCV)

`imageproc` **没有** SIFT / ORB(算法太重,移植不全)。**生产里走 OpenCV**——下一节(ch10)我们正式装 `opencv` crate 跑端到端 demo,这里先看 API 长啥样:

```rust
// 等下一节装好 opencv crate 后再跑
use opencv::{features2d::*, prelude::*, core::*};

fn main() -> opencv::Result<()> {
    let gray = imgcodecs::imread("photo.jpg", imgcodecs::IMREAD_GRAYSCALE)?;

    // 创建 ORB,500 = 最多保留 500 个关键点
    let mut orb = ORB::create(
        500, 1.2, 8, 31, 0, 2,
        ORB_ScoreType::HARRIS_SCORE, 31, 20,
    )?;

    let mut kps = Vector::<KeyPoint>::new();
    let mut desc = Mat::default();
    // 一次调用,既检测又算描述子
    orb.detect_and_compute(&gray, &Mat::default(), &mut kps, &mut desc, false)?;

    println!("找到 {} 个关键点", kps.len());
    println!("描述子矩阵尺寸 = {:?}", desc.size()?);
    // 期望 desc.size() = 500 × 32(因为 256 位 = 32 字节)
    Ok(())
}
```

SIFT 类似:

```rust
let mut sift = SIFT::create(0, 3, 0.04, 10.0, 1.6, false)?;
sift.detect_and_compute(&gray, &Mat::default(), &mut kps, &mut desc, false)?;
// desc 是 N × 128 的 f32 矩阵
```

## 选哪个?决策树

```text
你的场景
│
├── 学术论文 / 高精度匹配 / 不在乎慢      ──→ SIFT
│
├── 实时 / 嵌入式 / SLAM / 商用     ──→ ORB                ★ 本书默认
│
├── 已经有 GPU + 训练数据,要最高鲁棒性  ──→ SuperPoint + LightGlue
│                                       (深度学习,Part 4 后期)
│
└── SURF                              ──→ 别用(专利)
```

## 现代趋势:深度学习特征点

经典手工特征在以下场景**会崩**:
- 低纹理(纯白墙、玻璃)
- 强光照变化(白天 vs 夜晚同一场景)
- 季节变化(夏天 vs 冬天的同一棵树)

学习型特征点(**SuperPoint** 2018,**R2D2** 2019,**DISK** 2020,配合 **SuperGlue / LightGlue** 做匹配)正在取代它们,在自动驾驶、AR 重定位的 SOTA 系统里。本书 Part 4 后期会演示 SuperPoint 的 ONNX 部署。

但**经典 ORB 在 2025 年依然是工业首选**——因为它**不要 GPU、不要训练数据、效果够用**。Part 3 ch10 我们就用它做端到端的特征匹配 demo。

---

## 练习(带答案)

### 练习 1:**对比 ORB 描述子的"二进制"是什么样**

(等下一节装好 opencv 后跑)读一张图 → ORB → 打印第一个关键点的描述子的所有 32 字节(= 256 位)。

<details>
<summary>👀 点开看答案</summary>

```rust
// 占位,实际代码等 ch10 装好 opencv 后写
let row = desc.row(0)?;
let bytes = row.data_bytes()?;
println!("第一个 ORB 描述子(32 字节):{:?}", bytes);
// 期望:类似 [0x3a, 0xff, 0x12, 0x88, ...] 32 个字节
```

**期望**:32 个看似随机的字节。**这就是"指纹"**——256 个二选一的"是 / 否"问题构成的指纹。

**汉明距离**:把两个描述子按位 XOR,数 1 的位数。**< 50 通常算同一个点**。

</details>

### 练习 2:**SIFT vs ORB 在同一张图上的关键点对比**

(等 ch10 后跑)同一张图,SIFT 和 ORB 各跑一次,打印关键点数量 + 计时。

<details>
<summary>👀 点开看答案</summary>

```rust
use std::time::Instant;
let t = Instant::now();
sift.detect_and_compute(/*...*/);
println!("SIFT: {} kps, {:.0}ms", kps_sift.len(), t.elapsed().as_millis());

let t = Instant::now();
orb.detect_and_compute(/*...*/);
println!("ORB: {} kps, {:.0}ms", kps_orb.len(), t.elapsed().as_millis());
```

**期望(典型 1080p 图)**:

```
SIFT: 1832 kps, 480ms
ORB:   500 kps,  18ms
```

**结论**:ORB **快 25 倍**,但点数少。生产里:**ORB 的 500 点已经够用,SIFT 的 1832 点是过多 + 慢**——这就是为什么工业 SLAM 选 ORB。

</details>

### 练习 3:**没装 OpenCV 的"穷人版":纯 imageproc 关键点**

继续用 9.1 的 FAST,**手动给每个关键点附加一段简单"灰度直方图"** 当伪描述子,看效果。

<details>
<summary>👀 点开看答案</summary>

```rust
use image::GrayImage;
use imageproc::corners::{corners_fast9, Corner};

fn simple_descriptor(img: &GrayImage, c: &Corner, r: u32) -> [u32; 8] {
    // 对关键点周围 (2r+1)×(2r+1) 邻域算 8-bin 灰度直方图
    let mut h = [0u32; 8];
    for dy in -(r as i32)..=(r as i32) {
        for dx in -(r as i32)..=(r as i32) {
            let x = (c.x as i32 + dx).clamp(0, img.width() as i32 - 1) as u32;
            let y = (c.y as i32 + dy).clamp(0, img.height() as i32 - 1) as u32;
            let bin = (img.get_pixel(x, y).0[0] / 32) as usize;   // 0~7
            h[bin] += 1;
        }
    }
    h
}

fn hamming_like(a: &[u32; 8], b: &[u32; 8]) -> u32 {
    a.iter().zip(b).map(|(x, y)| x.abs_diff(*y)).sum()
}
```

**期望**:你能用这个伪描述子做最朴素的特征匹配(下一节 ch10 会用到这个思路)。**但**:它对旋转、尺度毫无不变性——稍微转一下图就崩。**这就是为什么工业要 ORB / SIFT,不能随手糊一个**。

</details>

## 下一节

下一节(ch10)我们**正式装 OpenCV**,把"找点 + 起指纹"接上**特征匹配**——给两张图,**自动连出"哪个点对应哪个点"**。这就是全景拼接、SLAM、扫地机器人定位的核心 pipeline。
