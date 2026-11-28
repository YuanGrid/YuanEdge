# constr — 时序约束

> 状态：规划中 · 目标里程碑 M1–M5 · 当前无代码

Vivado 约束文件（XDC）。

计划内容：
- `timing.xdc`：主时钟、生成时钟、I/O 延迟
- `false_paths.xdc`：跨域灰信号（必须配 CDC 同步器，不能只靠 false path 掩盖）
- `pins.xdc`：KV260 载板的 Pmod / RPi / IAS 引脚分配
- `clocking.xdc`：PL 时钟规划（目标 300 MHz 主频）

检查项：每次综合后必须确认 `report_timing_summary` 无 WNS/WHS 违例，且 `report_cdc` 无未约束跨域。

里程碑：M1 起持续维护。
