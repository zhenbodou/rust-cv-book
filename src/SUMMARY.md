# Summary

[前言](./preface.md)
[如何使用本书](./how-to-read.md)

---

# 第一部分:基础与环境

- [第 1 章 计算机视觉概述](./part1/ch01-overview.md)
    - [1.1 什么是计算机视觉](./part1/ch01-1-what-is-cv.md)
    - [1.2 计算机视觉发展简史](./part1/ch01-2-history.md)
    - [1.3 典型应用场景](./part1/ch01-3-applications.md)
    - [1.4 为什么用 Rust 做 CV](./part1/ch01-4-why-rust.md)
- [第 2 章 Rust CV 开发环境](./part1/ch02-env.md)
    - [2.1 工具链与 Cargo 项目结构](./part1/ch02-1-toolchain.md)
    - [2.2 核心生态:image / imageproc / opencv / ort / candle / tch](./part1/ch02-2-ecosystem.md)
    - [2.3 第一个 Hello CV 程序](./part1/ch02-3-hello-cv.md)
- [第 3 章 数字图像基础](./part1/ch03-image-basics.md)
    - [3.1 像素、通道与颜色空间](./part1/ch03-1-pixel.md)
    - [3.2 图像的存储与读写](./part1/ch03-2-io.md)
    - [3.3 直方图与统计特性](./part1/ch03-3-histogram.md)

# 第二部分:经典图像处理

- [第 4 章 像素级操作](./part2/ch04-pixel-ops.md)
    - [4.1 灰度化与二值化](./part2/ch04-1-gray-binary.md)
    - [4.2 对比度、亮度与 Gamma 校正](./part2/ch04-2-contrast.md)
    - [4.3 直方图均衡化](./part2/ch04-3-hist-eq.md)
- [第 5 章 滤波与卷积](./part2/ch05-filter.md)
    - [5.1 卷积的本质](./part2/ch05-1-convolution.md)
    - [5.2 均值/高斯/中值滤波](./part2/ch05-2-blur.md)
    - [5.3 锐化与边缘增强](./part2/ch05-3-sharpen.md)
- [第 6 章 边缘与轮廓](./part2/ch06-edge.md)
    - [6.1 Sobel / Scharr / Laplacian](./part2/ch06-1-sobel.md)
    - [6.2 Canny 边缘检测](./part2/ch06-2-canny.md)
    - [6.3 轮廓提取与多边形拟合](./part2/ch06-3-contour.md)
- [第 7 章 形态学操作](./part2/ch07-morph.md)
- [第 8 章 几何变换](./part2/ch08-geometry.md)
    - [8.1 平移、旋转、缩放、仿射](./part2/ch08-1-affine.md)
    - [8.2 透视变换与文档矫正](./part2/ch08-2-perspective.md)

# 第三部分:特征与匹配

- [第 9 章 角点与关键点](./part3/ch09-keypoint.md)
    - [9.1 Harris 角点](./part3/ch09-1-harris.md)
    - [9.2 SIFT / SURF / ORB 概述](./part3/ch09-2-sift-orb.md)
- [第 10 章 特征匹配与图像拼接](./part3/ch10-matching.md)
- [第 11 章 模板匹配与 Hough 变换](./part3/ch11-template-hough.md)

# 第四部分:深度学习与现代 CV

- [第 12 章 神经网络基础](./part4/ch12-nn-basics.md)
    - [12.1 感知机到 MLP](./part4/ch12-1-mlp.md)
    - [12.2 反向传播直觉](./part4/ch12-2-backprop.md)
    - [12.3 用 candle 写第一个网络](./part4/ch12-3-candle-mlp.md)
- [第 13 章 卷积神经网络 (CNN)](./part4/ch13-cnn.md)
    - [13.1 LeNet / AlexNet / VGG / ResNet](./part4/ch13-1-classics.md)
    - [13.2 用 candle 训练 MNIST/CIFAR](./part4/ch13-2-train.md)
- [第 14 章 目标检测](./part4/ch14-detection.md)
    - [14.1 从 R-CNN 到 YOLO](./part4/ch14-1-rcnn-yolo.md)
    - [14.2 Rust 部署 YOLOv8 (ONNX Runtime)](./part4/ch14-2-yolo-ort.md)
- [第 15 章 图像分割](./part4/ch15-segmentation.md)
    - [15.1 语义分割与实例分割](./part4/ch15-1-semantic.md)
    - [15.2 U-Net / Mask R-CNN / SAM](./part4/ch15-2-unet-sam.md)
- [第 16 章 人脸与姿态](./part4/ch16-face-pose.md)
- [第 17 章 OCR 与文字识别](./part4/ch17-ocr.md)
- [第 18 章 视频与目标跟踪](./part4/ch18-video-tracking.md)
- [第 19 章 三维视觉与 SLAM 入门](./part4/ch19-3d-slam.md)

# 第五部分:工程化与企业级开发

- [第 20 章 模型推理引擎选型](./part5/ch20-runtime.md)
    - [20.1 ONNX Runtime / TensorRT / OpenVINO / NCNN](./part5/ch20-1-engines.md)
    - [20.2 Rust 中的 ort/tract/candle 对比](./part5/ch20-2-rust-runtime.md)
- [第 21 章 高性能图像流水线](./part5/ch21-pipeline.md)
    - [21.1 多线程与 SIMD](./part5/ch21-1-simd.md)
    - [21.2 GPU 加速 (wgpu / cuda)](./part5/ch21-2-gpu.md)
    - [21.3 零拷贝与内存池](./part5/ch21-3-zero-copy.md)
- [第 22 章 视频流接入](./part5/ch22-video-stream.md)
    - [22.1 RTSP / GB28181 / WebRTC](./part5/ch22-1-rtsp.md)
    - [22.2 GStreamer / FFmpeg Rust 绑定](./part5/ch22-2-ffmpeg.md)
- [第 23 章 服务化与微服务架构](./part5/ch23-service.md)
    - [23.1 axum + tonic 构建 CV 微服务](./part5/ch23-1-axum-tonic.md)
    - [23.2 任务队列与异步推理](./part5/ch23-2-queue.md)
    - [23.3 多模型调度与 GPU 共享](./part5/ch23-3-scheduler.md)
- [第 24 章 部署、监控与可观测性](./part5/ch24-deploy.md)
    - [24.1 容器化与 K8s](./part5/ch24-1-k8s.md)
    - [24.2 Prometheus + Grafana 指标](./part5/ch24-2-metrics.md)
    - [24.3 模型版本管理与 A/B](./part5/ch24-3-mlops.md)
- [第 25 章 数据闭环与标注平台](./part5/ch25-data-loop.md)

# 第六部分:企业级实战项目

- [实战 1:工业产品缺陷检测系统](./projects/p01-defect.md)
- [实战 2:智慧园区周界入侵告警](./projects/p02-perimeter.md)
- [实战 3:停车场车牌识别 (LPR)](./projects/p03-lpr.md)
- [实战 4:零售货架商品盘点](./projects/p04-retail.md)
- [实战 5:医学影像辅助诊断 Demo](./projects/p05-medical.md)
- [实战 6:无人机航拍目标检测](./projects/p06-drone.md)
- [实战 7:文档智能 OCR 平台](./projects/p07-ocr-platform.md)
- [实战 8:实时人流统计与热力图](./projects/p08-people-count.md)

---

[附录 A:常用 Rust CV crate 速查](./appendix/a-crates.md)
[附录 B:数学基础(线代/概率/优化)](./appendix/b-math.md)
[附录 C:面试常见问题与项目经验组织](./appendix/c-interview.md)
[结语](./epilogue.md)
