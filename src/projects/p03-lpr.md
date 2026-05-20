# 实战 3:停车场车牌识别 (LPR)

> 客户:大型商业综合体停车场。需求:出入口无感通行,识别准确率 ≥ 99%(支持新能源绿牌、临牌、军/警/使馆),夜间和雨天稳定。

## 1. 业务流程

```text
触发(地感线圈)── 抓拍 ── 车辆检测 ── 车牌定位 ── 矫正 ── 字符识别 ──
   ┌─ 已注册车 → 抬杆放行 + 计费
   └─ 未注册车 → 临停登记 + 扫码缴费
```

延迟预算:< **500ms**(用户体验 = 不卡顿)。

## 2. 算法流水线

四级模型:

1. **车辆检测**:YOLOv8 (vehicle)。锁定车在画面里位置。
2. **车牌检测**:在车 ROI 内跑专用车牌检测(YOLOv8-LP),输出 4 角点。
3. **透视矫正**:8.2 节的透视变换,把斜车牌拉成 144×48 标准条带。
4. **字符识别**:CRNN + CTC,中文车牌字典 ~70 字符。

## 3. 关键挑战与解法

| 难点 | 解法 |
|------|------|
| 双层车牌(挂车、警车) | 检测分上下两段,识别后拼接 |
| 新能源绿牌 7 位 vs 蓝牌 7 位 | 颜色分类 + 长度自适应解码 |
| 雨夜模糊 | 训练数据加雨/低光增强;推理前 USM 锐化 |
| 摩托车小牌 | 输入分辨率提到 160×80,单独训练模型 |
| 反光、污损 | 数据增强 + 字符级置信度阈值 |

## 4. Rust 项目骨架

```text
crates/lpr/
├── src/
│   ├── lib.rs              # pub use
│   ├── pipeline.rs         # 端到端 LprPipeline
│   ├── vehicle.rs          # 车辆检测
│   ├── plate_det.rs        # 车牌 4 点检测
│   ├── plate_rec.rs        # CRNN 识别
│   └── postprocess.rs      # CTC 解码、规则校验
└── assets/
    ├── vehicle.onnx
    ├── plate_det.onnx
    ├── plate_rec.onnx
    └── chars.txt           # 字符表
```

```rust
pub struct LprPipeline { v: VehicleDet, d: PlateDet, r: PlateRec }

#[derive(Debug, Clone)]
pub struct LprResult {
    pub plate: String,
    pub color: PlateColor,
    pub confidence: f32,
    pub bbox: [f32; 4],
}

impl LprPipeline {
    pub fn run(&mut self, img: &image::RgbImage) -> anyhow::Result<Vec<LprResult>> {
        let mut out = Vec::new();
        for veh in self.v.detect(img, 0.4, 0.5)? {
            let car_roi = crop(img, &veh.xyxy);
            let plates = self.d.detect_quads(&car_roi, 0.3)?;
            for quad in plates {
                let strip = crate::warp_plate(&car_roi, &quad, 144, 48);
                let color = classify_color(&strip);
                let (text, conf) = self.r.recognize(&strip)?;
                if !pass_plate_rules(&text, color) { continue; }
                out.push(LprResult {
                    plate: text, color, confidence: conf,
                    bbox: shift_bbox(&quad, &veh.xyxy),
                });
            }
        }
        Ok(out)
    }
}
```

### 车牌规则校验(后处理)

```rust
pub fn pass_plate_rules(s: &str, color: PlateColor) -> bool {
    let chars: Vec<char> = s.chars().collect();
    let len_ok = match color {
        PlateColor::Blue   => chars.len() == 7,
        PlateColor::Green  => chars.len() == 8,
        PlateColor::Yellow => chars.len() == 7,
        _ => true,
    };
    if !len_ok { return false; }
    // 第 1 位:省份汉字
    if !chars[0].is_chinese() { return false; }
    // 第 2 位:字母 A-Z
    if !chars[1].is_ascii_alphabetic() { return false; }
    true
}
```

## 5. 多帧投票

地感触发后短时间(0.5 秒)内连拍 5~8 张,**每张独立识别 → 投票出最终结果**:

```rust
pub fn vote(results: &[Vec<LprResult>]) -> Option<LprResult> {
    let mut buckets: HashMap<String, (f32, usize, LprResult)> = HashMap::new();
    for batch in results {
        for r in batch {
            let e = buckets.entry(r.plate.clone()).or_insert((0.0, 0, r.clone()));
            e.0 += r.confidence; e.1 += 1;
        }
    }
    buckets.into_values()
        .max_by(|a, b| (a.0 + a.1 as f32).partial_cmp(&(b.0 + b.1 as f32)).unwrap())
        .map(|(_, _, r)| r)
}
```

实测准确率从 96.5% → **99.2%**。

## 6. 上线 Tips

- **白名单缓存**:本地数据库存几万条 owner 信息,Redis 加速,**P99 < 50ms**
- **抬杆超时**:识别失败不能挂死,1.5 秒超时走"取卡通行"
- **断网模式**:POS 离线也要能通行,事后回传
- **车牌防误识**:同一车牌在 5 秒内重复识别,只记一次
- **隐私**:车牌图存 30 天后自动打码 / 删除

## 7. 你能讲什么(面试)

- 多模型流水线设计
- 透视变换 + CRNN + CTC 完整链路
- 多帧投票提升精度
- 业务规则与模型协同(后处理校验)
- 边缘场景兜底(网络、超时、模糊牌)
