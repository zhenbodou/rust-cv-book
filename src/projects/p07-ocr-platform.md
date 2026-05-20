# 实战 7:文档智能 OCR 平台

> 客户:大型银行 / 保险公司。需求:发票、合同、身份证、银行卡、表格、PDF 扫描件统一 OCR 平台,日均处理量 100 万张。可结构化输出。

## 1. 平台架构

```text
                ┌──────── 上游业务系统(N 个)
                │
                ▼
          API 网关(限流、鉴权)
                │
        ┌───────┴────────┐
        ▼                ▼
   同步小图接口        异步大文档队列
   (< 200ms)         (PDF / 多页)
        │                │
        ▼                ▼
   推理服务集群    Worker 池(NATS 消费)
   (axum + ort)
        │                │
        └────────┬───────┘
                 ▼
            结果存储(PostgreSQL + S3)
                 │
                 ▼
            Webhook / 拉取查询
```

## 2. 核心模型链

```text
图像 ──→ 文档分类(身份证/发票/合同/通用)──→
   ┌─ 身份证:专用 KIE 模型(关键字段提取)
   ├─ 发票:版式定位 + 字段 OCR
   ├─ 合同:通用 OCR + LLM 后处理结构化
   └─ 通用:DBNet + PP-OCRv4 + 版面分析(LayoutLMv3 / PP-Structure)
```

## 3. Rust 服务关键模块

```text
crates/
├── ocr-core/          # 检测+识别 + 方向分类
├── ocr-layout/        # 版面分析(段落、表格、图片)
├── ocr-kie/           # 关键字段抽取(身份证、发票)
├── ocr-pdf/           # PDF 拆页、表格还原
├── ocr-api/           # axum HTTP 服务
└── ocr-worker/        # 异步队列消费者
```

## 4. PDF 拆页

```toml
pdfium-render = "0.8"
```

```rust
use pdfium_render::prelude::*;

pub fn pdf_to_images(path: &str, dpi: f32) -> anyhow::Result<Vec<image::RgbImage>> {
    let pdfium = Pdfium::default();
    let doc = pdfium.load_pdf_from_file(path, None)?;
    let cfg = PdfRenderConfig::new()
        .scale_page_by_factor(dpi / 72.0)
        .rotate_if_landscape(PdfPageRenderRotation::None, false);
    doc.pages().iter()
        .map(|p| Ok(p.render_with_config(&cfg)?.as_image().to_rgb8()))
        .collect()
}
```

## 5. 表格识别要点

- **结构**:表格线检测(Hough) + 单元格分割
- **无线表格**:深度学习(SLANet / TableMaster)
- **合并单元格**:rowspan/colspan 推断,误差率难压
- **输出**:HTML / JSON / Excel

## 6. KIE(关键字段抽取)

身份证抽 8 个字段:姓名、性别、民族、出生年月、地址、身份证号、签发机关、有效期。

两种方案:

1. **版式定位 + ROI OCR**:固定模板,身份证大小相对位置已知
2. **通用模型**:LayoutLMv3 / GeoLayoutLM,看图 + 文本 + 坐标联合预测

```rust
#[derive(Debug, Serialize)]
pub struct IdCardResult {
    pub name: String,
    pub gender: String,
    pub nation: String,
    pub birthday: String,
    pub address: String,
    pub id_number: String,
    pub valid_from: String,
    pub valid_to: String,
}

pub fn validate_id_number(s: &str) -> bool {
    if s.len() != 18 { return false; }
    let weights = [7,9,10,5,8,4,2,1,6,3,7,9,10,5,8,4,2];
    let map = ['1','0','X','9','8','7','6','5','4','3','2'];
    let digits: Vec<u32> = s.chars().take(17).map(|c| c.to_digit(10).unwrap_or(99)).collect();
    if digits.iter().any(|&d| d > 9) { return false; }
    let sum: u32 = digits.iter().zip(weights).map(|(d, w)| d * w as u32).sum();
    let expected = map[(sum % 11) as usize];
    s.chars().last().unwrap().to_ascii_uppercase() == expected
}
```

身份证号校验码必查,这一个规则就能挡掉 90% 的 OCR 错识。

## 7. 性能与成本

- 单张 1080p 发票端到端 ~250ms(RTX 3060)
- 单卡 QPS ~4,**100 万/天 → 12 卡足够**
- 内存:每路 worker ~1.5GB
- 成本(自建):约 0.003 元/张;调云 API:0.05 元/张
- **量大时自建有数量级优势**

## 8. 业务向工程难点

- **版式多变**:不同地区税务发票、不同年份身份证、繁体合同
- **OCR 后处理**:数字识错(0/O、1/l)、日期格式
- **印章遮挡**:专门训练印章分割模型先擦掉
- **质量评估**:每个识别结果带置信度,低于阈值打回人工

## 9. 数据安全

- 全链路 TLS,中转节点零落盘
- 客户数据**最长保留 7 天**,期满自动 shred
- 私有化部署版:全部组件可一键 docker-compose 起,**无外部依赖**
- 审计:每次调用记 trace_id + 客户 + 时间 + IP

## 10. 这个项目的高级议题

- 高并发服务设计(限流、熔断、批量化)
- 大文件异步任务
- 多模型版本灰度
- LLM 接入做结构化后处理(降低规则维护成本)
