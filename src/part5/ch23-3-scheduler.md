# 23.3 多模型调度与 GPU 共享

实际项目里,一个服务往往同时跑多个模型:**检测 + 跟踪 + 属性识别 + OCR + ReID + ...**。GPU 是稀缺资源,要精细调度。

## 三种共享 GPU 的方式

### 1. 多模型同进程

最简单:一个进程加载所有模型,共享 CUDA Context,显存按需分配。

```rust
pub struct Engines {
    pub detector:  Mutex<Session>,   // YOLOv8
    pub plate_rec: Mutex<Session>,   // 车牌识别
    pub face:      Mutex<Session>,   // 人脸
    pub embedding: Mutex<Session>,   // ReID
}
```

优点:零拷贝(GPU 显存直接传)。缺点:任一模型崩溃整个服务挂。

### 2. 多进程 + IPC

每个模型独立进程,通过 gRPC / shared memory 通信。**故障隔离更好**。
代价:跨进程显存拷贝(GPU↔CPU↔GPU),延迟增加。

### 3. NVIDIA MPS / MIG

NVIDIA 官方 GPU 共享:

- **MPS (Multi-Process Service)**:多进程共享一张卡,kernel 时分复用
- **MIG (Multi-Instance GPU)**:A100/H100 把一张卡切成 7 个独立小卡

工业部署 A100 时常用 MIG 给不同业务分配独立资源。

## 调度策略

```rust
pub enum Priority { Realtime, High, Normal, Batch }

pub struct ScheduledReq {
    pub priority: Priority,
    pub deadline: std::time::Instant,
    pub task: InferReq,
}

// 用 BinaryHeap 实现优先级队列
use std::collections::BinaryHeap;
```

实时检测(摄像头实时画面)优先级 > 离线视频分析 > 批量历史数据。

## DAG 流水线

车牌识别真实流程:**检测车 → 检测车牌 → 矫正 → 识别字符**。
用 DAG 调度,每一节点独立 worker,前后用 channel 串起来:

```rust
// pseudo
let (tx_car, rx_car)     = mpsc::channel(64);
let (tx_plate, rx_plate) = mpsc::channel(64);
let (tx_text, rx_text)   = mpsc::channel(64);

spawn_worker("car_detect",   rx_frame, tx_car);
spawn_worker("plate_detect", rx_car,   tx_plate);
spawn_worker("plate_rec",    rx_plate, tx_text);
```

每个 worker 内部可以独立批量化、独立选 GPU。

## 显存管理

`ort` 默认每个 Session 一个 CUDA arena,显存占用可能比"理论值"高几倍。压制:

```rust
use ort::execution_providers::CUDAExecutionProvider;
let cuda = CUDAExecutionProvider::default()
    .with_device_id(0)
    .with_memory_limit(2 * 1024 * 1024 * 1024); // 2GB 上限
let s = Session::builder()?
    .with_execution_providers([cuda.build()])?
    .commit_from_file(path)?;
```

## 模型懒加载与卸载

冷热门模型:

- 高频(检测)常驻显存
- 低频(某个特殊属性识别)按需加载,空闲 N 分钟卸载

```rust
pub struct ModelCache {
    sessions: dashmap::DashMap<String, (Session, std::time::Instant)>,
}
```

后台定时器扫一遍,过期就 drop。

## 监控关键指标

- 每模型 P50/P95/P99 延迟
- 每模型 QPS
- 队列深度(超阈值告警)
- GPU 利用率 / 显存占用 / 温度
- 单帧 e2e 时间(从入队到出队)
