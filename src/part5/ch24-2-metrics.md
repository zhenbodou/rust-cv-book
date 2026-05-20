# 24.2 Prometheus + Grafana 指标

## CV 服务必须暴露的指标

| 名字 | 类型 | 含义 |
|------|------|------|
| `cv_requests_total{model,status}` | Counter | 总请求数 |
| `cv_request_duration_seconds{model,stage}` | Histogram | 各阶段耗时 |
| `cv_queue_depth{model}` | Gauge | 队列堆积 |
| `cv_inference_batch_size{model}` | Histogram | 实际批大小 |
| `cv_gpu_memory_bytes` | Gauge | 显存占用 |
| `cv_stream_alive{camera_id}` | Gauge | 视频流是否活跃 |
| `cv_dropped_frames_total{camera_id}` | Counter | 丢帧数 |
| `cv_detections_total{class}` | Counter | 业务事件计数 |

## Rust 接入 Prometheus

```toml
metrics = "0.24"
metrics-exporter-prometheus = "0.16"
```

```rust
use metrics::{counter, histogram, gauge, describe_counter, describe_histogram};
use metrics_exporter_prometheus::PrometheusBuilder;

fn init_metrics() -> anyhow::Result<()> {
    PrometheusBuilder::new()
        .with_http_listener(([0, 0, 0, 0], 9090))
        .install()?;
    describe_counter!("cv_requests_total", "Total inference requests");
    describe_histogram!("cv_request_duration_seconds", "End-to-end latency");
    Ok(())
}

async fn detect(/*...*/) {
    let t0 = std::time::Instant::now();
    let res = run_inference().await;
    let status = if res.is_ok() { "ok" } else { "err" };
    counter!("cv_requests_total", "model" => "yolov8", "status" => status).increment(1);
    histogram!("cv_request_duration_seconds", "model" => "yolov8", "stage" => "e2e")
        .record(t0.elapsed().as_secs_f64());
}
```

## Grafana Dashboard 关键面板

1. **QPS / 错误率**(SRE 黄金信号)
2. **延迟分位数**(P50/P95/P99,看尾延迟)
3. **队列深度**(超阈值告警 = 算力不足)
4. **GPU 利用率 / 显存**(`dcgm-exporter`)
5. **视频流健康度**(`cv_stream_alive` 总和)
6. **业务指标**(每分钟告警数、识别成功率)

## 告警规则示例

```yaml
groups:
- name: cv
  rules:
  - alert: HighLatency
    expr: histogram_quantile(0.95, rate(cv_request_duration_seconds_bucket[5m])) > 1.0
    for: 5m
    annotations: { summary: "P95 latency > 1s" }

  - alert: StreamDown
    expr: cv_stream_alive == 0
    for: 1m
    annotations: { summary: "Camera {{ $labels.camera_id }} disconnected" }

  - alert: GpuMemHigh
    expr: cv_gpu_memory_bytes / 1e9 > 9
    for: 2m
    annotations: { summary: "GPU mem >9GB, OOM risk" }
```

## 日志:tracing + OTLP

```toml
tracing = "0.1"
tracing-subscriber = { version = "0.3", features = ["env-filter", "json"] }
opentelemetry = "0.24"
opentelemetry-otlp = "0.17"
tracing-opentelemetry = "0.25"
```

结构化 JSON 日志 → Loki / ELK 检索。每个请求带 `trace_id`,跨服务串起来。

## 调试小工具

- `tokio-console`:看异步任务实时状态
- `samply` / `cargo flamegraph`:CPU 火焰图
- `nvtop` / `nvidia-smi dmon`:GPU 监控
- 自建"调试图"接口:把某帧的检测结果画出来直接返回 PNG,**远程排查神器**
