# 5.1 卷积的本质

## 一句话

卷积 = 拿一个小矩阵(**kernel**)在图像上滑窗,每个位置做"对应位置乘起来再相加",得到输出。

```text
输入                kernel              输出像素
[ a b c ]                          
[ d e f ]    ⊛   [ k1 k2 k3 ]   →   ?
[ g h i ]        [ k4 k5 k6 ]
                  [ k7 k8 k9 ]

输出(中心) = a*k1 + b*k2 + c*k3 + d*k4 + e*k5 + f*k6 + g*k7 + h*k8 + i*k9
```

> 严格意义的"卷积"会先把 kernel 翻转 180°;CV/CNN 里通常做的是**互相关(cross-correlation)**。两者实现层只差一行翻转,结果对对称 kernel 完全一致——所以"卷积"这个词大家就混着用了。

## 边界怎么处理

输入和输出尺寸要相同,边界像素邻域不全,有几种填充方式:

| 模式 | 行为 |
|------|------|
| zero | 边界外当 0 |
| replicate | 复制最近边界像素 |
| reflect | 镜像翻折 |
| wrap | 环形 |

工业里用 `replicate` 或 `reflect` 最多,zero padding 会在边界产生黑边伪影。

## 手写 3×3 卷积

```rust
use image::{GrayImage, Luma};

pub fn conv3x3(img: &GrayImage, k: &[[f32; 3]; 3]) -> GrayImage {
    let (w, h) = img.dimensions();
    let mut out = GrayImage::new(w, h);
    let get = |x: i32, y: i32| -> f32 {
        let xc = x.clamp(0, w as i32 - 1) as u32;   // replicate
        let yc = y.clamp(0, h as i32 - 1) as u32;
        img.get_pixel(xc, yc).0[0] as f32
    };
    for y in 0..h as i32 {
        for x in 0..w as i32 {
            let mut s = 0f32;
            for dy in -1..=1 {
                for dx in -1..=1 {
                    s += k[(dy + 1) as usize][(dx + 1) as usize] * get(x + dx, y + dy);
                }
            }
            out.put_pixel(x as u32, y as u32, Luma([s.clamp(0.0, 255.0) as u8]));
        }
    }
    out
}
```

## 一些经典 kernel

```rust
// 均值
let mean = [[1./9.; 3]; 3];

// 边缘水平 (Sobel x)
let sobel_x = [[-1., 0., 1.], [-2., 0., 2.], [-1., 0., 1.]];

// 锐化
let sharpen = [[0., -1., 0.], [-1., 5., -1.], [0., -1., 0.]];

// 浮雕
let emboss = [[-2., -1., 0.], [-1., 1., 1.], [0., 1., 2.]];
```

## 复杂度与可分离性

3×3 kernel 每个像素 9 次乘法。5×5 是 25,7×7 是 49……开销随 k² 增长。

**可分离 kernel** 能把 2D 卷积拆成两次 1D 卷积:k×k 的乘法降到 2k。高斯、Sobel 都可分离。这是工业实时系统的标配优化。

```text
G_2d(x,y) = G_1d(x) ⊛ G_1d(y)
```

## 与 CNN 的关系

CNN 的卷积层就是把上面这个 kernel 变成"可学习参数",每层有几十上百个 kernel。理解了这一节,你就理解了 CNN 的 90%。
