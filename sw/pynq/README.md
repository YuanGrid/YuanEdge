# pynq — 板端驱动

> 状态：规划中 · 目标里程碑 M2 · 当前无代码

PYNQ 板端驱动、DMA 控制、寄存器映射。

计划内容：
- `overlay/`：`.bit` + `.hwh`，以及加载后的 Python 接口
- `drivers/`：DMA 缓冲区管理、AXI-Stream 收发、寄存器读写封装
- `regmap.py`：寄存器映射（从 `fpga/bd/address_map.md` 生成）
- `examples/`：最小可运行示例（单帧推理、单轴力矩指令）

注意：这一层只负责配置与观测，不参与实时控制环。一旦进入运行态，控制环由 PL 硬件状态机驱动。

里程碑：M2。
