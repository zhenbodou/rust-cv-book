# 如何使用本书

## 阅读路径

本书六部分,建议按顺序读。但如果你已经有基础,可以选读:

- **完全零基础**:从前言一路读到底,所有代码都跟着敲。
- **会 Python CV、想转 Rust**:跳过第一部分理论,从第 2 章环境直接到第二部分。
- **CV 算法熟悉、要做工程化**:重点读第五、六部分。
- **准备面试**:精读第六部分实战项目 + 附录 C。

## 代码约定

- 所有示例 Rust 版本 ≥ 1.75,使用 edition = "2021"。
- 推理引擎默认 `ort` (ONNX Runtime),训练演示用 `candle`,经典 CV 用 `image` + `imageproc`,需要完整 OpenCV 能力时用 `opencv` crate。
- 章节代码仓建议结构:

```text
cv-book-code/
├── Cargo.toml          # workspace
├── crates/
│   ├── ch04-pixel/
│   ├── ch05-filter/
│   └── ...
└── assets/             # 测试图片/视频/模型
```

`Cargo.toml` workspace 模板:

```toml
[workspace]
members = ["crates/*"]
resolver = "2"

[workspace.dependencies]
image = "0.25"
imageproc = "0.25"
ndarray = "0.16"
anyhow = "1"
thiserror = "2"
tracing = "0.1"
tracing-subscriber = "0.3"
ort = { version = "2.0.0-rc.10", features = ["load-dynamic"] }
candle-core = "0.9"
candle-nn = "0.9"
tokio = { version = "1", features = ["full"] }
```

## 学习节奏建议

- 每章预计 1.5~3 小时,含动手。
- 实战项目每个安排一个周末。
- 不要"先把书翻完再动手",**敲不出代码 = 没学会**。

## 资源

- 测试图片:本书使用公开数据集(COCO、VOC、Kvasir、PCB-Defect 等),每章会标注来源。
- 模型:全部从 HuggingFace / 官方 GitHub 下载,统一转 ONNX。
- 答疑:遇到问题先看附录 A 速查,再 google 报错信息原文。
