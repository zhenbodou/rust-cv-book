# 22.2 GStreamer / FFmpeg Rust 绑定

## ffmpeg-next:解码万金油

```toml
ffmpeg-next = "7"
```

### 拉 RTSP 并取每一帧 RGB

```rust
use ffmpeg_next as ffmpeg;
use ffmpeg::format::{input_with_dictionary, Pixel};
use ffmpeg::software::scaling::{context::Context as Sws, flag::Flags};

pub fn play_rtsp(url: &str, mut on_frame: impl FnMut(&image::RgbImage)) -> anyhow::Result<()> {
    ffmpeg::init()?;

    // 关键选项:走 TCP、超时
    let mut opts = ffmpeg::Dictionary::new();
    opts.set("rtsp_transport", "tcp");
    opts.set("stall_timeout", "5000000");
    opts.set("max_delay", "500000");

    let mut ictx = input_with_dictionary(&url.to_string(), opts)?;
    let stream = ictx.streams().best(ffmpeg::media::Type::Video)
        .ok_or_else(|| anyhow::anyhow!("no video"))?;
    let stream_idx = stream.index();
    let codec = ffmpeg::codec::context::Context::from_parameters(stream.parameters())?;
    let mut decoder = codec.decoder().video()?;

    let mut sws = Sws::get(
        decoder.format(), decoder.width(), decoder.height(),
        Pixel::RGB24,    decoder.width(), decoder.height(),
        Flags::BILINEAR,
    )?;

    for (s, packet) in ictx.packets() {
        if s.index() != stream_idx { continue; }
        decoder.send_packet(&packet)?;
        let mut frame = ffmpeg::frame::Video::empty();
        while decoder.receive_frame(&mut frame).is_ok() {
            let mut rgb = ffmpeg::frame::Video::empty();
            sws.run(&frame, &mut rgb)?;
            // 拷出来构造 image::RgbImage
            let w = rgb.width(); let h = rgb.height();
            let stride = rgb.stride(0);
            let data = rgb.data(0);
            let mut buf = Vec::with_capacity((w * h * 3) as usize);
            for y in 0..h as usize {
                buf.extend_from_slice(&data[y * stride..y * stride + (w * 3) as usize]);
            }
            let img = image::RgbImage::from_raw(w, h, buf).unwrap();
            on_frame(&img);
        }
    }
    Ok(())
}
```

### 硬解码

```rust
opts.set("hwaccel", "cuda");          // NVIDIA
// 或
opts.set("hwaccel", "vaapi");         // Intel/AMD on Linux
// 或
opts.set("hwaccel", "videotoolbox");  // macOS
```

8 路 1080p 视频,**软解 1 张 CPU 占满,硬解 1 张 GPU 占 5%**。生产中是必做项。

## gstreamer-rs:管线即代码

```toml
gstreamer = "0.23"
gstreamer-app = "0.23"
gstreamer-video = "0.23"
```

GStreamer 用"管道字符串"声明流处理:

```rust
use gstreamer as gst;
use gst::prelude::*;

gst::init()?;
let pipeline = gst::parse::launch(
    "rtspsrc location=rtsp://... ! rtph264depay ! h264parse ! avdec_h264 ! \
     videoconvert ! video/x-raw,format=RGB ! appsink name=sink emit-signals=true sync=false"
)?.downcast::<gst::Pipeline>().unwrap();

let appsink = pipeline.by_name("sink").unwrap()
    .downcast::<gstreamer_app::AppSink>().unwrap();
appsink.set_callbacks(
    gstreamer_app::AppSinkCallbacks::builder()
        .new_sample(|sink| {
            let sample = sink.pull_sample().map_err(|_| gst::FlowError::Eos)?;
            let buffer = sample.buffer().unwrap();
            let map = buffer.map_readable().unwrap();
            // map.as_slice() 是一帧 RGB
            // -> 转 image::RgbImage 推下游
            Ok(gst::FlowSuccess::Ok)
        }).build()
);
pipeline.set_state(gst::State::Playing)?;
```

特点:**插件丰富(NVDEC/VAAPI 都是即插即用)、稳定性极强**,生产首选。代价是上手陡。

## 选型建议

- 单纯解码、轻量化 → **ffmpeg-next**
- 多路 + 转码 + 录像 + RTMP 推流复杂场景 → **gstreamer-rs**
- 实在搞不定 → 用 OpenCV 的 `VideoCapture` 应付一下

## 健壮性套路

```rust
loop {
    match play_rtsp(url, &mut handler) {
        Ok(_)  => tracing::warn!("stream EOF, reconnecting in 2s"),
        Err(e) => tracing::error!("rtsp error: {e:#}, reconnecting in 5s"),
    }
    tokio::time::sleep(std::time::Duration::from_secs(5)).await;
}
```

每路视频独立任务,**单路挂掉不影响其他路**,这是项目验收的硬性要求。
