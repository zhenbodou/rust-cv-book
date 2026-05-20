# 14.2 Rust 部署 YOLOv8 (ONNX Runtime)

本节交付一个**生产可用**的 YOLOv8 Rust 推理实现。

## 模型准备

```bash
# 在 Python 端导出
pip install ultralytics
yolo export model=yolov8n.pt format=onnx imgsz=640 opset=12
# 得到 yolov8n.onnx
```

## Cargo.toml

```toml
[package]
name = "yolo-rs"
version = "0.1.0"
edition = "2021"

[dependencies]
ort       = { version = "2.0.0-rc.10", features = ["load-dynamic", "cuda"] }
ndarray   = "0.16"
image     = "0.25"
imageproc = "0.25"
anyhow    = "1"
```

## 完整推理代码

```rust
use anyhow::Result;
use image::{imageops::FilterType, GenericImageView, RgbImage};
use ndarray::{Array, Array4, Axis};
use ort::{inputs, GraphOptimizationLevel, Session};

#[derive(Debug, Clone)]
pub struct Detection {
    pub class_id: usize,
    pub score: f32,
    pub xyxy: [f32; 4], // 原图坐标
}

pub struct YoloV8 {
    session: Session,
    input_size: u32,
    num_classes: usize,
}

impl YoloV8 {
    pub fn new(model_path: &str, num_classes: usize) -> Result<Self> {
        let session = Session::builder()?
            .with_optimization_level(GraphOptimizationLevel::Level3)?
            .with_intra_threads(4)?
            .commit_from_file(model_path)?;
        Ok(Self { session, input_size: 640, num_classes })
    }

    /// letterbox: 等比缩放 + 灰边填充到 (size, size)
    fn letterbox(&self, img: &RgbImage) -> (Array4<f32>, f32, (u32, u32)) {
        let (w, h) = img.dimensions();
        let s = self.input_size as f32 / w.max(h) as f32;
        let (nw, nh) = ((w as f32 * s) as u32, (h as f32 * s) as u32);
        let resized = image::imageops::resize(img, nw, nh, FilterType::Triangle);

        let pad_x = (self.input_size - nw) / 2;
        let pad_y = (self.input_size - nh) / 2;

        let mut arr = Array4::<f32>::from_elem(
            (1, 3, self.input_size as usize, self.input_size as usize),
            114.0 / 255.0, // YOLO 标准 padding 灰
        );
        for (x, y, p) in resized.enumerate_pixels() {
            for c in 0..3 {
                arr[[0, c, (y + pad_y) as usize, (x + pad_x) as usize]] =
                    p.0[c] as f32 / 255.0;
            }
        }
        (arr, s, (pad_x, pad_y))
    }

    pub fn detect(
        &mut self, img: &RgbImage, conf_th: f32, iou_th: f32
    ) -> Result<Vec<Detection>> {
        let (input, scale, (px, py)) = self.letterbox(img);
        let outputs = self.session.run(inputs!["images" => input.view()]?)?;
        let pred = outputs["output0"].try_extract_tensor::<f32>()?;
        // YOLOv8 输出 shape: [1, 4 + nc, 8400]
        let view = pred.view();
        let view = view.into_shape_with_order((4 + self.num_classes, 8400))?;

        let mut dets = Vec::new();
        for i in 0..8400 {
            // 找最大类别分数
            let mut best = 0f32; let mut cls = 0usize;
            for c in 0..self.num_classes {
                let s = view[[4 + c, i]];
                if s > best { best = s; cls = c; }
            }
            if best < conf_th { continue; }
            let cx = view[[0, i]]; let cy = view[[1, i]];
            let w  = view[[2, i]]; let h  = view[[3, i]];
            // letterbox 还原到原图坐标
            let x1 = (cx - w / 2.0 - px as f32) / scale;
            let y1 = (cy - h / 2.0 - py as f32) / scale;
            let x2 = (cx + w / 2.0 - px as f32) / scale;
            let y2 = (cy + h / 2.0 - py as f32) / scale;
            dets.push(Detection { class_id: cls, score: best, xyxy: [x1, y1, x2, y2] });
        }
        Ok(nms(dets, iou_th))
    }
}

fn iou(a: &[f32; 4], b: &[f32; 4]) -> f32 {
    let xx1 = a[0].max(b[0]); let yy1 = a[1].max(b[1]);
    let xx2 = a[2].min(b[2]); let yy2 = a[3].min(b[3]);
    let inter = (xx2 - xx1).max(0.0) * (yy2 - yy1).max(0.0);
    let area_a = (a[2] - a[0]) * (a[3] - a[1]);
    let area_b = (b[2] - b[0]) * (b[3] - b[1]);
    inter / (area_a + area_b - inter + 1e-6)
}

fn nms(mut dets: Vec<Detection>, iou_th: f32) -> Vec<Detection> {
    dets.sort_by(|a, b| b.score.partial_cmp(&a.score).unwrap());
    let mut keep = Vec::new();
    while let Some(d) = dets.first().cloned() {
        keep.push(d.clone());
        dets.retain(|x| x.class_id != d.class_id || iou(&x.xyxy, &d.xyxy) < iou_th);
        dets.remove(0);
    }
    keep
}

fn main() -> Result<()> {
    let mut yolo = YoloV8::new("yolov8n.onnx", 80)?;
    let img = image::open("assets/bus.jpg")?.to_rgb8();
    let dets = yolo.detect(&img, 0.25, 0.45)?;
    for d in &dets {
        println!("class={} score={:.2} bbox={:?}", d.class_id, d.score, d.xyxy);
    }
    Ok(())
}
```

## 性能优化清单

- **load-dynamic** + 系统装好 onnxruntime,二进制小且支持动态升级
- 启用 **CUDA / TensorRT EP**:`Session::builder()?.with_execution_providers([CUDAExecutionProvider::default().build()])?`
- 用 **半精度模型**(`yolo export half=True`):FP16 速度提升 30~50%
- **批推理**:多张图凑 batch,GPU 利用率才上得去
- **预热(warmup)**:首次推理慢,启动后跑 5 次空数据
- 多线程时让一路一个 `Session`(线程不安全)

## 部署 Tips

- 工业相机直出 BGR/Bayer,要先转 RGB 再 letterbox
- 类别置信阈值要按业务调:**漏检敏感场景压低**(0.1)+ 后处理过滤
- 输出原图坐标后**裁剪到合法范围** `[0, w] / [0, h]`
- 异常样本(全黑、全白、损坏)要兜底返回空检测
