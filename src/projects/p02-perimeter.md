# 实战 2:智慧园区周界入侵告警

> 客户:大型工业园区。需求:24 小时监控围墙周界,有人翻越/进入禁区立即告警,联动声光报警 + 推送保安。**误报率 < 1 次/路/天**(否则保安疲劳)。

## 1. 业务挑战

- **极低误报率要求**:风吹草动、流浪猫、夜间灯光、雨雪……每个都可能误报
- 24 路 1080p RTSP 流,30 FPS,**单服务器**支撑
- 夜间红外画面、白天彩色画面**模型表现差异大**

## 2. 系统架构

```text
24× IPC ──RTSP──→ 拉流/解码 worker ──→ 帧分发 ──→ 推理调度 ──→ 业务后处理
                                                       │            │
                                                       │            ├─ 入库(Postgres + S3 视频片段)
                                                       │            ├─ MQTT 推送告警
                                                       │            └─ HTTP API 给前端
                                                       │
                                                       └─ 多模型:YOLOv8 + 跟踪 + 行为分析
```

## 3. 算法流水线

```text
帧 ──→ 帧间差分(快速过滤静态)──→ YOLOv8 (person/animal) ──→
   ByteTrack 跟踪 ──→ 入侵规则判定(电子围栏多边形) ──→
   持续 N 秒确认 ──→ 二级模型复核 ──→ 告警
```

### 关键技巧

- **运动门控**:前 0.3 秒帧差小于阈值的画面**直接跳过推理**,GPU 省 60%+
- **电子围栏**:用户在前端画多边形,Rust 端 point-in-polygon 判定
- **持续时间过滤**:目标进入禁区需停留 2 秒才告警,排除穿过性目标
- **二级复核**:小目标(< 50px)用 ResNet-18 二分类(person / not),拒掉狗、塑料袋

## 4. Rust 关键代码

### 帧间差分快速门控

```rust
pub struct MotionGate {
    prev: Option<image::GrayImage>,
    th: f32,
}
impl MotionGate {
    pub fn should_run(&mut self, img: &image::GrayImage) -> bool {
        let curr = imageproc::filter::box_filter(img, 4, 4);
        let run = match &self.prev {
            None => true,
            Some(p) => mean_abs_diff(p, &curr) > self.th,
        };
        self.prev = Some(curr);
        run
    }
}

fn mean_abs_diff(a: &image::GrayImage, b: &image::GrayImage) -> f32 {
    let n = (a.width() * a.height()) as u64;
    let mut s = 0u64;
    for (pa, pb) in a.pixels().zip(b.pixels()) {
        s += (pa.0[0] as i32 - pb.0[0] as i32).unsigned_abs() as u64;
    }
    s as f32 / n as f32
}
```

### 电子围栏

```rust
pub fn point_in_polygon(p: (f32, f32), poly: &[(f32, f32)]) -> bool {
    let mut inside = false;
    let n = poly.len();
    let mut j = n - 1;
    for i in 0..n {
        let (xi, yi) = poly[i];
        let (xj, yj) = poly[j];
        if ((yi > p.1) != (yj > p.1))
            && (p.0 < (xj - xi) * (p.1 - yi) / (yj - yi + 1e-6) + xi)
        {
            inside = !inside;
        }
        j = i;
    }
    inside
}
```

### 入侵确认

```rust
pub struct DwellChecker {
    enter_at: HashMap<u64, std::time::Instant>, // track_id -> 首次进入时间
    confirm_secs: f32,
}
impl DwellChecker {
    pub fn update(&mut self, tracks: &[crate::Track], poly: &[(f32, f32)]) -> Vec<u64> {
        let mut alarms = Vec::new();
        let now = std::time::Instant::now();
        let still: HashSet<u64> = tracks.iter().map(|t| t.id).collect();

        for t in tracks {
            let center = (
                (t.bbox[0] + t.bbox[2]) / 2.0,
                (t.bbox[1] + t.bbox[3]) / 2.0,
            );
            if point_in_polygon(center, poly) {
                let entry = self.enter_at.entry(t.id).or_insert(now);
                if now.duration_since(*entry).as_secs_f32() >= self.confirm_secs {
                    alarms.push(t.id);
                }
            } else {
                self.enter_at.remove(&t.id);
            }
        }
        // 清理失踪 track
        self.enter_at.retain(|id, _| still.contains(id));
        alarms
    }
}
```

## 5. 24 路并发要点

- 每路一个 tokio task,**独立解码线程 + 共享推理队列**
- 推理 worker 用 dynamic batching(23.2)
- 单卡 RTX 4070 实测:24 路 5FPS 均衡 + 高频路 15FPS,GPU 用率 70%
- **重要**:解码用硬件解码(NVDEC),否则 CPU 直接打满

## 6. 告警去重与降噪

- 同一 track 5 分钟内只告警一次
- 雨/雪/雾天**自动调高确认时长**(气象 API + 图像清晰度判断)
- "易误报区域"(树枝、广告牌)允许后台标注掩膜永久屏蔽

## 7. 联动与运维

- MQTT topic:`alarm/{site}/{camera}/intrusion`
- 视频片段(前 5 秒 + 后 10 秒)异步落 S3,告警 payload 带 URL
- Grafana 看板:每路告警频次 / 误报率(保安反馈表回填)
- 节假日 / 值班模式切换:告警等级和分发名单动态变

## 8. 项目复盘

| 阶段 | 误报率 | 漏报率 | 关键改动 |
|------|--------|--------|---------|
| v1 单模型 | 18 次/路/天 | 1% | 直接 YOLO + 围栏 |
| v2 + 运动门控 + 持续时间 | 5 次 | 1.2% | 排除穿过/晃动 |
| v3 + 二级复核 + 天气自适应 | **0.4 次** | 1.5% | 雨雪天误报清零 |

代价:每张图多过一次小模型,延迟 +30ms,但**完全可接受**。
