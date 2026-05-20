# 14.1 从 R-CNN 到 YOLO

## 两大流派

- **两阶段(Two-stage)**:先生成候选框,再分类。代表:R-CNN 系。**精度高,慢**。
- **一阶段(One-stage)**:直接一遍端到端。代表:SSD、YOLO、RetinaNet。**快,精度日渐追上**。

## R-CNN 系演化

- **R-CNN (2014)**:Selective Search 出 ~2000 候选框 → CNN 单独跑 → SVM 分类。慢得令人发指。
- **Fast R-CNN (2015)**:整图过一次 CNN,候选框在 feature map 上做 RoI Pooling。
- **Faster R-CNN (2015)**:用 RPN(Region Proposal Network)替代 Selective Search,真正端到端。
- **Mask R-CNN (2017)**:加上分割分支,顺手做实例分割。

## YOLO 系演化

YOLO = You Only Look Once。

- **YOLOv1 (2016)**:把图分成 7×7 格子,每格直接预测 bbox。
- **YOLOv3 (2018)**:多尺度 + Anchor Box,一统江湖。
- **YOLOv5 (2020)**:Ultralytics 出品,工程上完胜。
- **YOLOX / YOLOv7 / YOLOv8 / YOLOv9 / YOLO-NAS / YOLO-World / YOLOv11 ...**:每年都有新版本。

> 工业首选:**YOLOv8 / YOLO11**(Ultralytics)。理由:训练 SDK 成熟、易导出 ONNX/TensorRT、社区大、文档好。

## 评估指标

- **IoU(交并比)**:预测框和真实框的重叠度,> 0.5 算"对"
- **Precision / Recall**
- **AP(Average Precision)**:Precision-Recall 曲线下面积
- **mAP@0.5**:IoU 阈值 0.5 时所有类别的 AP 均值
- **mAP@0.5:0.95**:IoU 从 0.5 到 0.95 取均值,COCO 标准

## NMS(非极大值抑制)

模型会对同一物体输出多个高置信度框,需要去重:

```text
1. 按置信度排序所有框
2. 取最高分框 keep
3. 把和它 IoU > 0.5 的其他框删掉
4. 回到 2 直到列表空
```

YOLO 后处理必备步骤。

## 损失函数演进

- **Smooth L1 / IoU Loss / GIoU / CIoU / DIoU**:bbox 回归
- **Focal Loss**:解决类别不平衡(RetinaNet)
- **DFL**:YOLOv8 用的离散分布回归

## 数据准备

- **标注工具**:LabelImg、CVAT、Labelme、Roboflow
- **格式**:COCO json、YOLO txt、Pascal VOC xml
- **数据增强**:Mosaic、MixUp、随机翻转/缩放/HSV 抖动

## 工业实战要点

- **类别不平衡**:稀有类在 loss 里加权,或上采样
- **小目标**:增大输入分辨率、用 P2 head、切图推理(SAHI)
- **长尾**:难例挖掘 + 半监督
- **评估**:除了 mAP,业务侧关心**漏检率**(recall@FAR=0.001)

下一节我们用 Rust 把 YOLOv8 跑起来。
