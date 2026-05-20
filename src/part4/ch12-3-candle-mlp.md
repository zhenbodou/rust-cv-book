# 12.3 用 candle 写第一个网络

我们用 Hugging Face 的 `candle` 框架,从零写一个 MLP 训练 MNIST。**纯 Rust,无 Python 依赖**。

## Cargo.toml

```toml
[package]
name = "ch12-mlp"
version = "0.1.0"
edition = "2021"

[dependencies]
candle-core = "0.9"
candle-nn   = "0.9"
candle-datasets = "0.9"
anyhow = "1"
```

## 完整代码

```rust
use anyhow::Result;
use candle_core::{Device, Tensor, DType};
use candle_nn::{linear, loss, ops, Linear, Module, Optimizer, SGD, VarBuilder, VarMap};

struct Mlp {
    fc1: Linear,
    fc2: Linear,
    fc3: Linear,
}

impl Mlp {
    fn new(vb: VarBuilder) -> Result<Self> {
        Ok(Self {
            fc1: linear(28 * 28, 256, vb.pp("fc1"))?,
            fc2: linear(256, 128, vb.pp("fc2"))?,
            fc3: linear(128, 10,  vb.pp("fc3"))?,
        })
    }
}

impl Module for Mlp {
    fn forward(&self, x: &Tensor) -> candle_core::Result<Tensor> {
        let x = self.fc1.forward(x)?.relu()?;
        let x = self.fc2.forward(&x)?.relu()?;
        self.fc3.forward(&x)
    }
}

fn main() -> Result<()> {
    let dev = Device::cuda_if_available(0)?;
    let m = candle_datasets::vision::mnist::load()?;
    let train_x = m.train_images.to_device(&dev)?;
    let train_y = m.train_labels.to_device(&dev)?;
    let test_x  = m.test_images.to_device(&dev)?;
    let test_y  = m.test_labels.to_device(&dev)?;

    let varmap = VarMap::new();
    let vb = VarBuilder::from_varmap(&varmap, DType::F32, &dev);
    let model = Mlp::new(vb)?;

    let mut opt = SGD::new(varmap.all_vars(), 0.05)?;
    let batch = 64;
    let n = train_x.dim(0)?;

    for epoch in 0..10 {
        let mut sum_loss = 0f32;
        for i in (0..n).step_by(batch) {
            let end = (i + batch).min(n);
            let xb = train_x.narrow(0, i, end - i)?;
            let yb = train_y.narrow(0, i, end - i)?;
            let logits = model.forward(&xb)?;
            let loss = loss::cross_entropy(&logits, &yb)?;
            opt.backward_step(&loss)?;
            sum_loss += loss.to_scalar::<f32>()?;
        }

        // 验证
        let logits = model.forward(&test_x)?;
        let pred = logits.argmax(1)?;
        let correct = pred.eq(&test_y)?.to_dtype(DType::F32)?.sum_all()?
            .to_scalar::<f32>()?;
        let acc = correct / test_y.dim(0)? as f32;
        println!("epoch {epoch:2}  loss={:.4}  acc={:.4}",
                 sum_loss / (n as f32 / batch as f32), acc);
    }

    // 保存权重
    varmap.save("mlp.safetensors")?;
    println!("saved mlp.safetensors");
    Ok(())
}
```

跑起来:

```bash
cargo run --release
# 几秒一个 epoch,10 个 epoch 后准确率 ~97%
```

## 你已经会的事

- 定义模型(`Module` trait)
- 加载数据
- 训练循环 + 反向 + 优化器
- 验证 + 保存

接下来把 MLP 换成 CNN,准确率轻松到 99%+。
