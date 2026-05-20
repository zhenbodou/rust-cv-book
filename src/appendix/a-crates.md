# 附录 A:常用 Rust CV crate 速查

## 图像 IO 与基础处理

| Crate | 用途 |
|-------|------|
| `image` | PNG/JPEG/BMP/TIFF/WebP 读写,基础 resize/crop |
| `imageproc` | 滤波、形态学、边缘、几何变换、绘制 |
| `fast_image_resize` | SIMD 加速的高质量缩放(比 `image` 快 3~5×) |
| `img_hash` | pHash / dHash / aHash 图像去重 |
| `kornia-rs` | 类 PyTorch 风格的 GPU 图像处理(实验) |
| `dicom-object` / `dicom-pixeldata` | DICOM 医学影像 |
| `tiff` | 大幅 TIFF / BigTIFF |

## 推理引擎

| Crate | 用途 |
|-------|------|
| `ort` (pyke) | ONNX Runtime 绑定,**部署首选** |
| `tract-onnx` / `tract-tflite` | 纯 Rust 推理,嵌入式 |
| `candle-core` / `candle-nn` / `candle-transformers` | HF 全 Rust 框架,训练+推理 |
| `tch` | libtorch 绑定,直接装载 .pt |
| `burn` | 全 Rust 训练框架,后起之秀 |
| `cudarc` | CUDA Driver API 直连 |
| `cust` | CUDA Runtime 高层封装 |
| `wgpu` | 跨平台 GPU(Vulkan/Metal/DX12) |

## OpenCV 与传统 CV

| Crate | 用途 |
|-------|------|
| `opencv` | OpenCV C++ 绑定,功能最全 |
| `nalgebra` | 线代,矩阵 / 向量 / 几何 |
| `ndarray` | NumPy 风格多维数组 |
| `kiddo` | KD-Tree(点云、最近邻) |
| `pathfinding` | 匈牙利算法、A*、最大流 |

## 视频与流

| Crate | 用途 |
|-------|------|
| `ffmpeg-next` | FFmpeg 绑定,RTSP/MP4/RTMP |
| `gstreamer` | GStreamer 绑定,管线丰富 |
| `webrtc` | 纯 Rust WebRTC |
| `retina` | 纯 Rust RTSP 客户端(无 FFmpeg 依赖) |

## 服务化

| Crate | 用途 |
|-------|------|
| `axum` | HTTP 服务 |
| `tonic` | gRPC |
| `tower` / `tower-http` | 中间件(超时、限流、压缩) |
| `tokio` | 异步运行时 |
| `async-nats` / `lapin` / `rdkafka` | MQ |
| `redis` | Redis 客户端 |
| `qdrant-client` / `milvus-rs` | 向量数据库 |

## 数据库

| Crate | 用途 |
|-------|------|
| `sqlx` | 编译期检查的 SQL |
| `sea-orm` / `diesel` | ORM |
| `mongodb` | MongoDB |

## 序列化与配置

| Crate | 用途 |
|-------|------|
| `serde` / `serde_json` / `bincode` / `rmp-serde` | 序列化 |
| `config` / `figment` | 配置 |
| `clap` | 命令行 |

## 可观测性

| Crate | 用途 |
|-------|------|
| `tracing` / `tracing-subscriber` | 结构化日志 |
| `metrics` / `metrics-exporter-prometheus` | Prometheus 指标 |
| `opentelemetry` / `tracing-opentelemetry` | 分布式追踪 |
| `sentry` | 异常上报 |

## 测试与基准

| Crate | 用途 |
|-------|------|
| `criterion` | 基准测试 |
| `proptest` | 属性测试 |
| `insta` | 快照测试 |
| `mockall` | mock |

## 工具脚手架

| Crate | 用途 |
|-------|------|
| `anyhow` / `thiserror` | 错误处理 |
| `rayon` | 数据并行 |
| `crossbeam` | 无锁队列、scoped thread |
| `dashmap` | 并发 HashMap |
| `parking_lot` | 更快的 Mutex |
| `bytemuck` | 安全 transmute |
| `uuid` | UUID |
| `chrono` / `time` | 时间 |

## 选型黄金组合(本书推荐)

```toml
# Cargo.toml workspace.dependencies
image = "0.25"
imageproc = "0.25"
ndarray = "0.16"
nalgebra = "0.33"
ort = { version = "2.0.0-rc.10", features = ["load-dynamic"] }
candle-core = "0.9"
opencv = "0.93"
ffmpeg-next = "7"
tokio = { version = "1", features = ["full"] }
axum = "0.8"
tonic = "0.12"
sqlx = { version = "0.8", features = ["postgres", "runtime-tokio", "tls-rustls"] }
serde = { version = "1", features = ["derive"] }
anyhow = "1"
thiserror = "2"
tracing = "0.1"
tracing-subscriber = "0.3"
metrics = "0.24"
metrics-exporter-prometheus = "0.16"
rayon = "1"
```
