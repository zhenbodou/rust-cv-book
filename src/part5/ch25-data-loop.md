# 第 25 章 数据闭环与标注平台

模型迭代的核心不是算法,而是**数据**。任何企业级 CV 项目长期成功的关键,是建立"数据→模型→线上→反馈→数据"的闭环。

## 数据闭环

```text
                  ┌──────────────────────────────┐
                  ▼                              │
     线上推理服务 ──→ 异常样本 / 低置信样本 ──→ 待标注池
        │                                       │
        │                                       ▼
     业务反馈 ────────────────────────→ 标注平台
                                             │
                                             ▼
                                       训练集更新
                                             │
                                             ▼
                                       模型再训练 + 评估
                                             │
                                             ▼
                                       灰度发布 → 线上
```

## 标注工具选型

| 工具 | 特点 |
|------|------|
| **CVAT** | 开源、全功能、检测/分割/跟踪都行 |
| **LabelStudio** | 多模态(图、文、音、视频)统一 |
| **Roboflow** | 商用、SaaS、对接训练流水线 |
| **X-AnyLabeling** | SAM 加持,半自动标注神器 |
| **自研** | 业务专属、强 SOP、可量产 |

工业项目常**先用 CVAT 起步**,数据规模上来后再自研定制。

## "半监督 + 主动学习"省 80% 人力

朴素做法:每张图都让标注员从头画。
聪明做法:

1. 用现有模型预标注 → 标注员只改错
2. **主动学习**:从未标注数据里挑出"模型最不确定"的样本优先标
   - 置信度 0.4~0.6 区间 = 模型在纠结 = 标注价值最高
3. **SAM 半自动分割**:点一下,SAM 出 mask,标注员只调整边界

## 数据筛选 Rust 工具

线上服务采集"难例"的小工具:

```rust
pub fn worth_collecting(dets: &[crate::Detection]) -> bool {
    // 1. 没检测到任何东西(可能漏检)
    if dets.is_empty() { return true; }
    // 2. 有高密度重叠框
    if dets.len() > 50 { return true; }
    // 3. 边界附近置信度的检测
    if dets.iter().any(|d| d.score > 0.35 && d.score < 0.55) { return true; }
    // 4. 随机采样兜底
    rand::random::<f32>() < 0.001
}

pub fn save_for_relabel(img: &image::RgbImage, dets: &[crate::Detection]) -> anyhow::Result<()> {
    let id = uuid::Uuid::new_v4();
    img.save(format!("/datalake/raw/{id}.png"))?;
    let json = serde_json::to_string_pretty(&dets)?;
    std::fs::write(format!("/datalake/raw/{id}.json"), json)?;
    Ok(())
}
```

## 数据质量管控

- **去重**:perceptual hash (`img_hash` crate) 去掉相似帧,避免训练集冗余
- **隐私**:人脸/车牌自动打码后再入库
- **数据脱敏**:剥离 EXIF、地理位置
- **多人标注 + 仲裁**:重要类别两人独立标,Kappa 一致性 > 0.85 才入库
- **黄金集**:固定一份高质量"标准答案",每个新版本必须在上面回归

## 训练数据版本化

```bash
# DVC 管理大数据
dvc add datasets/defect-v3
git add datasets/defect-v3.dvc .gitignore
git commit -m "dataset: defect v3"
dvc push  # 上 S3
```

每次模型训练,记录:
- 数据集 DVC commit
- 训练代码 git commit
- 超参 hash
- 评估报告

可复现是 MLOps 的命脉。

## 闭环的真实威力

某质检项目实测:

- 初版模型:训练数据 5K 张,线上 mAP 0.72
- 启动闭环 3 个月:回流难例 8K 张,标注 + 再训练
- 第 4 版模型:训练数据 18K 张,线上 mAP **0.91**

**"数据飞轮"才是企业级 CV 的护城河**。算法工程师 30%,数据工程 70%。
