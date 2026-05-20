# 13.1 LeNet / AlexNet / VGG / ResNet

## CNN 的三大组件

- **卷积层(Conv)**:可学习的 kernel,提取特征
- **池化层(Pool)**:Max/Avg,降维 + 平移不变性
- **全连接层(FC)**:最后的分类头

通用模式:`[Conv → BN → ReLU → (Pool)] × N → Flatten → FC → Softmax`。

## LeNet-5 (1998, LeCun)

最早能用的 CNN,识别支票上的手写数字。结构:

```text
Input 32x32 → Conv 6@5x5 → AvgPool → Conv 16@5x5 → AvgPool → FC 120 → FC 84 → 10
```

仅 ~6 万参数,今天还能学。

## AlexNet (2012, Krizhevsky)

ImageNet 冠军,引爆深度学习革命:

- 8 层(5 Conv + 3 FC)
- 第一次大规模用 ReLU 替代 Sigmoid
- 用 GPU 训练
- Dropout 正则化
- 6000 万参数

## VGG (2014, Oxford)

理念:**只用 3×3 卷积,但堆得很深**(16 / 19 层)。结构整齐易复用,VGG16 至今是教学模板。

参数量大(~138M),纯靠堆深度提精度,现在已被 ResNet 替代。

## ResNet (2015, He Kaiming)

革命性贡献:**残差连接(skip connection)**——`y = F(x) + x`。

直觉:与其让网络学完整映射,不如学"残差"。这让 100+ 层的网络可训练,ImageNet Top-5 误差降到 3.57%(超过人类)。

```text
Block:  x ──┬──> Conv 3x3 ──> BN ──> ReLU ──> Conv 3x3 ──> BN ──> + ──> ReLU
            └──────────────────────────────────────────────────────┘
```

ResNet-18 / 50 / 101 是后续视觉任务的"骨干网"基线。

## 演化路线图

```text
LeNet (1998)
   │  数据少,规则化少
AlexNet (2012)  +ReLU +Dropout +GPU
   │
VGG (2014)  堆 3x3
   │
GoogLeNet (2014)  Inception 多分支
   │
ResNet (2015)  残差连接 ★ 转折点
   │
DenseNet / SENet / EfficientNet / RegNet ...
   │
ConvNeXt (2022) 把 Transformer 设计搬回 CNN
```

## 经验法则

- **不要从零设计骨干**:用 ResNet-50 / EfficientNet / ConvNeXt 预训练权重起步
- **小数据集**:小模型(ResNet-18)+ 强数据增强
- **大数据 / 高精度**:大模型 + 长训练 + 蒸馏
- **边缘部署**:MobileNet、ShuffleNet、GhostNet

## 关键技巧

- **BatchNorm**:每层后归一化,加速收敛,缓解梯度问题
- **GroupNorm / LayerNorm**:小 batch 或 Transformer 时代用
- **Weight Decay**:别忘了加,~1e-4
- **Label Smoothing**:CE 时把 hard label 软化
