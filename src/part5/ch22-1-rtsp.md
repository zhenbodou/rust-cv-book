# 22.1 RTSP / GB28181 / WebRTC

## RTSP(Real Time Streaming Protocol)

安防摄像头(海康、大华、宇视、Axis、TP-Link)99% 支持 RTSP。

```text
rtsp://username:password@192.168.1.64:554/Streaming/Channels/101
```

主码流(101)清晰,子码流(102)轻量。**做检测一般走子码流**,省带宽和算力。

### 关键参数

- **传输**:TCP(可靠)/ UDP(低延迟)。多路并发 + 公网传输用 TCP。
- **编码**:H.264 / H.265。后者带宽省一半,但解码贵 1.5×。
- **GOP**:I 帧间隔,影响断流恢复速度。建议 1~2 秒。
- **延迟**:厂家默认 200~500ms,可调到 ~100ms。

### 常见坑

- **海康 / 大华登录失败**:用户名密码大小写敏感,特殊字符要 URL 编码
- **断流自动重连**:几乎每天都会断,代码必须有重连
- **时间戳跳变**:摄像头重启会让 PTS 重置,要兜底
- **黑屏 / 花屏**:I 帧丢失,工程上忽略或显示"无信号"占位

## GB/T 28181

中国安防国标,**公安、交通项目几乎必须支持**。

- 信令走 SIP
- 媒体流走 RTP(PS 封装 H.264/H.265)
- 上下级平台对接

Rust 端要自己实现 SIP 客户端(`rsip`、`tokio-sip` 等社区库),或调用 ZLMediaKit / Monibuca 等开源 GB28181 网关,再用 RTSP/HLS 拉给推理服务。

> 工程经验:不要自己从零写 28181,**用 ZLMediaKit 转 RTSP** 给 Rust 服务消费。

## WebRTC

低延迟双向流(< 200ms),浏览器原生支持。CV 应用:

- 远程巡检画面
- AR / 远程协助
- 直播带货商品识别

Rust 库:`webrtc-rs`(社区比较活跃)。

## 拉流策略

| 场景 | 选谁 |
|------|------|
| 安防摄像头 | RTSP |
| 国标平台对接 | 经 28181 网关转 RTSP |
| 浏览器实时 | WebRTC + HLS 降级 |
| 录像回放 | HTTP-FLV / HLS / DASH |
| 工业相机 | GigE Vision / USB3 Vision SDK |

## 多路并发架构

```text
RTSP 摄像头 ──┐
RTSP 摄像头 ──┼─→ 多线程拉流 + 解码(GStreamer/FFmpeg)
RTSP 摄像头 ──┘        │
                       ├─→ 帧分发(tokio broadcast / mpsc)
                       │
                  ┌────┴────┐
                  ▼         ▼
              算法 worker 1   算法 worker 2  ...
```

每路一个解码线程,**帧通过 channel 喂给推理**。算力不够时丢帧,优先保实时性。
