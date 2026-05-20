# 21.3 零拷贝与内存池

每秒处理 30 帧 1080p 图像,每帧 ~6MB,**朴素分配释放每秒就是 180MB/s 的 malloc 压力**——在长程序里会引起内存碎片、GC 抖动(Rust 没 GC 但有 syscall),以及 CPU cache 命中率下降。

## 主流招数

### 1. Buffer 复用

不要 `Vec::new()` 每帧造新缓冲,用一个 `Vec<u8>` 反复 `clear` 后写。

```rust
pub struct Reusable {
    buf: Vec<u8>,
}
impl Reusable {
    pub fn fill(&mut self, src: &[u8]) {
        self.buf.clear();
        self.buf.extend_from_slice(src);
    }
}
```

### 2. 对象池

`object-pool` / 自写 `crossbeam-queue::ArrayQueue` 做 pool:

```rust
use crossbeam_queue::ArrayQueue;
use std::sync::Arc;

pub struct FramePool {
    inner: Arc<ArrayQueue<Vec<u8>>>,
    cap: usize,
}

impl FramePool {
    pub fn new(n: usize, cap: usize) -> Self {
        let q = ArrayQueue::new(n);
        for _ in 0..n { let _ = q.push(vec![0; cap]); }
        Self { inner: Arc::new(q), cap }
    }
    pub fn acquire(&self) -> Vec<u8> {
        self.inner.pop().unwrap_or_else(|| vec![0; self.cap])
    }
    pub fn release(&self, mut v: Vec<u8>) {
        v.clear();
        let _ = self.inner.push(v); // 满了就丢
    }
}
```

实测:30FPS 1080p 推理服务,加了 pool 后 RSS 内存从 1.2GB 降到 380MB,P99 延迟 -8%。

### 3. mmap 大文件

加载几 GB 的模型/数据集,用 `memmap2`,避免一次性读进内存。

### 4. 共享内存(IPC 零拷贝)

多进程协作的视觉系统(解码进程 + 推理进程)之间用 `shared_memory` / `Posix shm` 传 frame,**不经过内核拷贝**。

```toml
shared_memory = "0.12"
```

### 5. GPU pinned memory

CUDA 主机内存用 `cudaMallocHost`(`cudarc::driver::CudaDevice::alloc_host`),H2D/D2H 拷贝速度翻倍。

### 6. NCHW 与 image 内存布局直转

`image` crate 的 `RgbImage` 是 HWC interleaved。常见预处理写法逐像素遍历是真实瓶颈。优化:

```rust
let raw = img.as_raw();          // &[u8],HWC
let n = (img.width() * img.height()) as usize;
let mut chw = vec![0f32; n * 3];
for i in 0..n {
    chw[i]         = raw[i * 3]     as f32 / 255.0;  // R
    chw[i + n]     = raw[i * 3 + 1] as f32 / 255.0;  // G
    chw[i + 2 * n] = raw[i * 3 + 2] as f32 / 255.0;  // B
}
```

这个循环 LLVM 能自动向量化,比逐 `enumerate_pixels()` 快 5~10 倍。

## 度量内存

- `tokio-console` 看异步任务
- `heaptrack` / `valgrind --tool=massif` 找内存峰值
- Linux 容器里盯 `cgroup memory.max_usage_in_bytes`

## 一条经验

> **每帧分配 = 性能慢性病**。一个 7×24 服务里,绝大多数偶发卡顿都能追到"某帧又分配了一个临时 buffer"。先用 pool 兜底,再追细节。
