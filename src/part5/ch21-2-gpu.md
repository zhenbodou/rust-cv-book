# 21.2 GPU 加速 (wgpu / cuda)

## 为什么 GPU

预处理(resize、归一化)和后处理(NMS、mask 上采样)在大分辨率下也很重。把它们搬到 GPU,**避免 CPU↔GPU 来回拷贝**,整条流水线能再快一倍。

## 选项 1:CUDA 直连 (`cudarc` / `cust`)

NVIDIA 平台原生 CUDA。

```toml
cudarc = "0.16"
```

```rust
use cudarc::driver::*;

let dev = CudaDevice::new(0)?;
let ptx = compile_ptx("
extern \"C\" __global__ void normalize(unsigned char* in, float* out, int n) {
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    if (i < n) out[i] = in[i] / 255.0f;
}")?;
dev.load_ptx(ptx, "norm", &["normalize"])?;
let f = dev.get_func("norm", "normalize").unwrap();

let n = 640 * 640 * 3;
let inp = dev.htod_copy(host_bytes)?;
let mut outp = dev.alloc_zeros::<f32>(n)?;
unsafe {
    f.launch(LaunchConfig::for_num_elems(n as u32),
             (&inp, &mut outp, n as i32))?;
}
```

适合:**死磕 NVIDIA、追求极致延迟**的服务。代价:绑定平台。

## 选项 2:wgpu(跨平台)

基于 WebGPU 标准,**Vulkan/Metal/DX12/WebGPU 一份代码全覆盖**。

```toml
wgpu = "23"
bytemuck = "1"
```

适合:跨平台部署、客户端 App、GPU 不一定 NVIDIA 的场景。

## 选项 3:借助 ort 自带的 EP

如果只是要"模型走 GPU",不用自己写 kernel:

```rust
use ort::execution_providers::CUDAExecutionProvider;

let session = Session::builder()?
    .with_execution_providers([CUDAExecutionProvider::default().build()])?
    .commit_from_file("yolo.onnx")?;
```

**99% 的项目这就够了**。

## 预处理上 GPU 的两个思路

1. **走 CUDA / NPP / OpenCV-CUDA 写 kernel**(最快,最复杂)
2. **把预处理也放进 ONNX 模型**:用 PyTorch 在导出时把 `Resize / Normalize` 包进去,推理时直接喂 RGB u8 → 模型内部自己做。这是工程界的"黑魔法",省一大堆 CPU↔GPU 拷贝

```python
# 导出时把预处理塞进去
class Wrapped(nn.Module):
    def forward(self, x_u8):
        x = x_u8.float() / 255.0
        x = (x - mean) / std
        return self.model(x)
```

## GPU 内存管理

工业服务跑 7×24 一定要警惕 GPU OOM:

- 每个 Session 持有的 workspace 几百 MB,不要为每路视频建一个 Session
- 用**单 Session + 多线程 batched 推理**,或用 `ort` 的 `IoBinding` 复用显存
- 监控 `nvidia-smi --query-gpu=memory.used`,告警阈值 < 总量 80%

## 多 GPU 调度

简单粗暴:每张卡一个 Session,Round-Robin 分发请求。复杂场景看 23.3 节模型调度。

```rust
struct GpuPool { sessions: Vec<Session>, idx: AtomicUsize }
impl GpuPool {
    fn pick(&mut self) -> &mut Session {
        let i = self.idx.fetch_add(1, Ordering::Relaxed) % self.sessions.len();
        &mut self.sessions[i]
    }
}
```
