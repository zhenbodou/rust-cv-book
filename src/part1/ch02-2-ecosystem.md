# 2.2 核心生态:image / imageproc / opencv / ort / candle / tch

本节速览全书会反复用到的 6 个 crate。

## image — 图像 IO 与基础操作

最基础的纯 Rust 图像库,支持 PNG/JPEG/BMP/TIFF/WebP 等。

```rust
use image::{open, GrayImage, RgbImage};

fn main() -> anyhow::Result<()> {
    let img = open("assets/lena.png")?.to_rgb8();
    println!("{}x{}", img.width(), img.height());
    img.save("out.png")?;
    Ok(())
}
```

特点:纯 Rust,无系统依赖。**适合做基础读写、像素级遍历**。

## imageproc — 经典图像处理

在 image 之上提供卷积、滤波、边缘、几何变换、绘制等。

```rust
use imageproc::edges::canny;
let edges = canny(&gray, 50.0, 100.0);
```

**适合**:第二、三部分的经典图像处理章节。

## opencv — 完整能力

Rust 对 OpenCV C++ API 的绑定,功能最全(KCF 跟踪、ArUco、calib3d 标定都有)。代价是要装 OpenCV 系统库。

```rust
use opencv::{prelude::*, imgcodecs, imgproc};
let img = imgcodecs::imread("a.png", imgcodecs::IMREAD_COLOR)?;
let mut gray = Mat::default();
imgproc::cvt_color(&img, &mut gray, imgproc::COLOR_BGR2GRAY, 0)?;
```

**适合**:相机标定、SLAM、复杂经典算法。

## ort — ONNX Runtime 的 Rust 绑定

业界事实标准的推理引擎,支持 CPU、CUDA、TensorRT、CoreML、DirectML。

```rust
use ort::{Session, inputs};
let session = Session::builder()?.commit_from_file("yolov8n.onnx")?;
let outputs = session.run(inputs!["images" => input_tensor]?)?;
```

**适合**:把 PyTorch 训练的模型部署到生产。**本书部署章节几乎全用它**。

## candle — Hugging Face 的 Rust 深度学习框架

纯 Rust 的小型框架,支持训练和推理,自带 LLM/Stable Diffusion 实现。

```rust
use candle_core::{Device, Tensor};
let dev = Device::cuda_if_available(0)?;
let x = Tensor::randn(0f32, 1., (1, 3, 224, 224), &dev)?;
```

**适合**:轻量训练、想把整个 AI 链路都用 Rust 实现的场景。

## tch — libtorch 绑定

PyTorch C++ 后端的 Rust 绑定,**能直接加载 .pt 模型**。

```rust
use tch::{CModule, Tensor};
let model = CModule::load("model.pt")?;
let out = model.forward_ts(&[input])?;
```

**适合**:研究侧 PyTorch 模型直接搬到 Rust 服务里。代价是依赖 libtorch(几百 MB)。

## 选型决策树

```text
要做的事
├── 读写图、像素操作          → image
├── 经典 CV(滤波/边缘/形态学)→ imageproc
├── 标定/SLAM/复杂经典算法    → opencv
├── 部署 ONNX 模型            → ort           ★ 默认选这个
├── 直接加载 PyTorch .pt      → tch
└── 纯 Rust 全栈 / 训练       → candle
```

下一节我们写第一个 Hello CV。
