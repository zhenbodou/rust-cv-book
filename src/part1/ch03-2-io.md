# 3.2 图像的存储与读写

## 文件格式速览

| 格式 | 压缩 | 透明度 | 典型用途 |
|------|------|--------|---------|
| PNG | 无损 | 是 | UI、抠图素材 |
| JPEG | 有损 | 否 | 照片、网络传输 |
| BMP | 无 | 否 | Windows 历史遗留、调试 |
| TIFF | 无损/有损 | 是 | 印刷、医学影像 |
| WebP | 有损/无损 | 是 | Web 现代格式 |
| RAW (DNG/NEF/CR2) | 无 | - | 数码相机原片 |
| DICOM | - | - | 医学影像专用 |

> **工业相机注意**:GigE Vision / USB3 Vision 相机直出常是 Bayer Raw / Mono16,需要解码。

## image crate 通用读写

```rust
use image::{open, save_buffer, ColorType, DynamicImage, ImageFormat};

fn main() -> anyhow::Result<()> {
    // 自动识别格式
    let img = open("input.jpg")?;
    println!("{}x{}, color={:?}", img.width(), img.height(), img.color());

    // 转 RGB8 然后保存为 PNG
    img.to_rgb8().save("out.png")?;

    // 显式指定格式 + 质量
    let mut buf = std::io::BufWriter::new(std::fs::File::create("out.jpg")?);
    img.write_to(&mut buf, ImageFormat::Jpeg)?;

    Ok(())
}
```

## 与 ndarray / 模型输入互转

深度学习模型一般要 `[N, C, H, W]` 的 `f32` Tensor,且需要归一化。
模板代码(后面章节会反复用):

```rust
use image::{imageops::FilterType, RgbImage};
use ndarray::{Array, Array4};

/// 将 RgbImage resize 到 (target_w, target_h),
/// 转 NCHW f32,做 ImageNet mean/std 标准化
pub fn preprocess_imagenet(img: &RgbImage, target_w: u32, target_h: u32) -> Array4<f32> {
    let img = image::imageops::resize(img, target_w, target_h, FilterType::Triangle);

    let mean = [0.485f32, 0.456, 0.406];
    let std  = [0.229f32, 0.224, 0.225];

    let mut arr = Array4::<f32>::zeros((1, 3, target_h as usize, target_w as usize));
    for (x, y, p) in img.enumerate_pixels() {
        for c in 0..3 {
            let v = p.0[c] as f32 / 255.0;
            arr[[0, c, y as usize, x as usize]] = (v - mean[c]) / std[c];
        }
    }
    arr
}
```

## 与 OpenCV Mat 互转

```rust
use opencv::{core::Mat, prelude::*};
use image::RgbImage;

pub fn rgb_to_mat(img: &RgbImage) -> opencv::Result<Mat> {
    let (w, h) = (img.width() as i32, img.height() as i32);
    // OpenCV 默认 BGR,要交换
    let mut buf = Vec::with_capacity((w * h * 3) as usize);
    for p in img.pixels() {
        buf.extend_from_slice(&[p.0[2], p.0[1], p.0[0]]);
    }
    Mat::from_slice(&buf)?
        .reshape(3, h)
        .map(|m| m.try_clone().unwrap())
}
```

## 大图与流式读

医学影像(WSI)、卫星图能到几 GB,不能一次性读进内存。常见做法:

- **TIFF 多分辨率金字塔(BigTIFF/SVS)**:用 `tiff` crate 按 tile 读
- **分块流式**:`image::io::Reader` 不解码先获取尺寸,再用 `crop_imm` 按需解码

```rust
use image::io::Reader as ImageReader;
let reader = ImageReader::open("huge.tif")?.with_guessed_format()?;
let (w, h) = reader.into_dimensions()?;
println!("size = {w}x{h}");
```

## 工业实践提醒

- 生产代码中**永远要捕获解码错误**——脏数据会导致 panic
- JPEG 反复读写会累积有损压缩,中间步骤一律用 PNG 或内存 Tensor
- 多线程读写要注意 `image` 的 `DynamicImage` 是 `Send + Sync`,可以放心 spawn
