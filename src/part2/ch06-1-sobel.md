# 6.1 Sobel / Scharr / Laplacian

## 梯度直觉

边缘 = 亮度变化大 = 一阶导数大。
像素是离散的,导数用差分近似:`Gx ≈ I(x+1, y) - I(x-1, y)`。

直接做差分对噪声敏感,所以人们设计了**带平滑的差分 kernel** = Sobel/Scharr。

## Sobel

```text
Gx:  -1 0 +1        Gy: -1 -2 -1
     -2 0 +2             0  0  0
     -1 0 +1            +1 +2 +1
```

```rust
use imageproc::gradients::{sobel_gradients, horizontal_sobel, vertical_sobel};

let gx = horizontal_sobel(&gray);   // i16
let gy = vertical_sobel(&gray);
let mag = sobel_gradients(&gray);   // u16, sqrt(gx² + gy²)
```

梯度幅值 + 方向:

```rust
let theta = (gy as f32).atan2(gx as f32);  // -π .. π
```

## Scharr

Sobel 在小核下方向有偏差,Scharr 是更准的版本(系数 3/10/3 替代 1/2/1):

```text
-3 0 +3
-10 0 +10
-3 0 +3
```

opencv crate 直接有:

```rust
use opencv::imgproc;
let mut gx = Mat::default();
imgproc::scharr(&gray, &mut gx, opencv::core::CV_16S, 1, 0, 1.0, 0.0, opencv::core::BORDER_DEFAULT)?;
```

精度敏感(测量、亚像素定位)用 Scharr;一般场景 Sobel 够。

## Laplacian

二阶导数,对边缘"过零点"敏感:

```text
0  1  0
1 -4  1
0  1  0
```

```rust
use imageproc::filter::laplacian_filter;
let lap = laplacian_filter(&gray);   // i16
```

特点:不分方向,各向同性。对噪声非常敏感,**几乎一定要先高斯模糊**(LoG = Laplacian of Gaussian)。

## 三者怎么选

| 算子 | 阶数 | 抗噪 | 用途 |
|------|------|------|------|
| Sobel | 1 阶 | 一般 | 通用梯度,Canny 内部用它 |
| Scharr | 1 阶 | 一般 | 高精度梯度 |
| Laplacian | 2 阶 | 差 | 模糊检测、零交叉边缘、锐化 |

下一节我们看怎么把这些"原始梯度"变成干净的二值边缘——Canny。
