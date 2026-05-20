# 第 16 章 人脸与姿态

## 人脸识别四段式

```text
图像 → 人脸检测 → 关键点对齐 → 特征提取(embedding) → 比对/检索
```

### 1. 人脸检测

- 经典:Viola-Jones (Haar+AdaBoost)
- 现代:**RetinaFace / SCRFD / YuNet**(都有 ONNX 版)

### 2. 关键点(5/68/106/468 点)

把人脸"扶正"到标准姿态。5 点(双眼+鼻+嘴角)足够大多数应用。

### 3. 特征提取

主流:**ArcFace / CosFace** 训练的 ResNet-50,输出 512 维向量。同一个人 cosine 距离 > 0.5,不同人 < 0.3。

### 4. 比对

- 1:1 比对(刷脸支付):算一次 cosine
- 1:N 检索(门禁、布控):向量数据库(Milvus / Qdrant)

## Rust 部署 ArcFace

```rust
use ndarray::Array4;
use ort::{Session, inputs};

pub fn extract_embedding(session: &mut Session, aligned: &Array4<f32>) -> anyhow::Result<Vec<f32>> {
    let out = session.run(inputs!["input" => aligned.view()]?)?;
    let emb = out["embedding"].try_extract_tensor::<f32>()?;
    let v: Vec<f32> = emb.view().iter().copied().collect();
    Ok(l2_normalize(v))
}

fn l2_normalize(mut v: Vec<f32>) -> Vec<f32> {
    let norm = v.iter().map(|x| x * x).sum::<f32>().sqrt().max(1e-12);
    v.iter_mut().for_each(|x| *x /= norm);
    v
}

pub fn cosine(a: &[f32], b: &[f32]) -> f32 {
    a.iter().zip(b).map(|(x, y)| x * y).sum()
}
```

## 活体检测

刷脸支付的关键:防止照片/视频/3D 面具攻击。

- **静默活体**:单张 RGB 直接判,**Silent-Face-Anti-Spoofing**(SOTA 小模型)
- **动作活体**:摇头/眨眼,体验差但安全
- **3D 活体**:结构光 / ToF 深度图

## 姿态估计(Human Pose)

预测人体 17/33 个关键点。主力模型:

- **OpenPose**(经典)
- **HRNet**(精度高)
- **MoveNet / BlazePose**(移动端)
- **RTMPose**(实时 SOTA)
- **YOLOv8-pose**(检测+姿态一把梭)

输出 keypoint 后可做:跌倒检测、运动计数、健身指导、行为分析。

## Rust 部署 YOLOv8-pose 要点

输出 shape: `[1, 56, 8400]`,前 6 维是 bbox+conf+cls,后 51 维 = 17 关键点 × (x, y, vis)。后处理就是 YOLO + 关键点解码,基本是 14.2 节代码的扩展。
