# 8.1 平移、旋转、缩放、仿射

## 齐次坐标与变换矩阵

二维点 `(x, y)` 用齐次坐标 `(x, y, 1)` 表达,所有 2D 线性变换可以写成 3×3 矩阵。

```text
平移:  | 1  0  tx |     旋转(θ): | cosθ -sinθ 0 |
       | 0  1  ty |              | sinθ  cosθ 0 |
       | 0  0   1 |              |   0     0  1 |

缩放:  | sx  0  0 |     仿射通用: | a  b  tx |
       | 0  sy  0 |              | c  d  ty |
       | 0  0   1 |              | 0  0   1 |
```

仿射变换有 6 个自由度,**保持平行性**(平行线变换后仍平行)。

## 反向映射(Inverse Mapping)

直接 forward warp 会有空洞。生产中都用**反向映射** + 双线性插值:

```text
对每个输出像素 (x_out, y_out):
    (x_in, y_in) = M⁻¹ · (x_out, y_out)
    采样输入图在 (x_in, y_in) 处的值
```

## Rust 实现

`imageproc` 提供仿射 + 多种插值:

```rust
use imageproc::geometric_transformations::{warp, Interpolation, Projection};

let proj = Projection::translate(50.0, 30.0)
        * Projection::rotate(0.3)         // 弧度
        * Projection::scale(0.8, 0.8);

let warped = warp(&img, &proj, Interpolation::Bilinear, image::Rgb([0, 0, 0]));
```

`Projection` 是 3×3 齐次矩阵的封装,可以左乘组合(右乘先作用)。

## 旋转 + 保持完整画面

直接旋转会裁掉角。先算外接矩形:

```rust
use imageproc::geometric_transformations::{rotate_about_center, Interpolation};
use image::Rgb;

let rotated = rotate_about_center(
    &img, 0.5,  // 弧度
    Interpolation::Bilinear, Rgb([0, 0, 0]),
);
```

如果要"扩画布",就先算新尺寸再 `warp`。

## 缩放与抗锯齿

```rust
use image::imageops::{resize, FilterType};
let small = resize(&img, 320, 240, FilterType::Triangle);
let big   = resize(&img, 1920, 1080, FilterType::Lanczos3);
```

Filter 选型:

| Filter | 速度 | 质量 | 适用 |
|--------|------|------|------|
| Nearest | 最快 | 差 | 标签图 / mask |
| Triangle | 快 | 中 | 模型预处理(default) |
| CatmullRom | 中 | 好 | 一般缩放 |
| Lanczos3 | 慢 | 最好 | 输出展示 |

> mask/标签图(整数类别)**只能用 Nearest**,否则会插值出不存在的类别。

## 工业实战:相机畸变下的 ROI 矫正

如果只关心一个矩形 ROI(产品在传送带上,但有点斜),用 `rotate_about_center` + crop 就够了,不必上完整透视(下一节)。

```rust
pub fn crop_rotated_roi(
    img: &image::RgbImage,
    cx: f32, cy: f32, angle: f32,
    w: u32, h: u32,
) -> image::RgbImage {
    use imageproc::geometric_transformations::*;
    let rotated = rotate(img, (cx, cy), -angle,
        Interpolation::Bilinear, image::Rgb([0, 0, 0]));
    image::imageops::crop_imm(
        &rotated,
        (cx as u32).saturating_sub(w / 2),
        (cy as u32).saturating_sub(h / 2),
        w, h,
    ).to_image()
}
```
