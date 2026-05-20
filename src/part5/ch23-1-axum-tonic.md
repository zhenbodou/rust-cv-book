# 23.1 axum + tonic 构建 CV 微服务

## 协议选择

| 协议 | 何时用 |
|------|--------|
| **HTTP + JSON (axum)** | 对外开放、Web/移动客户端、上传图片 |
| **gRPC (tonic)** | 内部微服务、高吞吐、流式接口、强类型 |
| **WebSocket** | 持续推送结果(实时检测 + 前端可视化) |
| **MQTT** | 边缘设备 → 云端,低带宽弱网 |

工业项目常见组合:**对外 HTTP + 内部 gRPC + 边缘 MQTT**。

## axum HTTP 服务示例:上传图片做检测

```toml
[dependencies]
axum = { version = "0.8", features = ["multipart"] }
tokio = { version = "1", features = ["full"] }
tower = "0.5"
serde = { version = "1", features = ["derive"] }
serde_json = "1"
anyhow = "1"
tracing = "0.1"
tracing-subscriber = "0.3"
image = "0.25"
ort = "2.0.0-rc.10"
```

```rust
use axum::{
    extract::{Multipart, State},
    http::StatusCode,
    response::Json,
    routing::post,
    Router,
};
use serde::Serialize;
use std::sync::Arc;
use tokio::sync::Mutex;

#[derive(Serialize)]
struct DetectResp {
    cost_ms: u64,
    detections: Vec<DetItem>,
}

#[derive(Serialize)]
struct DetItem {
    class_id: usize,
    score: f32,
    xyxy: [f32; 4],
}

struct AppState {
    yolo: Mutex<crate::yolo::YoloV8>, // 14.2 节的实现
}

async fn detect(
    State(state): State<Arc<AppState>>,
    mut mp: Multipart,
) -> Result<Json<DetectResp>, (StatusCode, String)> {
    let mut bytes = None;
    while let Some(field) = mp.next_field().await
        .map_err(|e| (StatusCode::BAD_REQUEST, e.to_string()))?
    {
        if field.name() == Some("image") {
            bytes = Some(field.bytes().await
                .map_err(|e| (StatusCode::BAD_REQUEST, e.to_string()))?);
        }
    }
    let bytes = bytes.ok_or((StatusCode::BAD_REQUEST, "no image".into()))?;

    let img = image::load_from_memory(&bytes)
        .map_err(|e| (StatusCode::BAD_REQUEST, e.to_string()))?
        .to_rgb8();

    let t0 = std::time::Instant::now();
    let dets = {
        let mut y = state.yolo.lock().await;
        y.detect(&img, 0.25, 0.45)
            .map_err(|e| (StatusCode::INTERNAL_SERVER_ERROR, e.to_string()))?
    };
    let cost_ms = t0.elapsed().as_millis() as u64;

    Ok(Json(DetectResp {
        cost_ms,
        detections: dets.into_iter().map(|d| DetItem {
            class_id: d.class_id, score: d.score, xyxy: d.xyxy,
        }).collect(),
    }))
}

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    tracing_subscriber::fmt::init();
    let state = Arc::new(AppState {
        yolo: Mutex::new(crate::yolo::YoloV8::new("yolov8n.onnx", 80)?),
    });
    let app = Router::new()
        .route("/healthz", axum::routing::get(|| async { "ok" }))
        .route("/detect", post(detect))
        .with_state(state);

    let listener = tokio::net::TcpListener::bind("0.0.0.0:8080").await?;
    tracing::info!("listening on 0.0.0.0:8080");
    axum::serve(listener, app).await?;
    Ok(())
}
```

测试:

```bash
curl -F "image=@bus.jpg" http://localhost:8080/detect | jq .
```

## tonic gRPC 服务示例

`proto/det.proto`:

```protobuf
syntax = "proto3";
package det;

service Detector {
    rpc Detect (DetectRequest) returns (DetectResponse);
    rpc DetectStream (stream Frame) returns (stream FrameResult);
}

message DetectRequest { bytes image = 1; }
message DetectResponse { repeated Det dets = 1; uint64 cost_ms = 2; }
message Det { uint32 class_id = 1; float score = 2; repeated float xyxy = 3; }

message Frame { bytes image = 1; uint64 frame_id = 2; }
message FrameResult { uint64 frame_id = 1; repeated Det dets = 2; }
```

`build.rs`:

```rust
fn main() {
    tonic_build::compile_protos("proto/det.proto").unwrap();
}
```

服务端实现见 tonic 官方模板,核心调用同上。**流式接口(`DetectStream`)适合视频场景**,客户端连一次,持续推帧推结果。

## 关键工程细节

- **Session 不是 Send-safe 共享**:用 `Mutex<Session>`,或每路一个 worker
- **超时控制**:`tower::timeout::Timeout` 中间件,防止单请求拖垮服务
- **限流**:`tower::limit::ConcurrencyLimit`,GPU 一次最多并发 N
- **请求体大小**:axum 默认 2MB,大图要 `DefaultBodyLimit::max(50 * 1024 * 1024)`
- **健康检查**:`/healthz`(快)和 `/readyz`(模型已加载)
- **优雅停机**:`axum::serve(...).with_graceful_shutdown(...)`,让在途请求处理完
