# hls — 数据流加速器

> 状态：规划中 · 目标里程碑 M2–M3 · 当前无代码

Vitis HLS 加速器 IP 与 hls4ml 生成的产物。

计划内容：
- `hls4ml` 导出目录（`io_stream` + `dataflow` 配置）
- 手写的动作头（ACT CVAE decoder、4 步流匹配 MLP）
- 视觉伺服小 CNN（64×64×3 → 6 维速度指令）
- 每份 IP 附带的 `latency` / `II` / 资源占用报告

三条硬性约束（详见 README 第 3.2 节）：
1. 权重与中间激活全部驻留片上（BRAM/URAM），零 DDR 往返
2. 全流式 AXI-Stream + `#pragma HLS DATAFLOW`
3. 迭代步数固定，不做早停

里程碑：M2 出第一个全流式 CNN，M3 出动作用。

> 当前为空。工具链锁定 Vitis HLS 2023.2。
