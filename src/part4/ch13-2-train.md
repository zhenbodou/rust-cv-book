# 13.2 用 candle 训练 MNIST/CIFAR

把 12.3 的 MLP 换成 CNN,准确率立刻起飞。

## CNN 模型(candle)

```rust
use candle_core::{Tensor, Result, Module, DType};
use candle_nn::{conv2d, linear, Conv2d, Conv2dConfig, Linear, VarBuilder};

pub struct ConvNet {
    c1: Conv2d, c2: Conv2d,
    fc1: Linear, fc2: Linear,
}

impl ConvNet {
    pub fn new(vb: VarBuilder, num_classes: usize) -> Result<Self> {
        let cfg = Conv2dConfig { padding: 1, ..Default::default() };
        Ok(Self {
            c1:  conv2d(1, 32, 3, cfg, vb.pp("c1"))?,
            c2:  conv2d(32, 64, 3, cfg, vb.pp("c2"))?,
            fc1: linear(64 * 7 * 7, 128, vb.pp("fc1"))?,
            fc2: linear(128, num_classes, vb.pp("fc2"))?,
        })
    }
}

impl Module for ConvNet {
    fn forward(&self, x: &Tensor) -> Result<Tensor> {
        let x = self.c1.forward(x)?.relu()?.max_pool2d(2)?;
        let x = self.c2.forward(&x)?.relu()?.max_pool2d(2)?;
        let x = x.flatten_from(1)?;
        let x = self.fc1.forward(&x)?.relu()?;
        self.fc2.forward(&x)
    }
}
```

## 训练循环要点

完整代码与 12.3 几乎一样,主要差异:

- 输入要 reshape 成 `[N, 1, 28, 28]`(MNIST)或 `[N, 3, 32, 32]`(CIFAR)
- 用 **AdamW** 替代 SGD,学习率 1e-3
- 加数据增强(随机水平翻转、随机裁剪、颜色抖动)

```rust
let mut opt = candle_nn::AdamW::new(varmap.all_vars(),
    candle_nn::ParamsAdamW { lr: 1e-3, weight_decay: 1e-4, ..Default::default() })?;
```

## 训练 CIFAR-10 完整骨架

```rust
fn train_cifar() -> anyhow::Result<()> {
    let dev = candle_core::Device::cuda_if_available(0)?;
    let m = candle_datasets::vision::cifar::load()?;
    let train_x = m.train_images.to_device(&dev)?;
    let train_y = m.train_labels.to_device(&dev)?;

    let varmap = candle_nn::VarMap::new();
    let vb = candle_nn::VarBuilder::from_varmap(&varmap, DType::F32, &dev);
    let model = ConvNet::new(vb, 10)?;

    let mut opt = candle_nn::AdamW::new(varmap.all_vars(),
        candle_nn::ParamsAdamW { lr: 1e-3, ..Default::default() })?;

    let n = train_x.dim(0)?;
    for epoch in 0..30 {
        let perm = rand_perm(n);
        let mut sum = 0f32;
        for chunk in perm.chunks(128) {
            let idx = Tensor::from_slice(chunk, chunk.len(), &dev)?;
            let xb = train_x.index_select(&idx, 0)?;
            let yb = train_y.index_select(&idx, 0)?;
            let logits = model.forward(&xb)?;
            let loss = candle_nn::loss::cross_entropy(&logits, &yb)?;
            opt.backward_step(&loss)?;
            sum += loss.to_scalar::<f32>()?;
        }
        println!("epoch {epoch} loss={:.4}", sum);
    }
    varmap.save("convnet.safetensors")?;
    Ok(())
}

fn rand_perm(n: usize) -> Vec<u32> {
    use rand::seq::SliceRandom;
    let mut v: Vec<u32> = (0..n as u32).collect();
    v.shuffle(&mut rand::thread_rng());
    v
}
```

## 实战训练经验

- **先在小数据上验证 pipeline 跑通**,再放大
- **盯着 train/val loss 曲线**——train↓ val↑ 就是过拟合
- **学习率是头号超参**:不收敛就先调它
- **保存最佳模型**(按 val acc),不是最后一个 epoch
- **种子固定**,但全实验对比时多跑几个种子取均值
- 复杂模型先**用 PyTorch 训练 → 导出 ONNX → Rust 部署**比"全 Rust 训练"高效得多

下一章我们看 CV 最赚钱的任务:目标检测。
