# 20.1 ONNX Runtime / TensorRT / OpenVINO / NCNN

## 主流推理引擎对比

| 引擎 | 厂商 | 强项 | 短板 | 典型场景 |
|------|------|------|------|---------|
| **ONNX Runtime** | 微软 | 跨平台、统一格式、生态广 | 极致性能不及专用引擎 | 通用、云端/边缘混合 |
| **TensorRT** | NVIDIA | NVIDIA GPU 上**最快** | 仅限 NVIDIA、调优复杂 | 高吞吐 GPU 服务、自动驾驶 |
| **OpenVINO** | Intel | Intel CPU/iGPU/VPU 优化 | 仅 Intel | 工控机、x86 边缘 |
| **NCNN / MNN / TNN** | 腾讯/阿里 | ARM 手机端轻量极致 | 模型转换坑多 | 移动 App |
| **CoreML** | Apple | Apple 芯片原生 | 仅 macOS/iOS | iPhone/Mac App |
| **TFLite** | Google | 移动端、Edge TPU | TF 系生态封闭 | Android 端 |

## ONNX 是事实标准

PyTorch / TensorFlow / PaddlePaddle 训练完都能导出 ONNX。**ONNX = "模型界的 PDF"**。

```python
# PyTorch 导出
torch.onnx.export(model, dummy_input, "model.onnx",
                  opset_version=17, dynamic_axes={'images': {0: 'batch'}})
```

## ExecutionProvider 概念

ONNX Runtime 把"模型描述"和"实际算子实现"分开:

```text
ONNX 模型
   ↓
ONNX Runtime (调度)
   ├── CPUExecutionProvider          (默认)
   ├── CUDAExecutionProvider         (NVIDIA GPU)
   ├── TensorrtExecutionProvider     (TRT 加速)
   ├── OpenVINOExecutionProvider     (Intel)
   ├── CoreMLExecutionProvider       (Apple)
   ├── DirectMLExecutionProvider     (Windows / 任意 GPU)
   └── ROCmExecutionProvider         (AMD)
```

**同一份 Rust 代码**只换 EP,就能在不同平台获得"接近原生引擎"的速度。这就是选 `ort` 的原因。

## 量化:让模型变小变快

| 量化类型 | 精度损失 | 速度 |
|---------|---------|------|
| FP32 → FP16 | ~0% | 1.5~2× |
| FP32 → INT8(PTQ 静态量化) | 0.5~2% | 2~4× |
| QAT(量化感知训练) | < 0.5% | 同上 |

工业边缘部署几乎必做 FP16,精度允许就上 INT8。

```python
# ORT 自带 PTQ 工具
from onnxruntime.quantization import quantize_static, CalibrationDataReader, QuantType
quantize_static("model.onnx", "model.int8.onnx",
                calibration_data_reader=reader, quant_format=QuantFormat.QDQ)
```

## 模型瘦身 SOP

```text
1. 训练好的 .pt / .pdparams
2. 导出 ONNX (opset 17+)
3. onnxsim 简化(去掉冗余算子)
4. (可选) FP16 / INT8 量化
5. 用目标 EP benchmark,选最快的
6. 写 Rust 服务装载
```

下一节看 Rust 端三个 runtime 怎么选。
