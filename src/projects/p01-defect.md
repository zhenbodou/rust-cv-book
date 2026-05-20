# 实战 1:工业产品缺陷检测系统

> 客户:某家电外壳冲压厂。需求:在线检测铝合金外壳的划痕、凹痕、漏冲压、印刷模糊。20 条产线,每条 60 件/分钟。**漏检率 < 0.5%,误报率 < 5%**。

## 1. 业务流程

```text
传送带 ─→ 工业相机触发拍照(光电传感器)─→ 服务器推理 ─→
   ┌──── 合格:放行
   └──── 不合格:气缸吹离 + 上报 MES
```

延迟预算:从触发到结果 < **300ms**(传送带不停)。

## 2. 硬件选型

- **相机**:海康 MV-CA050(500 万像素 GigE)+ 50mm 远心镜头
- **光源**:同轴白光 + 环形低角度光(双拍融合)
- **触发**:PLC 通过 GPIO 给相机硬触发,确保抓拍位置一致
- **算力**:Intel Xeon E5 + 1× RTX 4060(每条产线一套)

## 3. 数据采集

第 1 周不上模型,只上**采集服务**:

- 每件产品自动保存,人工每天复核标注
- 1 个月后累计:正常 50K,缺陷 5K(类别不平衡严重)

## 4. 模型方案

### 第一版:经典视觉(2 周上线兜底)

- ROI 定位:模板匹配(产品在固定夹具上)
- 划痕检测:Top-hat + 阈值 + 形态学清洗 + 面积过滤
- 漏冲压:模板减影 + 二值差异统计
- **优点**:可解释、可调参、不依赖大数据
- **缺点**:对光照变化敏感

### 第二版:YOLOv8 检测(主力)

- 训练:YOLOv8m + Mosaic + 强数据增强
- 类别不平衡:稀有类(印刷模糊)`oversample 5×` + Focal Loss
- 切图推理:1920×1080 切 4 个 960×540 + 重叠 100px,避免小划痕漏检
- 评估:在 1000 张"金标集"上做 mAP + 漏检率

### 第三版:经典 + 深度融合

```text
图像 ─┬─→ 经典 pipeline ──→ 候选 ROI
     └─→ YOLOv8 检测   ──→ 候选 ROI
                                │
            两路结果合并 → 阈值投票 → 最终判定
```

漏检率从单模型 1.2% 降到 **0.35%**,误报率 4.1%。

## 5. Rust 架构

```text
crates/
├── defect-core/        # 经典算法 + YOLO 推理(可单独单测)
├── defect-service/     # axum HTTP + gRPC 服务
├── defect-camera/      # 海康 SDK 封装(unsafe + bindgen)
├── defect-mes/         # MES 接口客户端
└── defect-cli/         # 命令行调参工具
```

服务关键代码框架:

```rust
pub struct DefectEngine {
    classic:   ClassicPipeline,
    yolo:      YoloV8,
    threshold: f32,
}

impl DefectEngine {
    pub fn judge(&mut self, img: &image::RgbImage) -> anyhow::Result<Verdict> {
        let t0 = std::time::Instant::now();

        // 1. ROI 矫正(模板匹配 + 仿射)
        let roi = self.classic.locate_roi(img)?;

        // 2. 并发跑经典 + 深度
        let (classic_defects, yolo_defects) = rayon::join(
            || self.classic.find_defects(&roi),
            || self.yolo.detect(&roi, 0.25, 0.45).unwrap_or_default(),
        );

        // 3. 决策融合
        let mut all = classic_defects;
        all.extend(yolo_defects.into_iter().map(Into::into));
        all = dedupe_by_iou(all, 0.5);

        let pass = all.iter().all(|d| d.score < self.threshold);
        metrics::histogram!("defect_latency_ms")
            .record(t0.elapsed().as_millis() as f64);

        Ok(Verdict { pass, defects: all })
    }
}
```

## 6. 上线策略

- **第 1 周**:并行运行,只看不动作,人工对比
- **第 2 周**:误报样本回流,模型再训
- **第 3 周**:正式接管气缸,但保留人工质检岗复检
- **第 4 周**:撤掉人工岗,只保留每日抽检

## 7. 长期维护要点

- 每月一次"金标集回归测试",mAP 跌 > 2% 触发告警
- 每季度一次"难例回流再训"
- 镜头脏污自动检测(直方图均值/方差监控)
- 新产品引入,先采 500 张 + 标注 + fine-tune 再上线

## 8. 你能从这个项目讲什么(面试)

- 经典算法 vs 深度学习的取舍
- 类别不平衡处理
- 切图推理与小目标
- 高 recall 业务的阈值与决策
- 7×24 稳定性工程(断电恢复、网络抖动、相机断流)
- 数据闭环搭建
