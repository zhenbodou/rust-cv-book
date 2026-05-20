# 2.1 工具链与 Cargo 项目结构

> **这一节做什么?** 把"开始写代码"之前要装的东西一次性装好,并且**真的写一个能看见效果的小程序**,确认环境没问题。
>
> **看不懂的命令直接复制粘贴**——你不需要理解每一个参数,**能跑通就够了**。后面用到了我们再回头讲。
>
> **整节预计耗时**:30~60 分钟(大头是下载和编译,你可以泡杯咖啡)。

## 我们要装哪些东西?为什么?

先给你一张全景图,让你心里有数。下面要装的东西分**三层**:

```text
┌─────────────────────────────────────────────────┐
│  第 3 层:你的代码 (.rs 文件)                       │
├─────────────────────────────────────────────────┤
│  第 2 层:Rust 工具链 (rustc 编译器 + cargo 包管理)  │
├─────────────────────────────────────────────────┤
│  第 1 层:系统库 (OpenCV / FFmpeg / ...,用 C 写的) │
└─────────────────────────────────────────────────┘
```

- **第 1 层(系统库)**:OpenCV、FFmpeg 这些是上世纪用 C/C++ 写的"老牌"图像/视频库,Rust 的 CV 生态目前还离不开它们——很多 Rust crate 其实是这些 C 库的"翻译层"。
- **第 2 层(Rust 工具链)**:`rustc` 是 Rust 编译器,`cargo` 是 Rust 的"包管理器 + 构建工具"(类比 Python 的 `pip` + `python` 合体)。
- **第 3 层(你的代码)**:这本书要写的所有 `.rs` 文件。

下面我们从第 2 层开始装(第 2 层是必装的;第 1 层先装一部分,后面用到再补)。

## 第一步:安装 Rust 本身

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

这条命令做的事:**从 Rust 官网下一个叫 `rustup` 的小程序,让它帮你管理 Rust**。

装完之后,**关掉终端再开一个**(让环境变量生效),然后:

```bash
rustup default stable                              # 选"稳定版"作为默认
rustup component add rustfmt clippy rust-analyzer  # 装 3 个常用工具
rustc --version                                    # 看版本
```

你应该看到类似这样的输出:

```text
rustc 1.80.0 (xxxxxx 2024-xx-xx)
```

只要数字 **≥ 1.75** 就够用。

> 💡 **刚装的那 3 个工具是干嘛的?**
> - `rustfmt`:自动格式化代码(类似 Python 的 `black`)
> - `clippy`:代码体检医生,会唠叨"你这里写得不优雅"
> - `rust-analyzer`:VS Code 等编辑器的"智能提示后台"

### 国内网络慢?换个镜像

如果上面那条 `curl` 卡半天没动,换字节跳动的镜像:

```bash
export RUSTUP_DIST_SERVER="https://rsproxy.cn"
export RUSTUP_UPDATE_ROOT="https://rsproxy.cn/rustup"
curl --proto '=https' --tlsv1.2 -sSf https://rsproxy.cn/rustup-init.sh | sh
```

装完后,再把 cargo 下载依赖的源也换成国内的——新建 `~/.cargo/config.toml`:

```toml
[source.crates-io]
replace-with = 'rsproxy-sparse'

[source.rsproxy-sparse]
registry = "sparse+https://rsproxy.cn/index/"
```

下载速度会从龟速变成嗖嗖的。

## 第二步:装系统依赖

不同操作系统装法不一样,**只看自己那个**。

### macOS

先装 [Homebrew](https://brew.sh)(macOS 上的 `apt`),然后:

```bash
brew install pkg-config cmake opencv ffmpeg protobuf
```

| 装的东西 | 一句话解释 |
|---------|----------|
| `pkg-config` | "翻译官",告诉编译器系统里那些 C 库装在哪 |
| `cmake` | C/C++ 项目的"构建说明书解析器",编译 `opencv` 这类 crate 用 |
| `opencv` | 上世纪最有名的 CV 库,本书 Part 2 会用到 |
| `ffmpeg` | 视频领域的"瑞士军刀",处理 mp4/rtsp 全靠它,Part 5 会用 |
| `protobuf` | Google 出的数据序列化工具,模型文件常用,Part 4 会用 |

### Ubuntu/Debian

```bash
sudo apt update
sudo apt install -y pkg-config cmake build-essential \
    libopencv-dev libssl-dev \
    libavformat-dev libavcodec-dev libavutil-dev libswscale-dev \
    protobuf-compiler libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev
```

带 `-dev` 后缀的包(如 `libopencv-dev`)表示**装的是"开发版"**——同时包含库文件 + 头文件,Rust 编译时两个都需要。

### Windows

**强烈推荐 WSL2 + Ubuntu**:

1. 在 PowerShell 跑 `wsl --install`(管理员)
2. 重启,装一个 Ubuntu 22.04
3. 进 Ubuntu 后,跟着上面 Ubuntu 那一栏走

> ⚠️ **不推荐原生 Windows** 装 OpenCV——你会经历"下载 → CMake 编译 → 报错 → Stack Overflow → 改路径 → 再报错"的循环,我见过最长的一位卡了 3 天。**WSL2 一条命令搞定**。

### 现在不想装全套?也行

如果你只是想**快速跑通本书前几章**(纯做图像基础,不用 OpenCV / 不用视频),那其实**啥系统库都不用装**——`image` + `imageproc` 这两个 crate 是纯 Rust 的。本节最后那个验证程序就只用这两个。

OpenCV / FFmpeg 等到 **Part 2 后期、Part 5** 真用到再装也来得及。

## 第三步:推荐编辑器

**VS Code** 是 Rust 社区目前最主流的选择。装完后开扩展商店,装这 4 个:

| 扩展名 | 干嘛的 |
|--------|--------|
| `rust-analyzer` | **必装**。代码补全 / 跳转 / 报错下划线,Rust 编辑体验全靠它 |
| `Even Better TOML` | `Cargo.toml` 高亮和补全 |
| `crates` | 写 `Cargo.toml` 时提示"这个 crate 最新版本是几" |
| `CodeLLDB` | 断点调试用 |

> 💡 用 JetBrains 全家桶的同学:**RustRover** 已经免费了,体验也很好。本书不强制编辑器,你顺手就好。

## 第四步:【验证】写一个真能看到效果的小程序

装完上面的东西,**最容易翻车的不是装错,而是"我以为装好了,其实没好"**。我们写一个 20 行小程序立刻试一下。

这个程序做 3 件事:

1. 在内存里**生成**一张 256×256 的彩色渐变图(不用你准备素材)
2. 把它**存**成 PNG
3. **再读回来**,打印出"这张图有多大、每个像素是什么"

### 新建项目

```bash
cargo new --bin verify-env
cd verify-env
```

`cargo new` 帮你做了 3 件事(可以打开 `verify-env/` 看一眼):

```text
verify-env/
├── Cargo.toml      # 项目说明书(类比 Python 的 requirements.txt + setup.py)
├── .gitignore
└── src/
    └── main.rs     # 默认就有一个 "hello world"
```

### 改 `Cargo.toml`

打开 `verify-env/Cargo.toml`,在 `[dependencies]` 下面加一行:

```toml
[dependencies]
image = "0.25"
```

> 💡 这就是 Rust 的"装包":你**只是写一行字**,真正下载和编译会在下一次 `cargo build` 时自动发生。再也不用 `pip install` 然后还要 `requirements.txt freeze` 了。

### 改 `src/main.rs`

把 `src/main.rs` 整个文件**清空**,粘贴下面这段:

```rust
use image::{Rgb, RgbImage};

fn main() {
    // ---------- 第 1 步:在内存里生成一张 256x256 的彩色渐变图 ----------
    let width: u32 = 256;
    let height: u32 = 256;
    let mut img = RgbImage::new(width, height);

    for y in 0..height {
        for x in 0..width {
            // 每个像素 = (R, G, B),每个分量 0~255
            // R 随横坐标变,G 随纵坐标变,B 固定 128 —— 你会看到一张五彩渐变
            let pixel = Rgb([x as u8, y as u8, 128]);
            img.put_pixel(x, y, pixel);
        }
    }

    // ---------- 第 2 步:存成 PNG ----------
    img.save("gradient.png").expect("存图失败");
    println!("[OK] 已生成 gradient.png ({}x{})", width, height);

    // ---------- 第 3 步:再读回来,验证读取功能也正常 ----------
    let reloaded = image::open("gradient.png").expect("读图失败").to_rgb8();
    let (w, h) = reloaded.dimensions();
    let center_pixel = reloaded.get_pixel(w / 2, h / 2);

    println!("[OK] 读回的图:{}x{} 像素", w, h);
    println!("[OK] 正中间那个像素的 (R, G, B) = {:?}", center_pixel.0);
    println!();
    println!("环境一切正常,可以进 2.2 了 🎉");
}
```

### 跑起来

```bash
cargo run
```

**第一次跑会慢一点**——Cargo 在后台下载 `image` 和它的依赖,然后编译。你会看到一长串 `Compiling xxx v0.x.x` 滚过去,大概 1~3 分钟。

跑成功你会看到:

```text
[OK] 已生成 gradient.png (256x256)
[OK] 读回的图:256x256 像素
[OK] 正中间那个像素的 (R, G, B) = [128, 128, 128]

环境一切正常,可以进 2.2 了 🎉
```

打开项目目录里的 `gradient.png`——**你应该看到一张从黑紫色渐变到亮黄色的小方图**。这就是你用 Rust 生成的第一张图。

> 🎯 **走到这一步,你已经验证了 3 件事**:
> 1. Rust 编译器在工作(`cargo run` 没报错)。
> 2. 依赖管理在工作(`image` crate 下载成功并被你的代码用上了)。
> 3. 文件 I/O 在工作(图存出来了、又读回来了,中心像素值对得上)。
>
> **后面所有 CV 代码,本质都是在这个骨架上加东西**——把"生成渐变"换成"加载你的照片",把"存 PNG"换成"存边缘图 / 跑模型"。

## 常见报错对照表

新手第一次跑大概率会撞到这些。**别慌**,对照下面这张表:

| 报错(关键词) | 原因 | 怎么治 |
|-------------|------|--------|
| `command not found: cargo` | Rust 没装好,或者环境变量没生效 | 关掉终端再开一个;还不行就重新跑一遍 `rustup` 安装命令 |
| `failed to download` / `timeout` | 网络问题(国内访问 crates.io 慢) | 配上面那个 `rsproxy.cn` 镜像 |
| `linker 'cc' not found` | 没装 C 编译器 | macOS: `xcode-select --install`;Ubuntu: `sudo apt install build-essential` |
| `error: linking with 'cc' failed` | 缺某个系统库 | 看报错里 `cannot find -lxxx` 的 `xxx`,装它的 `-dev` 包 |
| `Permission denied` 存图失败 | 当前目录没写权限 | `cd` 到家目录再跑,或者改成 `img.save("/tmp/gradient.png")` |

跑通了再往下;**没跑通就别硬往前**——后面所有章节都建立在这个骨架上。

## (可选)全书统一的 workspace 结构

本书所有章节的代码,我推荐你都放在**同一个 Cargo workspace** 里。这样**装一次依赖,所有章节共用**,硬盘和编译时间都省很多。

如果你只想跟着每节单独建 `cargo new` 也完全 OK,可以**跳过下面这一小节**,等需要再回来看。

```text
cv-book-code/
├── Cargo.toml          # workspace 根
├── rust-toolchain.toml
├── .cargo/config.toml  # 编译参数(优化、target-cpu)
├── crates/
│   ├── ch02-1-verify/    ← 刚才那个验证程序可以挪进来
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

> 💡 **看不懂 `[workspace.dependencies]` 里那一堆?** 没关系,**它们就是本书后面要用到的所有 crate 的"统一版本号清单"**。每加一个新章节,只要在子 crate 里写 `image.workspace = true`,就自动用这里写的 `image = "0.25"`,**避免不同章节版本对不齐**。

`.cargo/config.toml`(让二进制利用 CPU 指令集):

```toml
[build]
rustflags = ["-C", "target-cpu=native"]
```

> ⚠️ `target-cpu=native` 会让产物**绑定你当前这台机器的 CPU**——拷到别的机器可能跑不动。部署到生产时换成保守的 `target-cpu=x86-64-v3`(或具体目标 CPU)。

## 小结

这一节你做了 4 件事:

1. 装好了 Rust 工具链(`rustc` + `cargo`)。
2. 装好了系统依赖(或暂时跳过,等用到再装)。
3. 配好了 VS Code 编辑器。
4. **写了一个 20 行的小程序,亲眼看见 Rust 生成了一张图、又读了回来**——这就是后面所有 CV 代码的骨架。

下一节 [2.2],我们会逐一介绍本书要用到的核心 crate(`image` / `imageproc` / `opencv` / `ort` / `candle` / `tch`),看看它们各自擅长干啥。
