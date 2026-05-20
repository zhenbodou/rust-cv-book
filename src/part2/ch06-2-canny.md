# 6.2 Canny 边缘检测

Canny (1986) 是经典中的经典,至今仍是工业检测的主力。

## 五步流程

1. **高斯模糊**:抑制噪声
2. **Sobel 算梯度幅值和方向**
3. **非极大值抑制(NMS)**:让边缘细化成 1 像素宽
4. **双阈值**:高于 high 强边缘,低于 low 丢弃,中间的"待定"
5. **边缘连接(滞后阈值)**:"待定"像素只有连到强边缘才保留

## Rust 调用

```rust
use imageproc::edges::canny;
use imageproc::filter::gaussian_blur_f32;

let blur = gaussian_blur_f32(&gray, 1.4);
let edges = canny(&blur, 50.0, 100.0);   // low, high
```

经验阈值比 `high : low ≈ 2:1 ~ 3:1`。

## 参数怎么调

- **图像过亮、对比强**:阈值往上拉(80/160)
- **暗、低对比**:阈值压下来(20/60)
- **太多杂线**:加大模糊 sigma
- **细节丢失**:减小模糊,放低阈值

生产中**不要硬编码**:把 sigma/low/high 暴露成配置,让现场工程师在 GUI 里实时调。

## 失败案例

Canny 不擅长:

- 纹理丰富(布料、草地)——出无数细碎线
- 模糊、低对比(夜景、雾天)——边缘断裂
- 渐变物体(球面阴影)——边缘飘移

这些场景考虑深度学习边缘(HED、PiDiNet)。

## 工业应用模板:零件外形提取

```rust
pub fn extract_part_edges(img: &GrayImage) -> GrayImage {
    let denoised = imageproc::filter::median_filter(img, 1, 1);
    let blur = imageproc::filter::gaussian_blur_f32(&denoised, 1.2);
    let edges = imageproc::edges::canny(&blur, 40.0, 120.0);
    // 形态学闭运算把断口接上(第 7 章)
    use imageproc::morphology::close;
    use imageproc::distance_transform::Norm;
    close(&edges, Norm::LInf, 1)
}
```
