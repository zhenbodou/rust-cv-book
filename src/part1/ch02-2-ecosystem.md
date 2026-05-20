# 2.2 核心生态:image / imageproc / opencv / ort / candle / tch

## 先讲个故事

你想用 Rust 做点 CV 的事。打开 [crates.io](https://crates.io) 一搜——"image"、"imageproc"、"opencv"、"ort"、"candle"、"tch"……六七个名字砸在脸上,每个都说自己能"处理图像"。**到底用哪个?**

这一节就是回答这个问题。我们先**不写代码**,只看清楚:每个 crate 解决什么问题、不用它会怎样、什么场景非它不可。看完这节,你以后选 crate 就像点菜——知道自己饿在哪,直接点对的那道。

> 💡 **第一次读这节,你只需要记住一件事**:**Part 1–3 几乎只用 `image` + `imageproc` 两个**。其他 4 个名字现在听过有印象就行,等到 Part 4(深度学习)、Part 3 后段(特征匹配)用到时再回来查。

---

## 1️⃣ `image` —— 读图写图,纯 Rust 不依赖系统

**它解决的问题**:你电脑里一张 `cat.jpg`,Rust 怎么把它变成内存里的数字矩阵?写完之后又怎么存回 PNG?

**不用它会怎样**:你得自己写 JPEG / PNG 解码器——那是几千行二进制位运算的活儿,劝退 99% 的人。

```toml
# Cargo.toml
[dependencies]
image = "0.25"
```

```rust
use image::open;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let img = open("cat.jpg")?.to_rgb8();      // 读 jpg → RGB 矩阵
    println!("尺寸 {}x{}", img.width(), img.height());
    img.save("cat_copy.png")?;                  // 存成 png
    Ok(())
}
```

**特点**:
- ✅ 纯 Rust,**没有系统依赖**(不用装任何 C 库),`cargo build` 一键过。
- ✅ 跨平台,Windows / Mac / Linux 行为一致。
- ❌ 算法只有最基础的(resize、crop、灰度化),**没有滤波、边缘、轮廓**这些。

> 一句话:**你的图像 IO 总司令**。Part 1–3 每个例子开头那行 `image::open(...)` 都是它。

---

## 2️⃣ `imageproc` —— 经典 CV 算法库

**它解决的问题**:`image` 只能读写,但你想做"高斯模糊"、"Canny 边缘"、"画个矩形框"。

**不用它会怎样**:你要么自己造轮子(Part 2 我们偶尔会手写一遍练习,但生产代码不会),要么换 OpenCV(系统依赖很重)。

```toml
[dependencies]
image = "0.25"
imageproc = "0.25"      # 必须和 image 大版本对齐
```

```rust
use image::open;
use imageproc::edges::canny;

let gray = open("cat.jpg")?.to_luma8();        // 灰度图
let edges = canny(&gray, 50.0, 100.0);          // Canny 边缘
edges.save("edges.png")?;
```

**特点**:
- ✅ 还是**纯 Rust 没系统依赖**,和 `image` 配一对刚刚好。
- ✅ 涵盖经典 CV 80% 的算法:卷积、滤波、形态学、Sobel、Canny、Hough、连通域……
- ❌ **没有现代特征匹配**(SIFT / ORB / FLANN 这些)——那部分 Part 3 会借 `opencv`。
- ❌ **没有相机标定 / SLAM**——那块也得 `opencv`。

> 一句话:**Part 2 整章的主角**。本书前 3 部分大约 80% 的代码用它。

---

## 3️⃣ `opencv` —— 大杀器,代价是装系统库

**它解决的问题**:`imageproc` 没有的——SIFT/ORB 特征匹配、相机标定、SLAM 工具、ArUco 二维码、KCF 跟踪……几乎所有"经典 CV 教材里出现过但没人想再写一遍"的东西。

**不用它会怎样**:Part 3 ch10(特征匹配)和后面的 SLAM 章节,你只能自己用纯 Rust 实现 SIFT(博士论文级工作量)。

```bash
# macOS
brew install opencv

# Ubuntu/Debian
sudo apt install libopencv-dev clang libclang-dev

# Windows: 用 vcpkg 或下载预编译版,坑比较多,本书 ch10 会详细带你装
```

```toml
[dependencies]
opencv = "0.92"
```

```rust
use opencv::{prelude::*, imgcodecs, imgproc, core::Mat};

let img = imgcodecs::imread("a.png", imgcodecs::IMREAD_COLOR)?;
let mut gray = Mat::default();
imgproc::cvt_color(&img, &mut gray, imgproc::COLOR_BGR2GRAY, 0)?;
```

**特点**:
- ✅ 功能**最全**,业界 20 年积累的 CV 算法基本都有。
- ❌ **依赖系统装的 OpenCV C++ 库**——首次配置会折腾半小时到一天不等。
- ❌ API 是 C++ 风味的,在 Rust 里写起来啰嗦(到处 `&mut Mat::default()`)。
- ⚠️ **OpenCV 默认是 BGR 通道顺序,不是 RGB**——和 `image` 互转时要 swap 通道,这是新手最容易踩的坑。

> 一句话:**Part 3 ch10 起会用到**。在那之前你**完全不用装它**。

---

## 4️⃣ `ort` —— 跑 ONNX 模型的引擎

**它解决的问题**:别人用 PyTorch 训练好了一个 YOLO,导出成 `yolov8n.onnx`。你想在 Rust 里加载它、喂图进去、拿结果出来。

**不用它会怎样**:你得用 Python 起一个 HTTP 服务给 Rust 调——多一个进程、多一份 GIL 麻烦、生产环境部署多一层依赖。

```toml
[dependencies]
ort = "2.0.0-rc.4"
```

```rust
use ort::{Session, inputs};

let session = Session::builder()?.commit_from_file("yolov8n.onnx")?;
let outputs = session.run(inputs!["images" => input_tensor]?)?;
```

**特点**:
- ✅ **业界部署事实标准**。微软维护的 ONNX Runtime,Rust 绑定就是 `ort`。
- ✅ 后端可切:CPU / CUDA / TensorRT / CoreML / DirectML / OpenVINO,**写一份 Rust 代码,云上 GPU、Mac M 芯片、Windows 笔记本都能跑**。
- ❌ 不能训练,只做推理(inference,只前向传播)。

> 一句话:**Part 4 部署章节的主力**。Part 1–3 不用。

---

## 5️⃣ `candle` —— Hugging Face 的纯 Rust 深度学习框架

**它解决的问题**:你不想要 PyTorch / Python,**想用纯 Rust 训练 + 推理**一个模型。或者想把 LLaMA、Stable Diffusion 直接嵌进 Rust 服务里。

```rust
use candle_core::{Device, Tensor};

let dev = Device::cuda_if_available(0)?;
let x = Tensor::randn(0f32, 1., (1, 3, 224, 224), &dev)?;
```

**特点**:
- ✅ Hugging Face 出品,**纯 Rust,无 Python 依赖**。
- ✅ 自带 LLaMA / Mistral / Stable Diffusion / Whisper 实现。
- ❌ 生态比 PyTorch 小 100 倍,新模型出来不一定有人写 candle 版本。

> 一句话:**Part 4 我们用它训一个 MNIST**。现在不用关心。

---

## 6️⃣ `tch` —— libtorch 的 Rust 绑定

**它解决的问题**:你想**直接加载 PyTorch 的 `.pt` 文件**,不经过 ONNX 转换。

```rust
use tch::CModule;
let model = CModule::load("model.pt")?;
```

**特点**:
- ✅ 能直接吃 PyTorch 模型,科研侧到生产侧切换最丝滑。
- ❌ 依赖 libtorch(几百 MB),容器镜像会胖一圈。
- ❌ libtorch 版本和 `tch` 版本要严格对齐,踩坑常见。

> 一句话:**少数研究型项目用**。本书提一下,实际不重点用。

---

## 选型决策树:你只需要会读这一张图

```text
你想做的事
│
├── 读图、写图、resize、crop ─────────→ image                  ★ 几乎每章都用
│
├── 滤波、边缘、形态学、卷积 ────────→ image + imageproc       ★ Part 2 主力
│
├── SIFT / ORB / 特征匹配 ───────────→ opencv                  (Part 3 ch10 起)
├── 相机标定 / SLAM ─────────────────→ opencv                  (Part 4 后期)
│
├── 部署训练好的 YOLO / ResNet ───→ ort                     ★ Part 4-5 主力
├── 直接加载 .pt 文件 ──────────────→ tch
│
└── 想用纯 Rust 训练 / 跑 LLM ────→ candle
```

## 一张总图记住所有

| crate | 解决什么 | 系统依赖 | 本书首次出现 |
|---|---|---|---|
| **image** | 图像 IO、基础变换 | 无 | ch01-1(已经用过了) |
| **imageproc** | 经典 CV 算法 | 无 | ch01-2(Canny demo) |
| **opencv** | 全能,SIFT/SLAM/标定 | 装 OpenCV C++ | Part 3 ch10 |
| **ort** | ONNX 模型推理 | 自动下载 ONNX Runtime | Part 4 ch14 |
| **candle** | 纯 Rust 训练+推理 | 无(可选 CUDA) | Part 4 ch12 |
| **tch** | 加载 PyTorch .pt | 装 libtorch | Part 4 选讲 |

## 小练习:看清"两个 crate 怎么协作"

下面这段代码组合了 `image` + `imageproc`:`image` 负责读写,`imageproc` 负责算法。猜一猜运行后 `out.png` 长什么样,然后跑一下验证。

```rust
// Cargo.toml
// [dependencies]
// image = "0.25"
// imageproc = "0.25"

use image::open;
use imageproc::filter::gaussian_blur_f32;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let img = open("cat.jpg")?.to_rgb8();           // image 读图
    let blurred = gaussian_blur_f32(&img, 5.0);     // imageproc 模糊
    blurred.save("out.png")?;                        // image 写图
    Ok(())
}
```

<details>
<summary>👀 点开看答案 / 期望输出</summary>

`out.png` 是一张**很糊**的猫——所有边都软掉了,像隔着毛玻璃看。

为什么?`gaussian_blur_f32(&img, 5.0)` 里的 `5.0` 是高斯模糊的标准差(sigma)。sigma 越大,糊得越厉害。

**继续玩**:
- 把 `5.0` 改成 `0.5` —— 几乎看不出变化(轻微去噪)。
- 把 `5.0` 改成 `15.0` —— 整张图变成马赛克色块。

> 这就是"image 读 → imageproc 改 → image 存"的标准三段式,本书 200+ 段代码都长这样。

</details>

## 下一节做什么

下一节(2.3 Hello CV)我们把这套组合**真的串起来跑一遍**:读猫 → 灰度 → 模糊 → 边缘 → 存 4 张图。**所有后续章节的代码骨架就是它。**
