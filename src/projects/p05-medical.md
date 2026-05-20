# 实战 5:医学影像辅助诊断 Demo

> 客户:体检中心。需求:胸部 X 光辅助筛查肺结节,作为放射科医生第二意见。**强调:辅助而非替代,Demo 性质,不替医生做最终诊断**。

## 1. 合规与伦理

医学影像项目第一步**不是写代码**,是搞清:

- 数据来源**伦理审批 + 患者知情同意**
- 模型分级:辅助诊断属医疗器械,可能需要 NMPA / FDA 认证
- 输出**必须明确"辅助"定位**,不出具诊断结论
- 数据**全程脱敏**(去除 DICOM 头中的 PII)
- 推理**全部在医院内网**,不上公网

## 2. 任务定义

- 输入:DICOM 格式胸片(单帧、灰度、12bit)
- 输出:肺结节候选框 + 恶性概率 + 热力图(Grad-CAM)

## 3. 数据集

- 公开:**NIH ChestX-ray14**, **CheXpert**, **LIDC-IDRI**(肺结节)
- 私有:与医院合作,严格脱敏

## 4. 算法方案

```text
DICOM ─→ 读片 + 窗宽窗位 + CLAHE ─→ 肺野分割(U-Net)─→
   裁出肺区 ─→ 结节检测(YOLOv8 / DETR)─→
   每个候选过分类网络(ResNet)─→ 恶性概率 + Grad-CAM
```

## 5. Rust 实现关键点

### DICOM 读取

```toml
dicom-object = "0.8"
dicom-pixeldata = "0.8"
```

```rust
use dicom_object::open_file;
use dicom_pixeldata::PixelDecoder;

pub fn load_dicom(path: &str) -> anyhow::Result<image::GrayImage> {
    let obj = open_file(path)?;
    let pixel = obj.decode_pixel_data()?;
    let img = pixel.to_dynamic_image(0)?.to_luma8();
    Ok(img)
}
```

### 窗宽窗位调节

DICOM 是 12bit,要映射到 8bit 显示:

```rust
pub fn window_level(raw: &[u16], wl: i32, ww: i32) -> Vec<u8> {
    let lo = (wl - ww / 2) as i32;
    let hi = (wl + ww / 2) as i32;
    raw.iter().map(|&v| {
        let v = v as i32;
        if v <= lo { 0 }
        else if v >= hi { 255 }
        else { ((v - lo) * 255 / (hi - lo)) as u8 }
    }).collect()
}
```

胸片标准窗位:WL=-600, WW=1600(肺窗)。

### Grad-CAM 可视化

```rust
// 简化版伪代码,真正实现需要中间层 hook
pub fn gradcam(feat: &Array4<f32>, grad: &Array4<f32>) -> Array2<f32> {
    // 1. 通道维度上求均值得到权重 alpha[C]
    let alpha = grad.mean_axis(Axis(2)).unwrap().mean_axis(Axis(2)).unwrap();
    // 2. feat 加权求和 → ReLU
    let mut cam = Array2::<f32>::zeros((feat.shape()[2], feat.shape()[3]));
    for c in 0..feat.shape()[1] {
        let w = alpha[[0, c]];
        for i in 0..cam.shape()[0] {
            for j in 0..cam.shape()[1] {
                cam[[i, j]] += w * feat[[0, c, i, j]].max(0.0);
            }
        }
    }
    cam
}
```

热力图叠加到原图,用 colormap("jet" / "hot"):

```rust
pub fn heatmap_overlay(gray: &image::GrayImage, cam: &Array2<f32>, alpha: f32) -> image::RgbImage {
    // 1. cam 归一化到 0~1
    // 2. resize 到 gray 尺寸 (Triangle)
    // 3. 用 colormap 映射成 RGB
    // 4. RGB = alpha * heatmap + (1 - alpha) * gray
    todo!()
}
```

## 6. 评估指标

- **Sensitivity (Recall)**:漏诊率 — **优先指标**,医学场景宁可多报不能漏
- **Specificity**:特异性
- **FROC 曲线**:每张图允许 N 个假阳的前提下,recall 是多少
- **Dice / IoU**:对于分割任务

## 7. UI 与放射科工作流融合

```text
PACS ──DICOM──→ Rust 推理服务 ──结构化结果──→ 报告系统
                                                  ↓
                                          医生 PACS 工作站
                                          (热力图叠加 + AI 提示)
```

医生**必须能一键关闭 AI 提示**,避免 anchoring bias。

## 8. 不能省的工程

- **失败模式回退**:模型给不出结果时,UI 显示"AI 未识别",绝不能伪装出结果
- **审计日志**:每次推理记录输入 hash、模型版本、结果、医生采纳/否决
- **数据安全**:磁盘加密,内存里像素数据不写交换分区(`mlock`)
- **模型版本绑定**:更换模型必须经 IRB / 院内伦理重新评估

## 9. 这个项目教给你

- 跨行业合规(医疗 ≠ 普通 SaaS)
- 高敏感数据的处理范式
- 可解释性(热力图、CAM)如何反哺信任
- Sensitivity vs Specificity 的业务平衡
