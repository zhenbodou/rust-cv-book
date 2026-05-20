# 3.3 直方图与统计特性

## 直方图(Histogram)

灰度直方图就是统计每个亮度值(0~255)出现了多少次。

```rust
use image::GrayImage;

pub fn gray_hist(img: &GrayImage) -> [u32; 256] {
    let mut h = [0u32; 256];
    for p in img.pixels() {
        h[p.0[0] as usize] += 1;
    }
    h
}

pub fn print_hist(h: &[u32; 256]) {
    let max = *h.iter().max().unwrap_or(&1) as f32;
    for (v, &c) in h.iter().enumerate().step_by(8) {
        let bar = "#".repeat(((c as f32 / max) * 40.0) as usize);
        println!("{:>3}: {}", v, bar);
    }
}
```

## 直方图能告诉你什么

- **整体偏暗 / 偏亮**:像素都集中在左/右
- **对比度低**:像素都堆在中间窄区间
- **过曝/欠曝**:0 或 255 处有尖峰
- **多峰分布**:存在前景 + 背景明显区分,可用阈值分割

直方图是工业里**最便宜的图像质量检查手段**——相机抖动、镜头脏污、打光异常都可以靠监控直方图均值/方差告警。

## 常用统计量

```rust
pub struct ImgStats {
    pub mean: f32,
    pub std:  f32,
    pub min:  u8,
    pub max:  u8,
}

pub fn stats(img: &GrayImage) -> ImgStats {
    let n = (img.width() * img.height()) as f64;
    let mut sum = 0f64;
    let mut sum2 = 0f64;
    let mut mn = 255u8;
    let mut mx = 0u8;
    for p in img.pixels() {
        let v = p.0[0];
        mn = mn.min(v); mx = mx.max(v);
        let f = v as f64;
        sum += f; sum2 += f * f;
    }
    let mean = (sum / n) as f32;
    let var  = (sum2 / n - (sum / n).powi(2)).max(0.0);
    ImgStats { mean, std: (var as f32).sqrt(), min: mn, max: mx }
}
```

## 实用判定:画面有没有"糊"

清晰图像高频成分多 → 拉普拉斯响应方差大;糊了的图方差小。

```rust
use imageproc::filter::laplacian_filter;
pub fn blur_score(img: &GrayImage) -> f32 {
    let lap = laplacian_filter(img); // i16
    let n = (lap.width() * lap.height()) as f64;
    let mut s = 0f64; let mut s2 = 0f64;
    for p in lap.pixels() {
        let v = p.0[0] as f64;
        s += v; s2 += v * v;
    }
    let var = s2 / n - (s / n).powi(2);
    var as f32
}
```

经验阈值:< 100 视为模糊。生产中按相机型号自己标定。

## 累积分布(CDF)

后面"直方图均衡化"的基础。

```rust
pub fn cdf(hist: &[u32; 256]) -> [u32; 256] {
    let mut c = [0u32; 256];
    let mut acc = 0u32;
    for i in 0..256 { acc += hist[i]; c[i] = acc; }
    c
}
```
