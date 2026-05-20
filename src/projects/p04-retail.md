# 实战 4:零售货架商品盘点

> 客户:连锁便利店 + 大型商超。需求:店员手机/巡检机器人对货架拍照,自动识别 SKU、计数、检测缺货 / 错放,生成补货单。SKU 池 5000+。

## 1. 业务挑战

- **细粒度识别**:同一品牌、同一产品的不同口味只在包装颜色细节上有差别
- **SKU 数量大**:5000+ 类做单一分类网络精度差且难维护
- **新品频繁上架**:每周 50+ 新 SKU,**不能每次都重训练**
- **货架场景**:商品紧密排布、遮挡、反光

## 2. 技术方案:检测 + 度量学习

经典做法是大类分类,5000 类很难。换思路:

```text
    ┌─→ 通用商品检测器(只检测"商品", class-agnostic)
图  │
像 ─┤    每个候选 ROI ──→ 嵌入网络(Embedding, 512 维)──→
    │                       ↓
    └──→ ANN 检索(向量库)──→ Top-K SKU 匹配
```

新增 SKU 不重训:**只往向量库新增几张产品照片的 embedding**。这种范式叫 **Open-set Recognition**。

## 3. 模型选型

- **检测器**:YOLOv8(只一个类:`product`),COCO+SKU110K 微调
- **嵌入网络**:ResNet50 + ArcFace head 或 CLIP image encoder,在自家产品图上微调
- **向量库**:Qdrant 或 Milvus,5000 SKU × 5 张/SKU = 25K 向量,毫秒级检索

## 4. Rust 实现

```toml
[dependencies]
ort = "2.0.0-rc.10"
qdrant-client = "1.13"
ndarray = "0.16"
image = "0.25"
```

```rust
pub struct RetailPipeline {
    detector: YoloV8,
    embedder: Session,
    qdrant:   qdrant_client::Qdrant,
    coll:     String,
}

#[derive(Debug, Clone)]
pub struct SkuMatch {
    pub bbox: [f32; 4],
    pub sku_id: String,
    pub sku_name: String,
    pub score: f32,
}

impl RetailPipeline {
    pub async fn analyze(&mut self, img: &image::RgbImage) -> anyhow::Result<Vec<SkuMatch>> {
        let dets = self.detector.detect(img, 0.3, 0.5)?;
        let mut out = Vec::new();
        // 批推理 embedding
        let crops: Vec<_> = dets.iter()
            .map(|d| crop_resize(img, &d.xyxy, 224, 224)).collect();
        let embs = batch_embed(&mut self.embedder, &crops)?;

        for (det, emb) in dets.iter().zip(embs.iter()) {
            let res = self.qdrant.search_points(qdrant_client::qdrant::SearchPoints {
                collection_name: self.coll.clone(),
                vector: emb.clone(),
                limit: 1,
                with_payload: Some(true.into()),
                ..Default::default()
            }).await?;
            if let Some(p) = res.result.first() {
                if p.score > 0.7 {
                    let payload = &p.payload;
                    out.push(SkuMatch {
                        bbox: det.xyxy,
                        sku_id: payload["sku_id"].as_str().unwrap_or("").into(),
                        sku_name: payload["name"].as_str().unwrap_or("").into(),
                        score: p.score,
                    });
                }
            }
        }
        Ok(out)
    }
}
```

## 5. 拼接整面货架

巡检员推车一次拍一面货架是多张图,需要**拼接**(第 10 章)再做盘点,避免重复计数。

```rust
pub fn stitch_shelf(imgs: &[image::RgbImage]) -> anyhow::Result<image::RgbImage> {
    use opencv::stitching::*;
    // 用 PANORAMA 模式 + SCANS(更适合平面)
    let mut s = Stitcher::create(Stitcher_Mode::SCANS)?;
    let mut mats = opencv::core::Vector::<opencv::core::Mat>::new();
    for img in imgs { mats.push(crate::rgb_to_mat(img)?); }
    let mut out = opencv::core::Mat::default();
    s.stitch(&mats, &mut out)?;
    crate::mat_to_rgb(&out)
}
```

## 6. 缺货 / 错放检测

- **缺货**:把货架按层切条带,每条带商品数 < 阈值 → 缺货
- **错放**:每个货位有"应该是哪个 SKU"的标准图(planogram),实际 SKU ≠ 应配 → 错放

```rust
#[derive(Debug)]
pub struct ShelfReport {
    pub by_sku: HashMap<String, u32>,
    pub out_of_stock: Vec<String>,
    pub misplaced: Vec<(String, String)>, // (expected, actual)
}
```

## 7. 工程亮点

- **5000 SKU 不再训练**:新品上架 30 分钟可识别(拍 5 张 → 入库)
- **手机端轻量化**:把 detector 量化 INT8,iPhone Neural Engine + ort CoreML EP 可达 30FPS
- **数据回流**:店员对识别结果可手动改正,自动入库为新增训练样本

## 8. 项目数据

| 指标 | 数值 |
|------|------|
| SKU 池 | 5000+ |
| 单张图识别延迟 | ~120ms (RTX 3060) |
| 单张图识别延迟 | ~600ms (iPhone 15) |
| Top-1 匹配准确率 | 95.7% |
| 新品上线时间 | 30 分钟 |
