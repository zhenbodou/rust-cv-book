# 6.2 Canny 边缘检测

## 先讲个故事

上一节的 Sobel 给了你一张"梯度幅值图",但**它不能直接用**——边是糊的(几个像素宽)、有断有连、还有一堆弱响应噪点。

```text
你想要的:                      Sobel 给你的:
       ╱─────╲                       ╱╲╲╲╲ ─ ── ─ ╱─╲ ╲ ╲
      │       │                     ╱╲╲╲╲          ╲╲╲ ╲╲
       ╲─────╱                       ╲╲╲╲ ─ ── ─ ╲ ╲ ╲╱╱
   单像素清爽闭合曲线              糊糊的、有断有连、有杂质
```

**1986 年 John Canny 写了一篇博士论文,定义了 5 个步骤把 Sobel 那张糙图打磨成漂亮的单像素边缘**——这就是 Canny 边缘检测,**至今最常用**的边缘算法,你手机里"扫描文档" 功能里跑的就是它。

> 💡 这一节我们把 Canny 的 5 步**一步步拆开看**——你已经会前 2 步(高斯 + Sobel),后 3 步是新的。看完之后再调 `imageproc::edges::canny`,你就知道里面那两个阈值参数到底在控制什么。

## Canny 5 步流水线

```text
原图
  ↓ ① 高斯模糊                  (5.2 已讲)
  ↓ ② Sobel 算梯度幅值 + 方向    (6.1 已讲)
  ↓ ③ 非极大值抑制(NMS)        ← 把粗边变细
  ↓ ④ 双阈值划分                ← 强 / 待定 / 噪点
  ↓ ⑤ 滞后追踪                  ← 弱边只在挨着强边时保留
干净的单像素二值边缘图
```

## 步骤 ①:高斯模糊(为什么必做)

回忆 5.2:**Canny 第二步要算梯度,梯度对噪点超级敏感**。不模糊就直接 Sobel,你会得到一张"星星点点"的图。

```rust
use imageproc::filter::gaussian_blur_f32;
let blur = gaussian_blur_f32(&gray, 1.4);   // sigma 1.0~1.5 是经典起手值
```

## 步骤 ②:Sobel 梯度幅值 + 方向

回忆 6.1:幅值 = `sqrt(Gx² + Gy²)`,方向 = `atan2(Gy, Gx)`。

```rust
use imageproc::gradients::{horizontal_sobel, vertical_sobel};
let gx = horizontal_sobel(&blur);
let gy = vertical_sobel(&blur);
// 幅值和方向逐像素算……
```

## 步骤 ③:**非极大值抑制(NMS)**——把粗边变细

**问题**:Sobel 梯度图里,一条真的边会**横跨好几个像素都有强响应**(因为 Sobel kernel 本身有 3×3 的"宽度")。我们想要的是"边的最中心**那一条线**",不是它的"模糊带"。

**思路**:**沿着梯度方向,只保留局部最大值**。其他像素清零。

```text
梯度方向 →
邻居A ──── 当前像素 ──── 邻居B
  幅值=80    幅值=120     幅值=90

  ↑ 当前像素 > 两个邻居 → 保留 (是峰)
  否则 → 清零 (不是峰)
```

**白话**:沿着"亮度变化最快的方向"看,我比左右邻居都强,我才是边的"棱线"——其他位置都是边的"模糊带",清掉。

NMS 之后,边变成**严格的 1 像素宽**——这就是 Canny 输出比 Sobel 好看的根本原因。

## 步骤 ④:**双阈值划分**

NMS 之后还有问题:**多弱算"边"?** 太松了噪点被当边,太严了真边被砍。

Canny 的发明:**用两个阈值**——

- 幅值 ≥ `high`:**强边**(铁定是边),立刻保留
- 幅值 ≤ `low`:**噪点**,立刻丢弃
- `low` < 幅值 < `high`:**待定**,看下一步

```text
幅值 ──── 0 ─────── low ────── high ────── max
            丢弃         待定         强边
```

经验值:`high : low ≈ 2:1 ~ 3:1`。比如 `low=50, high=100`(本书 ch01-2 / ch02-3 的默认值)。

## 步骤 ⑤:**滞后追踪**(Hysteresis)

**待定像素的命运**:**只有挨着强边的待定像素才被保留**——一路传染过去,直到没新待定像素挨着强边为止。

```text
强强强 弱 弱 弱 . . .
       ↑  ↑  ↑
    传染 传染 传染 → 这三个弱边因为最终连到强边,保留
```

孤立的"待定"像素群(没挨着任何强边)→ 全部丢弃。**这是 Canny "宁可漏不可错"的关键**:弱响应只在"有靠山"时才被信任。

## Rust 一行调用

`imageproc` 把 5 步打包了,你只需要给 `low` 和 `high`(它内部不做高斯,所以你要先模糊):

```rust
use imageproc::edges::canny;
use imageproc::filter::gaussian_blur_f32;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let gray = image::open("assets/photo.jpg")?.to_luma8();
    let blur = gaussian_blur_f32(&gray, 1.4);
    let edges = canny(&blur, 50.0, 100.0);   // low=50, high=100
    edges.save("edges.png")?;
    Ok(())
}
```

## 怎么调那两个阈值

| 现象 | 调整 |
|---|---|
| **太多杂线**(头发丝、布料纹理都成了边) | 两个阈值都**调高**,或加大 σ |
| **真边断断续续 / 不连贯** | 两个阈值都**调低**,先别动比例 |
| **强边对、弱边过分** | 拉大 high : low 比例(3:1 试试) |
| **强边过分、弱边连不上** | 缩小 high : low 比例(1.5:1 试试) |

**生产经验**:`σ`、`low`、`high` 三个参数**永远不要硬编码**——给配置文件,让现场工程师在 GUI 里实时调。每个工厂的光照、相机型号都不一样。

## 失败案例:Canny 救不了的情况

| 场景 | 为什么不行 |
|---|---|
| **纹理丰富**(草地、布料、毛皮) | 处处都是"亮度变化",Canny 给你一锅碎线 |
| **低对比度**(夜景、浓雾) | 真边的梯度比噪点大不了多少,选不出阈值 |
| **渐变物体**(球面、阴影) | 没有"突变"位置,边在哪本身就模糊 |

这三种场景:换**深度学习边缘检测**(HED、PiDiNet),Part 4 后期会提。

## 工业模板:**零件外形提取 pipeline**

工业相机拍齿轮/螺丝,标准套路:

```rust
use image::GrayImage;
use imageproc::{
    distance_transform::Norm,
    edges::canny,
    filter::{gaussian_blur_f32, median_filter},
    morphology::close,
};

pub fn extract_part_edges(img: &GrayImage) -> GrayImage {
    // 1. 中值杀坏点(灰尘、CCD 死像素)
    let denoised = median_filter(img, 1, 1);
    // 2. 高斯轻微平滑
    let blur = gaussian_blur_f32(&denoised, 1.2);
    // 3. Canny 找边
    let edges = canny(&blur, 40.0, 120.0);
    // 4. 形态学闭运算(第 7 章)把小断口接上
    close(&edges, Norm::LInf, 1)
}
```

第 4 步预告了第 7 章——**Canny 偶尔会漏掉一两个像素让边断开**,形态学闭运算能"用 1~2 个像素的小补丁"把断口接上。

---

## 练习(带答案)

### 练习 1:**手动跑一遍 5 步**

不用 `imageproc::edges::canny`,自己依次调高斯、Sobel、画一张幅值图。**对比** 直接 `canny()` 出的 edges。

<details>
<summary>👀 点开看答案</summary>

```rust
use image::GrayImage;
use imageproc::filter::gaussian_blur_f32;
use imageproc::gradients::sobel_gradients;
use imageproc::edges::canny;

fn save_u16_to_u8(g: &image::ImageBuffer<image::Luma<u16>, Vec<u16>>, path: &str)
    -> Result<(), Box<dyn std::error::Error>>
{
    let (w, h) = g.dimensions();
    let mut out = GrayImage::new(w, h);
    for (x, y, p) in g.enumerate_pixels() {
        out.put_pixel(x, y, image::Luma([p.0[0].min(255) as u8]));
    }
    out.save(path)?;
    Ok(())
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let gray = image::open("assets/photo.jpg")?.to_luma8();
    let blur = gaussian_blur_f32(&gray, 1.4);
    let mag = sobel_gradients(&blur);
    save_u16_to_u8(&mag, "step2_mag.png")?;

    let edges = canny(&blur, 50.0, 100.0);
    edges.save("step5_canny.png")?;
    Ok(())
}
```

**期望**:
- `step2_mag.png`:**糊糊的灰白边**——粗、有杂、有渐变,这是 Sobel 的原始输出
- `step5_canny.png`:**清爽的黑底白线**——单像素、连通、干净

差距一目了然——**中间的 NMS + 双阈值 + 滞后追踪就是把前者打磨成后者的"工艺"**。

</details>

### 练习 2:**low 阈值的滞后追踪威力**

固定 `high = 100`,把 `low` 依次设为 `99`(几乎相等)、`50`、`20`。看 3 张 edges 图。

<details>
<summary>👀 点开看答案</summary>

```rust
fn main() -> Result<(), Box<dyn std::error::Error>> {
    let gray = image::open("assets/photo.jpg")?.to_luma8();
    let blur = gaussian_blur_f32(&gray, 1.4);
    canny(&blur,  99.0, 100.0).save("low_99.png")?;
    canny(&blur,  50.0, 100.0).save("low_50.png")?;
    canny(&blur,  20.0, 100.0).save("low_20.png")?;
    Ok(())
}
```

**期望**:
- `low_99.png`:**只有强边**,弱边几乎全砍——"待定"区段几乎为零,滞后追踪没事干
- `low_50.png`:**主轮廓 + 部分弱边**——经典"刚刚好"
- `low_20.png`:**杂线变多**——20 太低,把噪点当待定一路传染进来

**结论**:`low` 控制"有多大胆量信任弱边"。**low 越小,胆子越大,假阳性越多**。

</details>

### 练习 3:**对纹理图(草地)跑 Canny 看烂掉**

找一张草地 / 地毯 / 头发的特写,跑标准参数 Canny。

<details>
<summary>👀 点开看答案</summary>

```rust
let edges = canny(&blur, 50.0, 100.0);
edges.save("grass_canny.png")?;
```

**期望**:**满图碎线**——每根草叶都是个边,根本没法用。

**对策(预告)**:
1. 加大 σ(把"草级别"细节先模糊掉)
2. 提高阈值(只留最强的边)
3. **或换思路**:对这种纹理,该用 9.x 章的"特征点 / 直方图描述子",不是边缘

**这就是 CV 工程师的现实**:没有万能算法,知道某个算法**什么时候不行** 比知道它什么时候行更重要。

</details>

## 下一节

下一节(6.3)讲**轮廓**——你这一节得到的是"白色像素的二值图",但**怎么把这些白像素变成"一个一个有顺序的物体边界点列"**?这样你就能算"周长、面积、是不是矩形",真正进入"测量 / 识别"的世界。
