# 23.2 任务队列与异步推理

## 为什么需要队列

直接 `Mutex<Session>` 串行,在高并发下 P99 延迟爆炸。生产架构:

```text
HTTP/gRPC handler ─→ enqueue(req) ─→ Channel ─→ Worker(GPU) ─→ result via oneshot
                ◀──────────────────────────────────── handler 收到 oneshot 返回
```

handler 不直接持锁,**只把请求扔进队列等回声**。GPU worker 自己控制 batch / 并发。

## Rust 实现:推理队列 + Batch

```rust
use tokio::sync::{mpsc, oneshot};
use std::time::Duration;

pub struct InferReq {
    pub input: ndarray::Array4<f32>,
    pub reply: oneshot::Sender<anyhow::Result<Vec<crate::Detection>>>,
}

pub struct InferQueue {
    tx: mpsc::Sender<InferReq>,
}

impl InferQueue {
    pub fn spawn(model_path: &str, batch: usize, max_wait_ms: u64) -> anyhow::Result<Self> {
        let (tx, mut rx) = mpsc::channel::<InferReq>(1024);
        let mut yolo = crate::yolo::YoloV8::new(model_path, 80)?;

        std::thread::spawn(move || {
            // 单线程 GPU 推理 worker
            loop {
                // 等第一个请求(阻塞)
                let Some(first) = rx.blocking_recv() else { break };
                let mut batch_reqs = vec![first];

                // 攒 batch 直到满或超时
                let deadline = std::time::Instant::now() + Duration::from_millis(max_wait_ms);
                while batch_reqs.len() < batch {
                    let remain = deadline.saturating_duration_since(std::time::Instant::now());
                    if remain.is_zero() { break; }
                    match rx.try_recv() {
                        Ok(r) => batch_reqs.push(r),
                        Err(_) => {
                            std::thread::sleep(Duration::from_millis(1));
                        }
                    }
                }

                // 拼 batch 推理
                let inputs: Vec<_> = batch_reqs.iter().map(|r| r.input.clone()).collect();
                let results = yolo.detect_batch(&inputs); // 假设已实现批推理

                for (req, res) in batch_reqs.into_iter().zip(results.into_iter()) {
                    let _ = req.reply.send(res);
                }
            }
        });
        Ok(Self { tx })
    }

    pub async fn infer(&self, input: ndarray::Array4<f32>)
        -> anyhow::Result<Vec<crate::Detection>>
    {
        let (tx, rx) = oneshot::channel();
        self.tx.send(InferReq { input, reply: tx }).await
            .map_err(|_| anyhow::anyhow!("queue closed"))?;
        rx.await.map_err(|e| anyhow::anyhow!("worker dropped: {e}"))?
    }
}
```

handler 里:

```rust
async fn detect(State(s): State<Arc<AppState>>, /*...*/) -> ... {
    let input = preprocess(&img);
    let dets = s.queue.infer(input).await?;
    Ok(Json(dets))
}
```

## 批量化(dynamic batching)的收益

实测 RTX 3060 + YOLOv8n:

| Batch | 吞吐(图/秒) |
|-------|--------------|
| 1 | 160 |
| 4 | 380 |
| 8 | 520 |
| 16 | 680 |

GPU 利用率从 30% 飙到 85%。Triton Inference Server 大火的核心特性就是这个。

## 离线 / 持久化任务队列

OCR、视频分析这种几秒~几分钟的任务,不能让 HTTP 请求挂着等。架构:

```text
HTTP /submit  → 写入数据库(任务表)+ 投递 MQ(NATS / Redis Stream / RabbitMQ)
HTTP /result  → 查数据库
Worker ←─ 消费 MQ,跑模型,写回数据库 + 推送 webhook
```

Rust 库:

- **NATS**:`async-nats`,极简,推荐
- **Redis Stream**:`redis-rs`
- **RabbitMQ**:`lapin`
- **Kafka**:`rdkafka`

## 任务状态机

```text
PENDING → RUNNING → SUCCESS
              └──→ FAILED(可重试)
              └──→ TIMEOUT
```

带超时和重试逻辑,关键是 **idempotency**(同一 task_id 重复消费结果一致)。
