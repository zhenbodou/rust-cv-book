# 1.2 计算机视觉发展简史

了解历史不是为了考古,而是看清"我们今天用的方法是怎么演化出来的"。

## 1960s-1970s:萌芽

- **1959 年**:Hubel & Wiesel 发现猫视觉皮层的分层处理机制——这是后来 CNN 的生物学基础。
- **1966 年**:MIT 的"暑期视觉项目",Marvin Minsky 让一个研究生在暑假"解决视觉问题"——结果当然没解决,但开启了领域。
- **1970s**:Marr 三层理论。

## 1980s-1990s:特征工程时代

人们意识到"先提特征,再分类"是可行路径:

- **边缘检测**:Sobel (1968)、Canny (1986)。
- **角点**:Harris (1988)。
- **特征描述**:SIFT (1999)、SURF (2006)、ORB (2011)。
- **分类器**:SVM、AdaBoost、Random Forest。

代表作:Viola-Jones 人脸检测器(2001),用 Haar + AdaBoost,第一次让人脸检测能实时跑。

## 2000s:大数据萌动

- 数据集出现:Caltech-101 (2003)、PASCAL VOC (2005)、ImageNet (2009)。
- "数据驱动"取代"规则驱动"成为共识。

## 2012:ImageNet 时刻

**AlexNet** (Krizhevsky et al., 2012) 在 ImageNet 比赛上把 Top-5 错误率从 26% 拉到 15%。深度学习革命开始。

## 2012-2018:CNN 黄金期

- **VGG** (2014):告诉我们"深"很重要。
- **GoogLeNet/Inception** (2014):多尺度特征。
- **ResNet** (2015):残差连接,让 100+ 层可训练。
- **检测**:R-CNN → Fast/Faster R-CNN → SSD → YOLO 系列。
- **分割**:FCN → U-Net → Mask R-CNN。

## 2018-2022:Transformer 入侵

- **ViT** (2020):图像也可以用 Transformer。
- **DETR** (2020):检测也可以端到端 Transformer。
- **CLIP** (2021):图文对齐,开启多模态。

## 2022-至今:大模型与视觉基础模型

- **SAM** (2023):分割万物。
- **DINOv2 / CLIP / SigLIP**:视觉基础模型。
- **多模态大模型**:GPT-4V、Gemini、Qwen-VL,图像理解+对话。
- **生成式**:Stable Diffusion、SDXL、视频生成。

## 工程视角的演变

| 年代 | 主流工程方式 |
|------|-------------|
| ~2010 | OpenCV + 手工调参 |
| 2012-2018 | Caffe / TensorFlow + CNN |
| 2018-2022 | PyTorch + ONNX + 边缘部署 |
| 2022+ | 基础模型 + Prompt + LoRA 微调 + 推理优化 |

我们这本书会覆盖从经典到现代的全部工程实践。
