# 21.1 多线程与 SIMD

## 流水线并行 vs 数据并行

```text
流水线并行(Pipeline):
  Decoder ─→ [chan] ─→ Preprocess ─→ [chan] ─→ Inference ─→ [chan] ─→ Postprocess
   线程1               线程2                    线程3                   线程4

数据并行(Data Parallel):
  Batch[0..8] ──┐
  Batch[8..16] ─┼─→ 多个 GPU/CPU worker 并发跑同一阶段
  ...           ─┘
```

CV 流水线通常**两者结合**:整体流水线 + 推理阶段 batch 化。

## Rayon:数据并行神器

`rayon` 让 Rust 集合操作并行化几乎零成本:

```rust
use rayon::prelude::*;

let results: Vec<_> = images.par_iter()
    .map(|img| preprocess(img))
    .collect();
```

适合:批量预处理、批量画框、批量保存。**不要**在 rayon 里再用 tokio,反过来也不行。

## tokio + channel 做流水线

```rust
use tokio::sync::mpsc;

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let (tx1, mut rx1) = mpsc::channel::<RawFrame>(32);
    let (tx2, mut rx2) = mpsc::channel::<Tensor>(32);
    let (tx3, mut rx3) = mpsc::channel::<Detections>(32);

    // 解码
    tokio::spawn(async move {
        loop {
            let frame = decode_next().await?;
            tx1.send(frame).await?;
        }
        Ok::<_, anyhow::Error>(())
    });

    // 预处理(CPU 重,放 spawn_blocking)
    tokio::spawn(async move {
        while let Some(f) = rx1.recv().await {
            let t = tokio::task::spawn_blocking(move || preprocess(f)).await??;
            tx2.send(t).await?;
        }
        Ok::<_, anyhow::Error>(())
    });

    // 推理(独占 GPU,串行队列即可)
    tokio::spawn(async move {
        while let Some(t) = rx2.recv().await {
            let d = run_inference(&t)?;
            tx3.send(d).await?;
        }
        Ok::<_, anyhow::Error>(())
    });

    // 后处理 / 业务
    while let Some(d) = rx3.recv().await {
        handle(d).await;
    }
    Ok(())
}
```

**Channel 容量决定背压**:满了上游就阻塞,自然削峰。

## SIMD

CPU 一次能算 8/16 个像素而不是 1 个。

### 自动向量化

`-C target-cpu=native` + `--release` 配合,LLVM 会自动向量化循环。配套写法:

```rust
// ✗ 不利于向量化
for (x, y, p) in img.enumerate_pixels() { ... }

// ✓ 连续切片操作,容易被向量化
let raw: &[u8] = img.as_raw();
let out: Vec<u8> = raw.iter().map(|&v| (v as u16 * 3 / 2).min(255) as u8).collect();
```

### 显式 SIMD

```toml
[dependencies]
wide = "0.7"
```

```rust
use wide::u8x16;
// 一次处理 16 字节
for chunk in raw.chunks_exact(16) {
    let v = u8x16::new(chunk.try_into().unwrap());
    // 操作...
}
```

或用 nightly 的 `std::simd`(`portable_simd`),便于一份代码跑 SSE/AVX/NEON。

### 实测收益

- 灰度化:**3~6×**
- LUT 应用:**2~4×**(其实是 cache 友好)
- 模板匹配 NCC:**5~10×**

## CPU 亲和性

实时系统(传送带)推理线程要**绑核**,避免被调度走:

```toml
core_affinity = "0.8"
```

```rust
let core_ids = core_affinity::get_core_ids().unwrap();
core_affinity::set_for_current(core_ids[3]);
```

## 实用经验

- 用 `cargo flamegraph` / `samply` 找瓶颈,**不要凭直觉优化**
- 内存分配是隐藏杀手 → 21.3 节讲内存池
- 一个简单流水线优先做对,再优化(过早优化是工程灾难)
