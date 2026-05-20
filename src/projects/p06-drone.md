# 实战 6:无人机航拍目标检测

> 客户:电网巡检 / 林业防火。需求:无人机航拍画面实时检测电力杆塔异物、林火烟雾、违建建筑。**飞机端边缘推理**(无网络回传)。

## 1. 业务难点

- **小目标**:从 100m 高度看违建,目标可能只有 30×30 像素
- **算力受限**:无人机搭载 NVIDIA Jetson Orin Nano(40 TOPS,8GB)
- **无网络**:推理结果本地存,落地后回传
- **抖动 / 视角变化**:云台稳像、广角镜头畸变

## 2. 系统架构

```text
机载相机 ─→ Jetson 上 Rust 服务 ─→ 推理 ─→
                                       ├─ 触发抓拍(关键帧 + 元数据)
                                       ├─ 本地 SD 存储(JSONL + 缩略图)
                                       └─ 4G/卫星 偶发上传(只发摘要)
```

## 3. 小目标检测策略

- **高分辨率输入**:模型输入 1280×1280 而非默认 640
- **切图推理(SAHI)**:大图切多块独立推理,再合并
- **专用小目标头**:YOLOv8 加 P2 head(stride=4,看 4×4 像素的目标)
- **数据增强**:Mosaic + 随机缩放 0.3~1.5×

## 4. SAHI 切图推理 Rust 实现

```rust
pub struct SahiInfer {
    yolo: YoloV8,
    tile: u32,
    overlap: f32, // 0~1
}

impl SahiInfer {
    pub fn detect(&mut self, img: &image::RgbImage,
                  conf: f32, iou: f32) -> anyhow::Result<Vec<crate::Detection>> {
        let (w, h) = img.dimensions();
        let step = (self.tile as f32 * (1.0 - self.overlap)) as u32;

        let mut all = Vec::new();
        let mut y = 0;
        while y < h {
            let mut x = 0;
            while x < w {
                let tw = (x + self.tile).min(w) - x;
                let th = (y + self.tile).min(h) - y;
                let tile_img = image::imageops::crop_imm(img, x, y, tw, th).to_image();
                let mut dets = self.yolo.detect(&tile_img, conf, iou)?;
                // 把 tile 内坐标换回原图
                for d in &mut dets {
                    d.xyxy[0] += x as f32; d.xyxy[1] += y as f32;
                    d.xyxy[2] += x as f32; d.xyxy[3] += y as f32;
                }
                all.extend(dets);
                x += step;
            }
            y += step;
        }
        Ok(crate::nms(all, iou))
    }
}
```

## 5. 边缘推理优化

Jetson Orin Nano 跑 YOLOv8s 的实测路径:

| 配置 | FPS |
|------|-----|
| ort + CPU | 3 |
| ort + CUDA FP32 | 12 |
| ort + CUDA FP16 | 22 |
| ort + TensorRT FP16 | **34** |
| ort + TensorRT INT8 | 48(精度 -1.5%) |

生产配置:**TensorRT FP16 + DLA 卸载**(Orin 自带的深度学习加速器)。

```rust
use ort::execution_providers::{TensorRTExecutionProvider, CUDAExecutionProvider};

let session = Session::builder()?
    .with_execution_providers([
        TensorRTExecutionProvider::default()
            .with_engine_cache(true)
            .with_engine_cache_path("/var/cache/trt")
            .with_fp16(true)
            .build(),
        CUDAExecutionProvider::default().build(), // fallback
    ])?
    .commit_from_file("yolov8s.onnx")?;
```

## 6. 飞行任务调度

```rust
#[derive(Debug, Clone)]
pub struct GeoFrame {
    pub img: image::RgbImage,
    pub lat: f64, pub lon: f64, pub alt: f32,
    pub yaw: f32, pub pitch: f32, pub roll: f32,
    pub timestamp: i64,
}

pub fn pixel_to_geo(px: (f32, f32), frame: &GeoFrame, intrinsics: &Intrinsics)
    -> (f64, f64)
{
    // 已知像素坐标 + 飞机姿态/位置 + 相机内参 → 世界经纬度
    // 涉及相机外参、地面假设(平面或 DEM 高程)
    todo!()
}
```

每个检测结果带**真实经纬度**,事后在 GIS 上叠加查看。

## 7. 数据存储格式

每次飞行落盘 1 个 JSONL + 缩略图目录:

```json
{"ts": 1714530000123, "lat": 39.901, "lon": 116.401, "alt": 80,
 "thumbnail": "thumbs/0001.jpg",
 "dets": [{"cls": "fire", "score": 0.92, "xyxy": [120, 80, 200, 150]}]}
```

## 8. 工程亮点

- **机载电源** = 飞行器电池,Rust 服务 idle 时 CPU 占用 < 2%,显著省电
- **异常处理**:相机断流自动重启;模型 OOM 自动降批量
- **OTA 更新**:Wi-Fi 热点连接地面站后,模型/服务可远程升级
- **黑匣子**:崩溃 dump 自动保存,落地后回收分析

## 9. 适用方向

同一套架构稍加改造:

- 电力杆塔金具缺陷
- 高速公路路面坑洞 / 散落物
- 森林防火 / 烟雾检测
- 违章建筑监测
- 海面溢油 / 溺水救援
