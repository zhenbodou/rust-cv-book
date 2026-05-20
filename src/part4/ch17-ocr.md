# 第 17 章 OCR 与文字识别

OCR(Optical Character Recognition)= 文字检测 + 文字识别。

## 两阶段流水线

```text
图像 → 文字检测(找出文本区域 bbox/多边形) → 文字识别(每个区域 → 字符串)
```

### 文字检测

- **CTPN / EAST**(早期)
- **DBNet / DBNet++**:**当前工业首选**,可微分二值化,对中文长文本友好
- **PSENet / PAN**:对密集文本好

### 文字识别

- **CRNN(CNN+BiLSTM+CTC)**:经典,小模型,中文 8000 字识别率 97%+
- **TrOCR / SVTR**:Transformer 时代的识别器
- **PaddleOCR PP-OCRv4**:开源最强工具链,**强烈推荐**

## Rust 部署 PP-OCR (ONNX)

PaddleOCR 提供官方 ONNX 模型(det + rec + cls)。

```toml
[dependencies]
ort = "2.0.0-rc.10"
ndarray = "0.16"
image = "0.25"
imageproc = "0.25"
anyhow = "1"
```

骨架代码:

```rust
use ort::{Session, inputs};

pub struct OcrPipeline {
    det: Session,    // 文字检测
    rec: Session,    // 文字识别
    cls: Session,    // 方向分类(0/180)
    char_dict: Vec<char>,
}

impl OcrPipeline {
    pub fn new(det_path: &str, rec_path: &str, cls_path: &str, dict_path: &str)
        -> anyhow::Result<Self>
    {
        let dict = std::fs::read_to_string(dict_path)?
            .lines().map(|s| s.chars().next().unwrap_or(' ')).collect();
        Ok(Self {
            det: Session::builder()?.commit_from_file(det_path)?,
            rec: Session::builder()?.commit_from_file(rec_path)?,
            cls: Session::builder()?.commit_from_file(cls_path)?,
            char_dict: dict,
        })
    }

    pub fn run(&mut self, img: &image::RgbImage) -> anyhow::Result<Vec<(String, [f32; 4])>> {
        // 1. 跑 det 得到二值文本图 → 找轮廓 → 4 点矩形
        let boxes = self.detect(img)?;
        let mut results = Vec::new();
        for bbox in boxes {
            // 2. 透视变换裁出文本条带
            let crop = warp_crop(img, &bbox);
            // 3. cls 看是否要翻 180°
            let crop = self.maybe_rotate(&crop)?;
            // 4. rec 跑 CRNN,CTC 解码
            let text = self.recognize(&crop)?;
            if !text.is_empty() {
                results.push((text, bbox_xyxy(&bbox)));
            }
        }
        Ok(results)
    }

    fn detect(&mut self, img: &image::RgbImage) -> anyhow::Result<Vec<[(f32, f32); 4]>> {
        // 预处理:resize 到 32 倍数,归一化
        // 后处理:阈值 0.3 二值化 → 找轮廓 → 最小外接矩形
        // 返回每个文本区域的 4 个角点
        todo!()
    }

    fn recognize(&mut self, crop: &image::RgbImage) -> anyhow::Result<String> {
        // 等高 resize 到 H=48,W 等比例,再 pad 到 batch
        // 输出 [1, T, num_classes],CTC 解码:取 argmax 后去重去 blank
        todo!()
    }

    fn maybe_rotate(&mut self, img: &image::RgbImage) -> anyhow::Result<image::RgbImage> {
        todo!()
    }
}

fn warp_crop(img: &image::RgbImage, quad: &[(f32, f32); 4]) -> image::RgbImage {
    // 走第 8 章的透视变换
    todo!()
}

fn bbox_xyxy(quad: &[(f32, f32); 4]) -> [f32; 4] {
    let xs: Vec<f32> = quad.iter().map(|p| p.0).collect();
    let ys: Vec<f32> = quad.iter().map(|p| p.1).collect();
    [
        *xs.iter().min_by(|a, b| a.partial_cmp(b).unwrap()).unwrap(),
        *ys.iter().min_by(|a, b| a.partial_cmp(b).unwrap()).unwrap(),
        *xs.iter().max_by(|a, b| a.partial_cmp(b).unwrap()).unwrap(),
        *ys.iter().max_by(|a, b| a.partial_cmp(b).unwrap()).unwrap(),
    ]
}
```

> 完整可跑版本在第六部分的"OCR 平台"实战项目里。

## CTC 解码

```rust
pub fn ctc_greedy_decode(logits: &[f32], t: usize, c: usize, dict: &[char]) -> String {
    let mut prev = usize::MAX;
    let mut out = String::new();
    for i in 0..t {
        let mut best = 0; let mut best_v = f32::MIN;
        for k in 0..c {
            let v = logits[i * c + k];
            if v > best_v { best_v = v; best = k; }
        }
        // 0 = blank
        if best != 0 && best != prev {
            if let Some(ch) = dict.get(best - 1) { out.push(*ch); }
        }
        prev = best;
    }
    out
}
```

## 工业 OCR 项目踩坑

- **倾斜文本**:必须先用 4 点透视裁出"水平文本条带"
- **超长文本**:CRNN 输入宽度受限,要分段
- **形似字**:0/O、l/1、加正则后处理 + 业务字典约束
- **小字号**:输入 height 至少 32px,不够就先超分
- **方向分类**:90°/270° 旋转的图,先过 cls 模型;180° 反向也常见
- **GPU 利用率**:rec 阶段把多个文本条带 pad 到相同 W 后批推理,提速 5×+
