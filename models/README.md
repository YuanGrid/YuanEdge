# models — 参考模型与量化

> 状态：规划中 · 目标里程碑 M0–M3 · 当前无代码

参考模型、量化感知训练脚本、量化配置。

计划内容：
- `reference/`：PyTorch fp32 黄金模型（L1），固定随机种子
- `quant/`：Brevitas QAT 脚本与配置（L2）
- `export/`：ONNX 导出 + hls4ml 配置生成
- `weights/`：量化后的权重（`.npz` / `.h`），附 SHA256

五级一致性比对的第一、二级在这里产生，其余三级在 `bench/` 里验证。

网络选型（按可完全展开程度排序）：
1. 视觉伺服小 CNN（< 100 K 参数）
2. ACT 的 CVAE decoder（纯 MLP）
3. 固定步数的流匹配 / 扩散（4–10 步小 MLP）

不适用的形态：ViT 主干、视觉语言模型、大词表 embedding。

里程碑：M0 出 L1 基线，M3 出量化模型。
