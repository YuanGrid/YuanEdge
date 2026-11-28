# io-board — 确定性 IO 转接板

> 状态：规划中 · 目标里程碑 M4 · 当前无代码

开源硬件（CERN-OHL-S-2.0）的确定性 IO 板，把 FPGA 的实时信号引出到物理世界。

计划内容：
- 相机硬件触发输出（2 路，与 PL 时钟同源）
- CAN-FD 收发（MCP2518FD 或 PL 内 GEM）
- 增量式 / 差分编码器输入
- 16-bit DAC 力矩指令输出
- IEEE 1588 PTP 硬件时间戳接口
- 与 KV260 的接口：Pmod / IAS / RPi 40-pin 兼容

里程碑：M4。在此之前先用现成的 USB-CAN 模块验证功能。
