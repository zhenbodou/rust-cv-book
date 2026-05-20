# 1.4 为什么用 Rust 做 CV

## 业界现状

打开任何一个 CV 团队的代码仓,你大概会看到:

- 算法研究:**Python + PyTorch**
- 部署推理:**C++ + TensorRT / ONNX Runtime / OpenVINO**
- 业务服务:**Go / Java / Python**

Python 训练、C++ 部署是过去十年的事实标准。那 Rust 的位置在哪儿?

## Rust 在 CV 工程的三个甜区

### 1. 替代 C++ 做高性能推理服务

C++ 的痛点:内存安全靠程序员、构建系统复杂(CMake、vcpkg、conan)、跨平台编译麻烦。
Rust 的优势:**同等性能 + 内存安全 + Cargo 一把梭**。

实测案例:同一个 YOLOv8 ONNX 模型,Rust + ort 包装的服务,**P99 延迟比 Python FastAPI + onnxruntime 低 30%~50%**,内存占用低一半,二进制 30MB 静态部署。

### 2. 边缘 / 嵌入式

工业相机、AGV、机器人、无人机上常用 ARM 工控机,资源紧张。

- Python 解释器 + 包动辄 500MB
- C++ 需要交叉编译工具链
- **Rust 一行 `cargo build --target=aarch64-unknown-linux-gnu` 搞定,产物是单个静态二进制**

### 3. 多路视频流并发处理

8 路、16 路、64 路 RTSP 流接入,需要大量异步 I/O + 多线程编解码 + 推理调度。

Rust 的 `tokio` + `Send/Sync` 编译期保证,让你**不可能写出数据竞争**。Python 的 GIL 这里直接退场。

## Rust CV 生态当前状态(2026)

| 领域 | 主力 crate | 成熟度 |
|------|-----------|--------|
| 图像 IO/基础处理 | `image`, `imageproc` | ⭐⭐⭐⭐⭐ |
| OpenCV 绑定 | `opencv` | ⭐⭐⭐⭐ |
| ONNX 推理 | `ort` (pyke), `tract` | ⭐⭐⭐⭐⭐ / ⭐⭐⭐⭐ |
| 深度学习训练 | `candle` (HF), `tch` (libtorch) | ⭐⭐⭐⭐ |
| 视频 | `ffmpeg-next`, `gstreamer-rs` | ⭐⭐⭐⭐ |
| GPU 通用计算 | `wgpu`, `cudarc`, `cust` | ⭐⭐⭐⭐ |
| 多维数组 | `ndarray` | ⭐⭐⭐⭐⭐ |
| Web 服务 | `axum`, `tonic` | ⭐⭐⭐⭐⭐ |

结论:**做训练去 Python,做部署/服务/边缘来 Rust,目前是最优组合**。

## Rust 不擅长的部分

诚实说,Rust 在这些场景不如 Python:

- 算法快速试错、Notebook 探索
- 训练大模型(分布式训练生态不如 PyTorch)
- 学术研究复现(论文代码全是 Python)

本书的策略:**算法理解用伪代码或 Python 直觉,所有工程实现用 Rust**。

## 学习曲线提示

如果你是 Python 转过来的:

- 借用/生命周期初看劝退,坚持一周就过去了
- `Result` / `?` 是好东西,会让你的代码比 Python 健壮十倍
- 不要试图把 Rust 写成 Python,拥抱 type-driven 设计

下一章我们搭建开发环境。
