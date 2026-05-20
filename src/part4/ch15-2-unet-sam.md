# 15.2 U-Net / Mask R-CNN / SAM

## U-Net (2015)

医学影像里的传奇。**编码器-解码器 + skip connection**:

```text
Encoder (下采样)            Decoder (上采样)
  ┌─ Conv ─┐                ┌─ UpConv ─┐
  ├ Pool  ─┼───skip────────►│  +concat │
  ├ Conv ──┤                ├─ Conv ───┤
  ├ Pool  ─┼───skip────────►│  +concat │
  └ ...                     └─ ...
```

参数少、训练稳、小数据集表现好——这就是它至今活跃的原因。

## DeepLabV3+ (2018)

加入**空洞卷积(Dilated Conv)**和 **ASPP**(空间金字塔)。在自动驾驶和遥感领域是标配。

## Mask R-CNN (2017)

Faster R-CNN + mask 分支。**实例分割经典**。

## SAM / SAM2 (2023-2024,Meta)

Segment Anything:**通用分割大模型**。给一个点/框/文本提示,就能分出来对应物体。视觉的"GPT 时刻"之一。

工程意义:**不用再为每个项目训练分割模型**,小公司直接用预训练 SAM + 业务后处理就能上线。

## Rust 部署 U-Net (ONNX)

```rust
use ort::{Session, inputs, GraphOptimizationLevel};
use ndarray::{Array4, Axis};
use image::{GrayImage, Luma, RgbImage};

pub struct UNet { session: Session, size: u32, num_classes: usize }

impl UNet {
    pub fn new(path: &str, num_classes: usize) -> anyhow::Result<Self> {
        Ok(Self {
            session: Session::builder()?
                .with_optimization_level(GraphOptimizationLevel::Level3)?
                .commit_from_file(path)?,
            size: 512, num_classes,
        })
    }

    pub fn predict(&mut self, img: &RgbImage) -> anyhow::Result<GrayImage> {
        let resized = image::imageops::resize(img, self.size, self.size,
            image::imageops::FilterType::Triangle);
        let mut x = Array4::<f32>::zeros((1, 3, self.size as usize, self.size as usize));
        for (px, py, p) in resized.enumerate_pixels() {
            for c in 0..3 {
                x[[0, c, py as usize, px as usize]] = p.0[c] as f32 / 255.0;
            }
        }
        let out = self.session.run(inputs!["input" => x.view()]?)?;
        let logits = out["output"].try_extract_tensor::<f32>()?;
        // shape [1, num_classes, H, W],argmax 取每个像素最大的类
        let v = logits.view();
        let v = v.into_shape_with_order(
            (self.num_classes, self.size as usize, self.size as usize))?;
        let mut mask = GrayImage::new(self.size, self.size);
        for y in 0..self.size as usize {
            for x in 0..self.size as usize {
                let mut best = f32::MIN; let mut id = 0u8;
                for c in 0..self.num_classes {
                    if v[[c, y, x]] > best { best = v[[c, y, x]]; id = c as u8; }
                }
                mask.put_pixel(x as u32, y as u32, Luma([id]));
            }
        }
        // 上采样到原图尺寸,用 Nearest 保持类别 ID
        let (w, h) = img.dimensions();
        Ok(image::imageops::resize(&mask, w, h, image::imageops::FilterType::Nearest))
    }
}
```

## SAM 在 Rust 的部署思路

SAM 分两部分:image_encoder (重) + prompt_encoder + mask_decoder (轻)。
工程上:

1. 服务启动时把 image_encoder 跑一次,缓存 image embedding
2. 每来一个 click/box prompt,只跑后两部分(毫秒级)

把 SAM 导出为两个 ONNX 文件,在 Rust 用两个 `Session` 串起来——这是商用通用分割服务的标准架构。
