# 20.2 Rust 中的 ort / tract / candle 对比

Rust 端三选一,各有定位。

## ort (pyke/ort)

ONNX Runtime 的 Rust 绑定,**本书默认推荐**。

优点:
- 直接复用 ONNX Runtime 全部 EP(CPU/CUDA/TRT/CoreML/...)
- API 稳定,2.x 已 release-quality
- 性能 = 原生 ONNX Runtime ≈ 业内最强

缺点:
- 需要系统装 onnxruntime 共享库(`load-dynamic` 模式)或静态链接(`download-binaries`)
- 二进制略大(~50MB,带 CUDA 几百 MB)

```toml
ort = { version = "2.0.0-rc.10", features = ["load-dynamic", "cuda", "tensorrt"] }
```

## tract (sonos/tract)

**纯 Rust** 的推理引擎,索尼出品。

优点:
- 零 C/C++ 依赖,**真正单二进制部署**
- 嵌入式友好(ARM Cortex-M 都能跑小模型)
- 支持 ONNX、TensorFlow Lite、NNEF

缺点:
- CPU only,无 GPU 加速
- 大模型(YOLOv8 以上)性能不及 ort
- 算子覆盖不全,新模型可能跑不起来

```toml
tract-onnx = "0.21"
```

适合**嵌入式 / 极简部署**:

```rust
use tract_onnx::prelude::*;
let model = tract_onnx::onnx()
    .model_for_path("model.onnx")?
    .into_optimized()?
    .into_runnable()?;
let out = model.run(tvec!(input.into()))?;
```

## candle (huggingface/candle)

HF 出的纯 Rust 框架,**支持训练 + 推理**。

优点:
- 纯 Rust,API 像 PyTorch
- 自带 LLM、Stable Diffusion、Whisper 实现
- 支持 CUDA、Metal、CPU
- 适合需要"训练+部署一把梭"的全栈 Rust 项目

缺点:
- 算子还在快速演化
- 部分模型要手写实现(不像 ONNX 自动加载)
- 性能在某些算子上不及 ort

```toml
candle-core = "0.9"
candle-nn   = "0.9"
candle-transformers = "0.9"
```

## 决策表

| 场景 | 选谁 |
|------|------|
| 部署 PyTorch 训练的模型(主流情况) | **ort** |
| 嵌入式 / 单二进制 / 无 root | **tract** |
| 全 Rust + 想训练 / LLM / Diffusion | **candle** |
| 直接装载 .pt | **tch** |
| 极致性能、纯 NVIDIA | ort + TensorRT EP,或直接 cudarc + TRT 自写 |

## 性能基线参考(YOLOv8n, 640x640)

只作量级参考,具体看硬件。

| 引擎 / 平台 | 推理 (ms) |
|------------|----------|
| ort + CPU (i7-12700) | ~25 |
| ort + CUDA (RTX 3060) | ~6 |
| ort + TensorRT FP16 | ~2.5 |
| tract CPU | ~80 |
| candle CUDA | ~10 |
| OpenVINO (i7) | ~15 |

**结论**:本书后续工程章节默认用 `ort`,边缘极端场景演示 `tract`,训练演示用 `candle`。
