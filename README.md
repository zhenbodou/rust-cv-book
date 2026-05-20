# Rust 计算机视觉实战:从入门到企业级专家

一本面向 Rust 开发者的计算机视觉系统学习手册,涵盖基础理论、经典算法、深度学习、企业级工程化与实战项目。

> **在线阅读**:<https://zhenbodou.github.io/rust-cv-book/>

## 内容结构

- **Part 1 基础**:CV 概述、Rust CV 环境、数字图像基础
- **Part 2 经典图像处理**:像素操作、滤波卷积、边缘轮廓、形态学、几何变换
- **Part 3 特征匹配**:Harris/SIFT/ORB、特征匹配、模板匹配、Hough
- **Part 4 深度学习 CV**:NN 基础、CNN、目标检测(YOLOv8 + ort)、分割、人脸姿态、OCR、视频跟踪、3D/SLAM
- **Part 5 工程化**:推理引擎、SIMD/GPU/零拷贝、视频流接入、axum+tonic 微服务、K8s/监控/MLOps、数据闭环
- **Part 6 实战**:8 个企业级项目(工业质检、周界入侵、车牌识别、零售盘点、医学影像、无人机巡检、OCR 平台、人流统计)
- **附录**:Rust CV crate 速查、数学基础、面试与项目讲法

## 本地构建

```bash
cargo install mdbook
mdbook serve --open
```

## 部署

每次推送到 `main` 分支,GitHub Actions 会自动构建并发布到 GitHub Pages。

## License

MIT
