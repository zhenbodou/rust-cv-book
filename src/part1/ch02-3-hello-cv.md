# 2.3 第一个 Hello CV 程序

我们写一个程序:**读入一张彩图 → 转成灰度 → 做高斯模糊 → 做 Canny 边缘 → 保存 4 张图**。麻雀虽小,五脏俱全。

## 创建项目

```bash
cargo new --bin hello-cv
cd hello-cv
```

`Cargo.toml`:

```toml
[package]
name = "hello-cv"
version = "0.1.0"
edition = "2021"

[dependencies]
image = "0.25"
imageproc = "0.25"
anyhow = "1"
```

下载一张测试图(任意 jpg/png)放到 `assets/lena.png`。

## 完整代码

```rust
// src/main.rs
use anyhow::Result;
use image::{open, GrayImage, Luma};
use imageproc::{edges::canny, filter::gaussian_blur_f32};
use std::path::Path;

fn main() -> Result<()> {
    let in_path = "assets/lena.png";
    let out_dir = Path::new("out");
    std::fs::create_dir_all(out_dir)?;

    // 1. 读入并保存原图(确认 IO 正常)
    let rgb = open(in_path)?.to_rgb8();
    rgb.save(out_dir.join("01_origin.png"))?;
    println!("[1] origin saved: {}x{}", rgb.width(), rgb.height());

    // 2. 转灰度
    let gray: GrayImage = image::imageops::grayscale(&rgb);
    gray.save(out_dir.join("02_gray.png"))?;
    println!("[2] gray saved");

    // 3. 高斯模糊 (sigma=1.4)
    let blurred = gaussian_blur_f32(&gray, 1.4);
    blurred.save(out_dir.join("03_blur.png"))?;
    println!("[3] blur saved");

    // 4. Canny 边缘 (low=50, high=100)
    let edges = canny(&blurred, 50.0, 100.0);
    edges.save(out_dir.join("04_edges.png"))?;
    println!("[4] edges saved");

    // 5. 一些基本统计
    let total: u64 = gray.pixels().map(|p| p.0[0] as u64).sum();
    let mean = total as f64 / (gray.width() as u64 * gray.height() as u64) as f64;
    println!("gray mean = {:.2}", mean);

    Ok(())
}
```

运行:

```bash
cargo run --release
```

打开 `out/` 目录,你会看到 4 张图。**恭喜,你已经把图像 IO + 颜色空间转换 + 滤波 + 边缘检测 串起来跑通了**——这就是第二部分前 6 章的浓缩版。

## 你看到了什么

- `01_origin.png`:原图
- `02_gray.png`:灰度图,只剩亮度信息
- `03_blur.png`:模糊版,高频细节被抑制
- `04_edges.png`:黑白二值边缘图,只剩轮廓

## 思考题

1. 把 `gaussian_blur_f32` 的 sigma 改成 0.5、3.0、6.0,边缘图有什么变化?为什么?
2. 直接对原灰度图做 Canny,不先模糊,效果如何?为什么 Canny 一般要先模糊?
3. Canny 的 `low` 和 `high` 是什么意思?把 high 改成 200 边缘会变多还是变少?

带着这些问题,我们进入第二部分系统讲滤波和边缘。
