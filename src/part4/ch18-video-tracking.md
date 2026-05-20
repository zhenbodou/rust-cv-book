# 第 18 章 视频与目标跟踪

## 视频处理基础

视频 = 时间维度上的图像序列。两个关键差异:

- **帧率(FPS)**:实时系统至少 25,工业可能 60~120
- **时间一致性**:相邻帧高度相关,可以利用

## 多目标跟踪(MOT)

输入:每一帧的检测结果。输出:**给同一个物体跨帧分配相同的 track_id**。

### 经典 SORT / DeepSORT

```text
对每帧:
  1. 检测器产出 detections
  2. 预测已有 tracks 在当前帧的位置(卡尔曼滤波)
  3. 匈牙利算法做 detection ↔ track 匹配(IoU 或 Re-ID 距离)
  4. 未匹配的 detection 新建 track
  5. 未匹配的 track 累积 misses,>N 次就删除
```

### 现代选择

- **ByteTrack (2022)**:简单、强、不用 Re-ID 也很好
- **BoT-SORT / OC-SORT**:加运动补偿
- **StrongSORT**:DeepSORT 全面升级

## Rust 实现 ByteTrack 骨架

```rust
#[derive(Clone)]
pub struct Track {
    pub id: u64,
    pub bbox: [f32; 4],
    pub score: f32,
    pub cls: usize,
    pub age: u32,
    pub missed: u32,
    // 卡尔曼状态省略
}

pub struct ByteTracker {
    next_id: u64,
    tracks: Vec<Track>,
    high_th: f32, low_th: f32,
    max_missed: u32,
}

impl ByteTracker {
    pub fn update(&mut self, dets: &[crate::Detection]) -> Vec<Track> {
        let (high, low): (Vec<_>, Vec<_>) = dets.iter()
            .partition(|d| d.score >= self.high_th);

        // 1) 高分检测和已有 track 匹配
        let (m1, unmatched_t, unmatched_d_high) =
            associate(&self.tracks, &high, 0.3);
        for (ti, di) in m1 {
            self.tracks[ti].bbox = high[di].xyxy;
            self.tracks[ti].score = high[di].score;
            self.tracks[ti].missed = 0;
            self.tracks[ti].age += 1;
        }

        // 2) 未匹配 track 用低分检测再匹配一次
        let leftover: Vec<&Track> = unmatched_t.iter().map(|i| &self.tracks[*i]).collect();
        let (m2, _, _) = associate_refs(&leftover, &low, 0.5);
        for (ti, di) in m2 {
            let real_idx = unmatched_t[ti];
            self.tracks[real_idx].bbox = low[di].xyxy;
            self.tracks[real_idx].missed = 0;
        }

        // 3) 仍未匹配 track:missed++
        // 4) 高分未匹配检测:新建 track
        for di in unmatched_d_high {
            self.next_id += 1;
            self.tracks.push(Track {
                id: self.next_id,
                bbox: high[di].xyxy,
                score: high[di].score,
                cls: high[di].class_id,
                age: 1, missed: 0,
            });
        }

        // 5) missed 超阈值则删除
        self.tracks.retain(|t| t.missed < self.max_missed);
        self.tracks.clone()
    }
}

fn associate(tracks: &[Track], dets: &[&crate::Detection], iou_th: f32)
    -> (Vec<(usize, usize)>, Vec<usize>, Vec<usize>) { todo!() }

fn associate_refs(tracks: &[&Track], dets: &[&crate::Detection], iou_th: f32)
    -> (Vec<(usize, usize)>, Vec<usize>, Vec<usize>) { todo!() }
```

匈牙利算法可用 `pathfinding` crate。

## 单目标跟踪(SOT)

应用:云台跟踪、运动员追拍、安防"锁定一个人"。

- **KCF / CSRT**:OpenCV 自带,轻量稳定
- **SiamRPN++ / OSTrack / MixFormer**:深度学习,精度更高

```rust
use opencv::{tracking, prelude::*};
let mut tracker = tracking::TrackerCSRT::create(&Default::default())?;
tracker.init(&first_frame, init_bbox)?;
loop {
    let frame = read_frame()?;
    let mut bbox = opencv::core::Rect::default();
    let ok = tracker.update(&frame, &mut bbox)?;
}
```

## 视频解码

接 RTSP/MP4/USB 摄像头,Rust 选择:

```toml
# 选项 1:ffmpeg-next(推荐)
ffmpeg-next = "7"
# 选项 2:gstreamer-rs(管线丰富但复杂)
gstreamer = "0.23"
# 选项 3:opencv 的 VideoCapture(简单粗暴)
opencv = "0.93"
```

完整 RTSP 接入与多路调度在第 22 章。

## 工业用途

- **人流统计**(进/出方向计数,避免重复)
- **车流量、限速测算**
- **不文明行为检测**(乱扔垃圾、闯红灯)
- **安全帽佩戴时长统计**
- **体育数据分析**
