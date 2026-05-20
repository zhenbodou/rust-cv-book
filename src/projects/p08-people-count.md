# 实战 8:实时人流统计与热力图

> 客户:大型商场、地铁站。需求:实时统计各出入口进/出人数、各区域客流密度热力图、生成每小时/日/月报表。隐私合规(不存人脸)。

## 1. 业务目标

- 单店日均统计准确率 ≥ 97%
- 实时热力图(< 5 秒延迟)前端可视化
- **不识别身份**,只计数和密度统计
- 多商场统一后台,数据驱动选址、人员排班

## 2. 三类任务

| 任务 | 算法 |
|------|------|
| **出入口计数** | 检测 + 跟踪 + 虚拟线圈跨线判定 |
| **区域密度** | 检测 + 区域计数 / 人群密度估计(CSRNet) |
| **热力图** | 多帧累积位置 → 2D KDE |

## 3. 跨线计数 Rust 核心

虚拟线段把场景分两侧,track 中心从一侧跨到另一侧 → 计数 +1。

```rust
#[derive(Clone, Copy, Debug)]
pub enum Side { A, B }

pub struct CrossLine {
    a: (f32, f32), b: (f32, f32),    // 虚拟线段两端点
    prev_side: HashMap<u64, Side>,    // track_id -> 上一帧所在侧
    pub a_to_b: u64, pub b_to_a: u64,
}

impl CrossLine {
    fn side(&self, p: (f32, f32)) -> Side {
        let cross = (self.b.0 - self.a.0) * (p.1 - self.a.1)
                  - (self.b.1 - self.a.1) * (p.0 - self.a.0);
        if cross >= 0.0 { Side::A } else { Side::B }
    }

    pub fn update(&mut self, tracks: &[crate::Track]) {
        let still: HashSet<u64> = tracks.iter().map(|t| t.id).collect();
        for t in tracks {
            let foot = ((t.bbox[0] + t.bbox[2]) / 2.0, t.bbox[3]); // 脚底
            let curr = self.side(foot);
            match (self.prev_side.get(&t.id).copied(), curr) {
                (Some(Side::A), Side::B) => self.a_to_b += 1,
                (Some(Side::B), Side::A) => self.b_to_a += 1,
                _ => {}
            }
            self.prev_side.insert(t.id, curr);
        }
        self.prev_side.retain(|id, _| still.contains(id));
    }
}
```

> **关键细节**:用"脚底"而非框中心,避免高个子比矮个子早跨线;ByteTrack 一定要稳,否则同一人 ID 抖动会重复计数。

## 4. 高密度场景 — 密度估计

人挤人时,检测开始漏,改用密度回归(**CSRNet / DM-Count / P2PNet**):

- 模型输出和图像同分辨率的密度图
- 单张图人数 = 密度图所有像素之和

```rust
pub fn count_from_density(density: &ndarray::Array2<f32>) -> f32 {
    density.iter().sum()
}
```

商场入口和广场,**检测和密度混合用**:稀疏走检测(可跟踪),密集走密度(只算总数)。

## 5. 热力图(KDE)

```rust
use ndarray::Array2;

pub fn heatmap(positions: &[(f32, f32)], w: usize, h: usize, sigma: f32) -> Array2<f32> {
    let mut grid = Array2::<f32>::zeros((h, w));
    let r = (3.0 * sigma).ceil() as i32;
    let inv2s2 = 1.0 / (2.0 * sigma * sigma);
    for &(x, y) in positions {
        let (cx, cy) = (x as i32, y as i32);
        for dy in -r..=r {
            for dx in -r..=r {
                let xx = cx + dx; let yy = cy + dy;
                if xx < 0 || yy < 0 || xx >= w as i32 || yy >= h as i32 { continue; }
                let d2 = (dx * dx + dy * dy) as f32;
                grid[[yy as usize, xx as usize]] += (-d2 * inv2s2).exp();
            }
        }
    }
    grid
}
```

每分钟把累计 positions 重新算一次 heatmap,推给前端 WebSocket / SSE。

## 6. 数据模型

```sql
CREATE TABLE camera (id BIGSERIAL PRIMARY KEY, store_id BIGINT, name TEXT, lines JSONB, zones JSONB);
CREATE TABLE counter_event (
  id BIGSERIAL PRIMARY KEY,
  camera_id BIGINT,
  ts TIMESTAMPTZ,
  direction TEXT,  -- 'in' / 'out'
  count INT
);
CREATE INDEX ON counter_event (camera_id, ts);
```

## 7. 报表

- 实时:WebSocket 推送
- 小时/日:Postgres 物化视图 + cron
- 月报:导出 Excel,带同比环比

## 8. 隐私合规

- **不存人脸图、不存身份**——所有图像分析完即丢
- 长期只存计数数字
- 可视化热力图分辨率限制(不能反推单人轨迹)
- 通过 ISO 27701 / GDPR 评估

## 9. 项目数据

| 部署规模 | 单服务器 8 路 1080p 摄像头 |
|----------|---------------------------|
| 单路 FPS | 实时 25 |
| 计数准确率 | 97.8%(白天)/ 93%(夜间) |
| 热力图刷新 | 5 秒 |
| 月活商场 | 200+ |
| 月数据量 | 4 亿条计数事件 |

## 10. 你能讲的工程亮点

- ByteTrack 在拥挤场景的稳定性调优
- 检测 + 密度估计的切换逻辑
- 跨线计数中的脚底估计、ID 抖动处理
- 隐私合规设计(数据最小化原则)
- WebSocket / SSE 实时推送的背压设计
