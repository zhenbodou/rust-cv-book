# 3.2 图像的存储与读写

## 先讲个故事

你 QQ 上发一张照片给朋友,他保存下来再发给另一个朋友,几轮之后图变得**越来越糊、人脸花掉**。为什么?

——因为 QQ / 微信发图默认走 JPEG 压缩,而 **JPEG 是有损压缩**:每存一次就丢一点细节,丢掉的回不来。这一节我们会用 30 行 Rust **亲手把这件事复现一遍**,你会再也不想拿 JPEG 当中间格式了。

> 💡 这一节目标:学会用 `image` crate 安全地读写 jpg/png/bmp/webp,**理解每种格式的"性格"**,知道什么时候该用哪个。

## 文件格式速览(按你会用到的频率排)

| 格式 | 压缩 | 透明度 | 你什么时候用它 |
|---|---|---|---|
| **PNG** | 无损 | ✅ | **CV 中间产物默认存这个**、UI 图标、抠图素材 |
| **JPEG (jpg)** | 有损 | ❌ | 网络传输、最终成品(给人看) |
| **BMP** | 无 | ❌ | 调试用,文件大,几乎没现代用途 |
| **WebP** | 可有损可无损 | ✅ | 现代 Web,体积比 PNG 小 30% |
| **TIFF** | 无损/有损 | ✅ | 印刷、医学影像、卫星图 |
| **RAW** (DNG/CR2) | 无 | - | 单反原片,后期才用 |
| **DICOM** | - | - | 医院 CT/MRI 专用,本书不展开 |

**最简记忆**:
- 中间存盘 → **PNG**(不丢精度,后续算法不会被压缩噪点干扰)
- 给人看 / 上传 / 占空间敏感 → **JPEG / WebP**

> 📷 工业相机额外坑:GigE Vision / USB3 Vision 工业相机直出常是 Bayer Raw 或 Mono16(每像素 16 bit 灰度),不是常见的 jpg/png——需要专门的 demosaic 解码。本书前 3 部分不涉及,做工业项目时再查。

## 最常用 5 行:读和写

```rust
use image::open;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let img = open("input.jpg")?;            // 自动识别格式(看后缀+内容)
    println!("{}×{}, 颜色类型={:?}",
             img.width(), img.height(), img.color());
    img.to_rgb8().save("out.png")?;          // 强转 RGB 然后存为 PNG
    Ok(())
}
```

`open` 干什么:
1. 打开文件
2. **从前 8 字节"魔数"猜格式**(不是只看后缀!把 png 改名成 jpg 也照样读)
3. 调对应的解码器,返回一个 `DynamicImage`(变体枚举,可能是 RGB、RGBA、灰度等)

`img.to_rgb8()` 干什么:
- **不管原图什么类型,统一转成 RGB8**(每像素 3 字节)。后续算法只处理一种类型,不用 if-else。新手强烈建议每次读图都加这一行。

## 显式控制 JPEG 质量

`save("xxx.jpg")` 默认质量是不可控的。要指定质量,得用 `JpegEncoder`:

```rust
use std::fs::File;
use std::io::BufWriter;
use image::{codecs::jpeg::JpegEncoder, ImageEncoder, ColorType};

fn save_jpeg(img: &image::RgbImage, path: &str, quality: u8) -> std::io::Result<()> {
    let f = BufWriter::new(File::create(path)?);
    // quality: 1~100,数字越大越清晰、文件越大
    let encoder = JpegEncoder::new_with_quality(f, quality);
    encoder.write_image(
        img.as_raw(),
        img.width(),
        img.height(),
        ColorType::Rgb8.into(),
    ).unwrap();
    Ok(())
}
```

经验值:
- **95**:几乎无损,人眼看不出区别(摄影发布)
- **80**:体积砍一半,日常用足够
- **60**:发朋友圈级别,放大能看到块状伪影
- **30 以下**:能看出明显马赛克块

## 实验:**JPEG 反复存会越来越糊**

新建项目,准备一张干净的 png(`assets/cat.png`),跑这段:

```rust
use image::open;
use std::fs::File;
use std::io::BufWriter;
use image::{codecs::jpeg::JpegEncoder, ImageEncoder, ColorType};

fn save_jpeg(img: &image::RgbImage, path: &str, q: u8) -> std::io::Result<()> {
    let f = BufWriter::new(File::create(path)?);
    JpegEncoder::new_with_quality(f, q)
        .write_image(img.as_raw(), img.width(), img.height(), ColorType::Rgb8.into())
        .unwrap();
    Ok(())
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut img = open("assets/cat.png")?.to_rgb8();
    // 反复存读 30 次,每次 quality=70
    for i in 0..30 {
        save_jpeg(&img, "tmp.jpg", 70)?;
        img = open("tmp.jpg")?.to_rgb8();
        if i % 5 == 0 {
            img.save(format!("gen_{:02}.png", i))?;
        }
    }
    Ok(())
}
```

打开 `gen_00.png` ~ `gen_25.png` 一字排开看。**你会看到细节、边缘、皮毛纹理一代不如一代**,出现块状色斑。

> 💡 **你刚刚证明的事**:JPEG 解码 → 编码不是恒等变换。每过一遍,8×8 像素块里的高频信息就被砍掉一些。**生产代码绝对不要用 JPEG 当中间格式**:`读 jpg → 算法 → 存 jpg → 读 jpg → 算法` 这条链跑久了,你的算法在和 JPEG 噪点搏斗。
>
> **正确做法**:中间一律 PNG 或直接在内存里传 `RgbImage`,只在最后输出给用户那一刻才编 jpg。

## 大图怎么办:别一次读进内存

医学影像(WSI 全切片)、卫星图、超分辨率原片可以到 5–50 GB。一次读进内存会 OOM。

`image::ImageReader` 提供"先看尺寸,不解码"的能力,你可以据此决定是 resize 还是分块读:

```rust
use image::ImageReader;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let reader = ImageReader::open("huge.tif")?.with_guessed_format()?;
    let (w, h) = reader.into_dimensions()?;       // 不解码就拿到尺寸
    println!("尺寸 = {w}×{h}");
    // 如果太大,自己决定是缩小还是只读 ROI
    Ok(())
}
```

更专业的"金字塔分块读"用 `tiff` crate(本书前 3 部分用不到,做医学/遥感项目时再查)。

## 错误处理:别 unwrap()

`image::open` 失败的常见原因:
1. 文件不存在 / 权限不够
2. 文件损坏(下载到一半、磁盘错位)
3. 格式不支持(超罕见的 JPEG 子类型、加密 PDF 改成 .jpg)

**生产代码必须捕获**,否则一张烂图 panic 整个服务:

```rust
match image::open(path) {
    Ok(img)  => { /* 正常处理 */ }
    Err(e)   => {
        eprintln!("跳过坏图 {}: {}", path, e);
        continue;
    }
}
```

## 多线程读写

`DynamicImage`、`RgbImage` 都实现了 `Send + Sync`,**可以放心丢进 `rayon` 并行处理**。第 21 章会展开讲。

```rust
use rayon::prelude::*;

let paths: Vec<&str> = vec!["a.jpg", "b.jpg", "c.jpg"];
paths.par_iter().for_each(|p| {
    if let Ok(img) = image::open(p) {
        let _ = img.to_rgb8().save(format!("{p}.png"));
    }
});
```

---

## 练习(带答案)

### 练习 1:批量把一个文件夹的 jpg 全部转成 png

写个程序:遍历 `input/` 下所有 `.jpg`,转存到 `output/` 下同名 `.png`。

<details>
<summary>👀 点开看答案</summary>

```rust
use std::fs;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    fs::create_dir_all("output")?;
    for entry in fs::read_dir("input")? {
        let path = entry?.path();
        if path.extension().map(|e| e == "jpg").unwrap_or(false) {
            match image::open(&path) {
                Ok(img) => {
                    let stem = path.file_stem().unwrap().to_string_lossy();
                    let out = format!("output/{}.png", stem);
                    img.to_rgb8().save(&out)?;
                    println!("OK  {}", out);
                }
                Err(e) => eprintln!("跳过坏图 {:?}: {}", path, e),
            }
        }
    }
    Ok(())
}
```

**期望**:`output/` 出现一堆同名 png,坏图不会 panic 程序。

</details>

### 练习 2:写个"JPEG 质量对比器"

把同一张图分别用 quality = 10, 30, 50, 70, 90, 95 存盘,**打印每个文件的字节数 + 和原图相比的"平均像素差"**。

<details>
<summary>👀 点开看答案</summary>

```rust
use image::open;
use std::fs::{File, metadata};
use std::io::BufWriter;
use image::{codecs::jpeg::JpegEncoder, ImageEncoder, ColorType};

fn save_jpeg(img: &image::RgbImage, path: &str, q: u8) {
    let f = BufWriter::new(File::create(path).unwrap());
    JpegEncoder::new_with_quality(f, q)
        .write_image(img.as_raw(), img.width(), img.height(), ColorType::Rgb8.into())
        .unwrap();
}

fn mean_abs_diff(a: &image::RgbImage, b: &image::RgbImage) -> f64 {
    let mut s = 0u64;
    for (pa, pb) in a.pixels().zip(b.pixels()) {
        for c in 0..3 {
            s += (pa.0[c] as i32 - pb.0[c] as i32).unsigned_abs() as u64;
        }
    }
    s as f64 / (a.width() as u64 * a.height() as u64 * 3) as f64
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let orig = open("assets/cat.png")?.to_rgb8();
    for q in [10, 30, 50, 70, 90, 95] {
        let path = format!("q{:02}.jpg", q);
        save_jpeg(&orig, &path, q);
        let bytes = metadata(&path)?.len();
        let decoded = open(&path)?.to_rgb8();
        let diff = mean_abs_diff(&orig, &decoded);
        println!("q={:>2}  size={:>7} B  平均像素差={:.2}", q, bytes, diff);
    }
    Ok(())
}
```

**期望输出**:类似

```
q=10  size=  18234 B  平均像素差=8.41
q=30  size=  31882 B  平均像素差=3.95
q=50  size=  44910 B  平均像素差=2.61
q=70  size=  61755 B  平均像素差=1.84
q=90  size= 122401 B  平均像素差=0.92
q=95  size= 196204 B  平均像素差=0.55
```

直观感受到:**q 从 70 到 95 体积涨 3 倍,像素差只小一点点**——日常存图 q=80~85 是最佳性价比。

</details>

### 练习 3:坏图鲁棒性

故意把一张文本文件改名成 `fake.jpg`,然后跑你的批处理代码——确认它**不会 panic**,而是优雅跳过。

<details>
<summary>👀 点开看答案</summary>

如果你的代码里用 `match` / `if let Ok` 而不是 `unwrap()`,这一题自动通过。

期望终端打印:

```
跳过坏图 "fake.jpg": Format error decoding Jpeg: ...
```

主程序继续处理其他图。**这就是练习 1 答案里 `match` 那一行的意义**——生产环境**永远**会有奇葩文件,你的代码必须能扛。

</details>

## 下一节

下一节(3.3)讲**直方图**——只用一行 for 循环,你就能做"判断照片是不是过曝""测一张图糊不糊"这种工业实用判定。
