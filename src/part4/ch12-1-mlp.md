# 12.1 感知机到 MLP

## 感知机(Perceptron)

最小的神经元:多个输入加权求和 + 一个激活函数。

```text
y = f( w1·x1 + w2·x2 + ... + wn·xn + b )
```

- `w` 权重,`b` 偏置——这就是要学习的参数
- `f` 激活函数:早期是阶跃,现在是 ReLU / Sigmoid / GELU

单层感知机的局限:**只能学线性可分的数据**(无法学 XOR)。

## 多层感知机(MLP)

把多个感知机层层堆叠,中间加非线性激活函数,理论上可以拟合任意连续函数(万能近似定理)。

```text
Input → Linear → ReLU → Linear → ReLU → ... → Linear → Output
```

## 激活函数小百科

| 名字 | 公式 | 适用 |
|------|------|------|
| ReLU | max(0, x) | **默认**,大多数 CNN |
| LeakyReLU | x if x>0 else αx | 防止"死神经元" |
| Sigmoid | 1/(1+e^-x) | 二分类输出 |
| Softmax | e^xi / Σe^xj | 多分类输出 |
| GELU | x·Φ(x) | Transformer 标配 |
| SiLU/Swish | x·σ(x) | YOLOv8、现代视觉模型 |

## 损失函数

- **回归**:MSE = `Σ(ŷ - y)²`
- **二分类**:BCE
- **多分类**:Cross-Entropy = `-Σ y·log(ŷ)`

## 一张图理解训练

```text
Forward:  x → Network → ŷ → Loss(ŷ, y)
                                  │
Backward: ←── 梯度 ─── 改 w ←── 求 ∂L/∂w
                                  │
Update:   w ← w - lr · ∂L/∂w   (SGD / Adam)
```

下一节讲反向传播怎么"自动"算梯度。
