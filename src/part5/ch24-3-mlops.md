# 24.3 模型版本管理与 A/B

## 模型仓库

每个模型都要有版本号,**绝不允许覆盖**:

```text
s3://models/
  yolov8-defect/
    v1.0.0/
      model.onnx
      model.int8.onnx
      classes.txt
      metadata.json   # 训练数据 hash、训练日期、评估结果
      report.html     # 评估报告
    v1.1.0/
      ...
```

`metadata.json` 模板:

```json
{
  "name": "yolov8-defect",
  "version": "1.1.0",
  "input_shape": [1, 3, 640, 640],
  "classes": ["scratch", "stain", "dent"],
  "trained_at": "2026-04-12",
  "dataset_hash": "sha256:abc123...",
  "metrics": { "mAP@0.5": 0.873, "mAP@0.5:0.95": 0.612 },
  "framework": "ultralytics-8.2.0",
  "exported_with": "opset=17, dynamic_axes={images: 0}"
}
```

## 灰度发布与 A/B

```rust
pub struct ModelRouter {
    pub primary: Arc<Engines>,    // 当前线上
    pub canary:  Option<Arc<Engines>>,  // 灰度版本
    pub canary_ratio: f32,        // 0.0~1.0
}

impl ModelRouter {
    pub fn pick(&self) -> &Arc<Engines> {
        match &self.canary {
            Some(c) if rand::random::<f32>() < self.canary_ratio => c,
            _ => &self.primary,
        }
    }
}
```

按用户 ID hash 分流(同一用户体验稳定),或按比例随机分流。

## 影子模式(Shadow)

新模型上线前,**线上同时跑两个版本,只采集差异不返回新结果**:

```text
请求 ─┬─→ 线上 v1 ── 返回客户
     └─→ 候选 v2 (异步) ── 写日志,对比差异
```

收集 1~2 周的差异样本,确认新模型不会带来回归再切流。

## 模型回滚

K8s 部署改 image tag 即可,但模型权重在 PVC 时要小心:

- **不可变模型路径**:`models/yolov8-defect/v1.1.0/`
- 配置切换:改环境变量 `MODEL_VERSION=v1.0.0` 即可回滚
- 或者打包到镜像里(小模型 < 100MB),回滚 = 切镜像 tag

## MLOps 工具链

| 阶段 | 工具 |
|------|------|
| 实验跟踪 | MLflow / Weights & Biases / ClearML |
| 数据 + 模型版本 | DVC / LakeFS |
| 模型仓库 | MLflow Models / Hugging Face Hub |
| CI/CD | GitHub Actions / GitLab CI + 自定义脚本 |
| 部署 | KServe / Triton + 自家 Rust 服务 |

最低配:**MLflow + S3 + Argo Workflow** 就能撑起一个百模型规模的项目。

## 模型质量门禁

CI 里加自动评估,新模型必须满足:

- mAP 不低于线上 -1%
- 推理延迟不超过线上 +20%
- 在"难例集"(corner cases)上准确率 ≥ 90%

```yaml
- name: evaluate
  run: |
    python eval.py --model new.onnx --dataset val.coco
    python check_regression.py --baseline metrics_prod.json --new metrics_new.json
```

## 漂移监控

模型上线后,**输入分布**和**输出分布**会随时间漂移(季节、新型号产品、镜头脏污):

- 输入侧:监控均值/方差/直方图,异常时报警
- 输出侧:监控类别分布,某类突然激增/锐减就要查
- 准确率侧:抽样人工复核,定期回流标注 → 触发再训练
