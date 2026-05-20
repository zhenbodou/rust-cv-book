# 2.1 工具链与 Cargo 项目结构

## 安装 Rust

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
rustup default stable
rustup component add rustfmt clippy rust-analyzer
rustc --version   # 应 ≥ 1.75
```

## 系统依赖

不同 crate 依赖不同系统库:

### macOS

```bash
brew install pkg-config cmake opencv ffmpeg protobuf
```

### Ubuntu/Debian

```bash
sudo apt install -y pkg-config cmake build-essential \
    libopencv-dev libssl-dev \
    libavformat-dev libavcodec-dev libavutil-dev libswscale-dev \
    protobuf-compiler libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev
```

### Windows

推荐 WSL2 + Ubuntu。原生 Windows 装 OpenCV 的折磨我们不让你受。

## 推荐编辑器

VS Code + 这些扩展:

- `rust-analyzer`
- `Even Better TOML`
- `crates`
- `CodeLLDB`(调试)

## 全书统一的 workspace 结构

```text
cv-book-code/
├── Cargo.toml          # workspace 根
├── rust-toolchain.toml
├── .cargo/config.toml  # 编译参数(优化、target-cpu)
├── crates/
│   ├── ch04-pixel/
│   ├── ch05-filter/
│   ├── proj-defect/
│   └── ...
├── assets/             # 图片/视频/模型(用 git-lfs 或不入版本控制)
└── scripts/            # 数据下载、模型转换
```

`Cargo.toml`(workspace 根):

```toml
[workspace]
members  = ["crates/*"]
resolver = "2"

[workspace.package]
edition = "2021"
rust-version = "1.75"

[workspace.dependencies]
image      = "0.25"
imageproc  = "0.25"
ndarray    = "0.16"
nalgebra   = "0.33"
anyhow     = "1"
thiserror  = "2"
tracing    = "0.1"
tracing-subscriber = "0.3"
ort        = { version = "2.0.0-rc.10", features = ["load-dynamic"] }
candle-core = "0.9"
candle-nn   = "0.9"
candle-transformers = "0.9"
opencv     = { version = "0.93", default-features = false, features = ["clang-runtime"] }
tokio      = { version = "1", features = ["full"] }
axum       = "0.8"
serde      = { version = "1", features = ["derive"] }
serde_json = "1"

[profile.release]
opt-level = 3
lto = "fat"
codegen-units = 1
strip = true
```

`.cargo/config.toml`(让二进制利用 CPU 指令集):

```toml
[build]
rustflags = ["-C", "target-cpu=native"]
```

> **注意**:`target-cpu=native` 会让产物绑定当前 CPU,部署到不同机器要换成 `target-cpu=x86-64-v3` 或具体目标。

## 验证

```bash
cargo new --lib crates/hello
cargo build --release
```

能跑通就 OK,我们进 2.2。
