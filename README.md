# 垣易科技 YuanGrid / YuanEdge

简体中文 | [English](README_en.md)

<p align="center">
  <img src="docs/logo/YuanEdge.png" alt="YuanEdge" width="880">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/FPGA-KRIA%20KV260-612B9B?style=flat-square&labelColor=B48B2E" alt="FPGA Kria KV260">
  <img src="https://img.shields.io/badge/SOC-ZYNQ%20ULTRASCALE%2B-612B9B?style=flat-square&labelColor=B48B2E" alt="SOC Zynq UltraScale+">
  <img src="https://img.shields.io/badge/GPU-JETSON%20ORIN%20NANO-612B9B?style=flat-square&labelColor=B48B2E" alt="GPU Jetson Orin Nano">
  <img src="https://img.shields.io/badge/CAMERA-MIPI%20CSI--2%20GS-612B9B?style=flat-square&labelColor=B48B2E" alt="CAMERA MIPI CSI-2 Global Shutter">
  <img src="https://img.shields.io/badge/BUS-CAN--FD%20%7C%20ETHERCAT-612B9B?style=flat-square&labelColor=B48B2E" alt="BUS CAN-FD | EtherCAT">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/LOOP-1%20kHz%20HARD%20RT-612B9B?style=flat-square&labelColor=B48B2E" alt="LOOP 1kHz HARD RT">
  <img src="https://img.shields.io/badge/LATENCY-~1.1%20ms-612B9B?style=flat-square&labelColor=B48B2E" alt="LATENCY ~1.1 ms">
  <img src="https://img.shields.io/badge/JITTER-%3C5%20%C2%B5s-612B9B?style=flat-square&labelColor=B48B2E" alt="JITTER <5 us">
  <img src="https://img.shields.io/badge/PARITY-BIT--EXACT%20L1--L5-612B9B?style=flat-square&labelColor=B48B2E" alt="PARITY BIT-EXACT L1-L5">
  <img src="https://img.shields.io/badge/POWER-%3C25W-612B9B?style=flat-square&labelColor=B48B2E" alt="POWER <25W">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PYTORCH-2.x-612B9B?style=flat-square&labelColor=B48B2E" alt="PYTORCH 2.x">
  <img src="https://img.shields.io/badge/QUANT-BREVITAS-612B9B?style=flat-square&labelColor=B48B2E" alt="QUANT Brevitas">
  <img src="https://img.shields.io/badge/HLS-HLS4ML-612B9B?style=flat-square&labelColor=B48B2E" alt="HLS hls4ml">
  <img src="https://img.shields.io/badge/TOOLCHAIN-VITIS%202023.2-612B9B?style=flat-square&labelColor=B48B2E" alt="TOOLCHAIN Vitis 2023.2">
  <img src="https://img.shields.io/badge/RUNTIME-PYNQ%203.x-612B9B?style=flat-square&labelColor=B48B2E" alt="RUNTIME PYNQ 3.x">
  <img src="https://img.shields.io/badge/ROS2-JAZZY-612B9B?style=flat-square&labelColor=B48B2E" alt="ROS2 Jazzy">
  <img src="https://img.shields.io/badge/DATA-LEROBOT-612B9B?style=flat-square&labelColor=B48B2E" alt="DATA LeRobot">
</p>

YuanEdge 是[垣易科技](http://www.yuangrid.com)（[YuanGrid](http://www.yuangrid.com)）面向具身智能与自动驾驶的开源工程。它不去抢 GPU 的活，而是把 FPGA 放进流程里唯一必须确定的那一段：GPU 异步跑 VLA 主干，出动作块；FPGA 独占从相机曝光到电机力矩的整条链路，1 kHz 硬实时，延迟是编译期常量，抖动不到一个时钟周期。

这个项目想做的事不止于一块加速卡。我们希望用 **CPU + GPU + FPGA 的异构模式，把「端到端神经网络控制模型」变成可工程验证的对象**——不是论文里一条浮点精度曲线，而是能在真实硬件上被测量、被复现、被逐层核对的完整链路：整网精度对齐到比特、每段延迟拆到微秒、每次抖动归因到具体器件。这套验证能力服务两个正在收紧同一道约束的场景：**自动驾驶与具身智能**，它们问的都是同一句话——控制指令到底在多久之后、以多大抖动抵达执行器。

更长远地看，这条被验证过的异构链路本身就是一份**技术原型与系统底座**。当 ASIC 的窗口真正打开时，需要固化的数据通路、时序契约、验证方法与误差预算，已经在这里跑通了一遍：哪些算子值得硬化、片上存储要留多少、定点位宽怎么选、确定性怎么在 RTL 一级守住，这些问题的答案只能从真实系统的实测里长出来，而不是从架构图里推出来。

所以这是一个**完整的工程项目**，不是一块加速卡的原型验证。它包含硬件设计（开源 IO 板）、FPGA 加速器与 RTL、量化训练与导出、板端驱动、确定性运行时、ROS 2 集成、以及独立成层的测量与验收套件——从器件选型到亚微秒抖动的实测数据，一条链走完。

现有具身智能栈的瓶颈从来不是模型不够大，而是**说不清从光子到力矩到底花了多久、抖了多少**。当策略网络在 Linux 用户态、在 DDS 发现、在 DDR 争用、在垃圾回收之间排队时，任何「实时」承诺都只是统计意义上的。YuanEdge 的做法是把这条链路从软件栈里挖出来，放进可综合、可逐周期计数的硬件里，然后把每一段的延迟和抖动实测出来，写进文档。

与「把整个模型搬上 FPGA」的常见思路不同，本项目从算力账出发做了取舍：ZU5EV 的 INT8 峰值约 1.5 TOPS，Jetson Orin Nano Super 是 67 TOPS，差五十到一百倍，全模型上 FPGA 只会证明 FPGA 不行。FPGA 真正拿不走的是延迟的确定性、纳秒级硬件时间戳，以及**可验证性**——每一层中间张量都能导出来和 PyTorch 逐比特比对。所以 YuanEdge 的验证方法是五级递进：PyTorch fp32 → Brevitas 量化 → HLS C 仿真 → RTL 协同仿真 → 硬件实测，后三级必须比特级相同，全部纳入 CI。

> 本仓库是 YuanEdge 的开源工程，以 Apache-2.0 协议开放 RTL、驱动与工具源码。

**本项目处于 v0.1 设计阶段。** 架构与硬件选型已定稿，仓库骨架尚未落地代码；下文描述的是已确定的设计目标与验收指标，不是已完成的功能。每条指标都写明了测量方法——如果你认为某条不可能达成，欢迎开 issue。

## 目录

- [1 项目状态](#1-项目状态)
- [2 设计取舍](#2-设计取舍为什么不是把大模型整个搬上-fpga)
- [3 系统架构](#3-系统架构)
  - [3.1 三层职责](#31-三层职责)
  - [3.2 四条硬性约束](#32-四条硬性约束)
  - [3.3 延迟预算](#33-延迟预算)
- [4 验证方法](#4-验证方法五级比特级一致)
- [5 硬件包](#5-硬件包)
  - [5.1 YuanEdge-HWPKG-R · 必选包](#51-yuanedge-hwpkg-r--必选包)
  - [5.2 YuanEdge-HWPKG-RO · 必选 + 可选包](#52-yuanedge-hwpkg-ro--必选--可选包)
  - [5.3 硬件支撑的三样能力](#53-硬件支撑的三样能力)
  - [5.4 六维力传感器不能用来测延迟](#54-六维力传感器不能用来测延迟)
  - [5.5 为什么是夹爪不是灵巧手](#55-为什么是夹爪不是灵巧手)
  - [5.6 迭代路径](#56-迭代路径)
- [6 加速器实现路线](#6-加速器实现路线)
- [7 路线图](#7-路线图)
- [8 仓库结构](#8-仓库结构)
- [9 快速开始](#9-快速开始)
- [10 参与开发](#10-参与开发)
- [11 许可证](#11-许可证)

## 1 项目状态

**v0.1 · 设计阶段。** 架构与硬件选型已定稿，代码尚未落地。

本仓库当前提供的是**可被检验的设计**：一份写明了测量方法与验收阈值的指标表。它的价值在于，任何人都能拿着这些数字来质疑——延迟预算是怎么算的、抖动凭什么小于 5 µs、比特级一致在什么激励下成立。设计阶段的公开，就是为了让这些质疑在写代码之前出现。

## 2 设计取舍：为什么不是把大模型整个搬上 FPGA

先算一笔账。ZU5EV 有 1248 个 DSP48E2，跑 300 MHz，INT8 理论峰值约 **1.5 TOPS**，实际能跑到 0.5–0.8 TOPS 就算优秀；而 Jetson Orin Nano Super 是 **67 TOPS**。

也就是说，FPGA 的算力只有边端 GPU 的 1/50 到 1/100。走「全模型上 FPGA」这条路，性能一定输，延迟大概率也输——因为要分片、要访存，最后只会得出「FPGA 不行」的结论。

FPGA 真正拿不走的东西是这些：

| 维度 | GPU + Linux | FPGA（PL 数据流） |
|---|---|---|
| 单次推理延迟 | 均值可优化，尾部很差 | **编译期常量，逐周期可算** |
| 延迟抖动 | 毫秒级（调度 / 缓存 / DDR 争用） | **< 1 个时钟周期（3.3 ns @ 300 MHz）** |
| 丢帧 / 超时 | 真实存在，靠软件兜底 | 结构上不可能发生 |
| 时间戳精度 | 微秒级（软件） | **纳秒级（硬件）** |
| 功耗 | 7–25 W | 2–6 W（PL + 小系统） |
| 可验证性 | 黑盒 | 每层中间张量都能导出比对 |

所以 YuanEdge 的定位是：**把 FPGA 放在必须确定性的那一段，把 GPU 放在必须聪明的那一段。**

## 3 系统架构

```
 [ L3 · GPU ]  Jetson Orin Nano Super  ·  5-10 Hz, async
      SmolVLA / ACT / pi0  ->  action chunk + latent
              |  shared memory, double-buffered
 [ L2 · CPU ]  Zynq PS  ·  ROS 2, recording, supervision
              |  AXI-Lite registers + AXI-Stream FIFOs
 [ L1 · FPGA ]  deterministic domain  ·  1 kHz hard real-time
      camera --MIPI--> ISP --> action head --> interp --> bus master
         ^          fixed     int8 / int4      1 kHz     CAN-FD
         +-------- encoder / force feedback <-----------+
```

### 3.1 三层职责

- **L3 · GPU** — 语义理解与规划。跑 VLA 主干或 ACT，5–10 Hz 异步出 `action chunk`。允许慢，允许抖。
- **L2 · CPU** — ROS 2 编排、数据录制、健康监控、上限保护。不进实时控制环。
- **L1 · FPGA** — 从相机到力矩的确定性链路。1 kHz 硬实时，延迟是编译期常量。

### 3.2 四条硬性约束

「确定性」不是靠调参调出来的，是靠这四条约束保证的：

1. **权重与中间激活全部驻留片上**（BRAM / URAM），推理过程零 DDR 往返。
2. **全流式**（`AXI-Stream` + `#pragma HLS DATAFLOW`），不做逐层寄存器驱动。
3. **迭代步数固定**——扩散 / 流匹配的 ODE 步数写死，不做早停。这样延迟才是常量。
4. **实时域不经过 Linux。** PS 上的 Linux 只负责配置和记录；进入运行态后，控制环由 PL 硬件状态机驱动。

### 3.3 延迟预算

目标值，60 fps 相机 / 640×480 ROI：

| 阶段 | 承载 | 目标延迟 | 抖动 |
|---|---|---|---|
| 曝光 + 读出 | 相机（全局快门） | 3–8 ms（可调，物理下限） | < 0.1 ms |
| MIPI CSI-2 RX + ISP | PL | 0.30 ms（固定行延迟） | 0 |
| 预处理 + 量化打包 | PL | 0.05 ms | 0 |
| Patch embedding / stem | PL | 0.20 ms | 0 |
| 动作头（4 步流匹配, int8） | PL | 0.30 ms | 0 |
| 动作插值 + 总线帧发送 | PL | 0.10 ms | < 1 µs |
| 驱动器电流环响应 | 电调 | 0.1–1 ms | — |
| **曝光结束 → 力矩生效** | | **≈ 1.1 ms** | **< 5 µs** |

对比基线：Jetson 上 ROS 2 + ACT 端到端，实测通常在 40–120 ms，p99.9 尾部会到 200 ms 以上。

> 相机曝光时间是物理下限，无法消除。YuanEdge 的「确定性」指的是**从曝光结束到力矩更新**这一段。文档里始终区分「曝光延迟」和「计算延迟」，不混为一谈。

## 4 验证方法：五级比特级一致

「用 FPGA 验证神经网络」如果只是跑通，说服力很弱。YuanEdge 采用五级递进比对，全部纳入 CI：

| 级别 | 参照物 | 判定标准 |
|---|---|---|
| L1 | PyTorch fp32 黄金模型 | 基准，固定随机种子 + 真实数据集切片 |
| L2 | Brevitas 量化模型（CPU 模拟） | 余弦相似度 > 0.999，动作 L2 误差 < 1e-3 |
| L3 | HLS C 仿真（`csim`） | 与 L2 **逐比特相同** |
| L4 | RTL 协同仿真（`cosim`） | 与 L3 **逐比特相同** |
| L5 | FPGA 硬件实测 | 与 L4 **逐比特相同**（同一批激励向量） |

L3–L5 逐比特相同，是「我们确实验证了硬件实现」这句话唯一的硬证据。
`bench/` 下同时维护误差预算表：量化误差、累加器截断误差、激活函数近似误差各贡献多少。

## 5 硬件包

为了方便学习与实验，[垣易科技](http://www.yuangrid.com)提供两套配套硬件包，完整清单见 **[docs/HARDWARE.md](docs/HARDWARE.md)**。

| 包名 | 内容 | 适用 |
|---|---|---|
| **YuanEdge-HWPKG-R** | 必选包 | 完成系统搭建与技术验证的主链路 |
| **YuanEdge-HWPKG-RO** | 必选 + 可选包 | 在必选之上补齐扩展能力，支持双臂、触觉与 CI 回归 |

两套包的区别只在多出的扩展件。**必选包已完整覆盖 M0–M4 的全部验收指标**；可选包面向 M5 之后的能力延伸，以及需要对标基线做并行对照的实验。

### 5.1 YuanEdge-HWPKG-R · 必选包

| 分组 | 关键器件 |
|---|---|
| 计算平台 | Kria KV260（ZU5EV）、Jetson Orin Nano Super 8GB、存储与散热 |
| 相机 | Arducam IMX296 **全局快门** 1456×1088 + M12 镜头 |
| 运动与执行 | 达妙 DM4310（MIT 模式）、USB-CAN 分析仪、24V 电源 |
| 夹爪 | 二指力控结构件、FOC 驱动板、可换指尖 ×6 |
| 机械臂 | LeRobot SO-101 单臂 |
| 测量仪器 | 100 MHz 示波器、Kingst LA1010、霍尔电流探头 |
| 测试台 | 型材台架、导轨丝杠、闭环步进、磁编码器、**六维力 DR304-A**、AD7606、CNC 件、快换盘、相机支架、标定件、抓取物集合（实物） |
| 触觉 | FSR 薄膜压力 ×10 |
| 杂项 | 线缆接插件 |

### 5.2 YuanEdge-HWPKG-RO · 必选 + 可选包

包含必选包全部内容，另加七件扩展：

| 扩展件 | 类别 | 解决什么 |
|---|---|---|
| PYNQ-Z2 | 计算平台 | 低成本硬件回归，CI 需要一块能反复烧写、坏了不心疼的板子 |
| OAK-D Lite | 相机 | **基线对照组**。没有对照就无法说明「确定性」究竟赢在哪里 |
| 第二相机（IMX296） | 相机 | 腕部视角或双目，M3 之后单目顶视会先成为瓶颈 |
| 电容触觉阵列 | 触觉 | FSR 只有单点压力，阵列才能做接触位置与滑移检测 |
| 第二臂（SO-101） | 机械臂 | 双臂协作、ALOHA 式模仿学习 |
| 第二版确定性 IO 板 | 杂项 | 把相机触发、CAN-FD、编码器、DAC、PTP 收进一块自研板 |
| 3D 打印机与耗材 | 工具 | 指尖、支架、夹具要反复改，自己打印当天就能验证 |

### 5.3 硬件支撑的三样能力

| 能力 | 靠什么 | 对应验收指标 |
|---|---|---|
| **系统搭建** | KV260 + Orin + 全局快门相机 + DM4310 + 台架 | 链路能在真实硬件上跑通，不是仿真 |
| **技术验证** | **示波器 + 逻辑分析仪 + 电流探头 + 编码器 + 六维力台** | E2E ≈ 1.1 ms、抖动 < 5 µs、力矩环 1 kHz 零丢帧——全部**实测**而非推算 |
| **持续迭代** | 可换指尖 + 快换盘 + 标定件 + 抓取物集合 + 开源 IO 板 | 换摩擦模型、换爪、换任务都有基准可比，指标不会因改动失去意义 |

**示波器和台架不是可选项。** 没有 100 MHz 示波器，你就无法把「相机曝光触发信号上升沿」和「电机相电流开始变化」放到同一屏上去量那个物理端到端延迟——而这是本项目唯一无法用软件自证的数字。台架同理：型材刚性、导轨回差、相机支架重复定位精度，任何一项松了都会直接污染延迟测量。

### 5.4 六维力传感器不能用来测延迟

这一条必须单独讲，因为它最容易被误用。

本方案选用 DAYSENSOR DR304-A 的 20N-0.5N.m 量程——桌面夹爪抓取力约 5–30 N，20N 量程基本覆盖，插入与碰撞的峰值用机械限位缓冲。

但更关键的是用途边界：**采样率若低于 1 kHz，时间分辨率就粗于 1 ms，而目标端到端延迟是 1.1 ms——用比被测对象还粗的尺子量，数字没有意义。**

正确的分工是：延迟与抖动靠 **100 MHz 示波器 + 霍尔电流探头 + FPGA 硬件时间戳**；六维力台负责**稳态接触力、抓取质量、力矩环是否收敛**。本项目早期文档里曾把六维力台写成「把响应时延变成可测量的力学指标」，那句话是错的，在此更正。

### 5.5 为什么是夹爪不是灵巧手

16 个舵机挂在一条半双工总线上，一次全读回要 2–3 ms，且这个数字随负载变化——你在 FPGA 里省下的微秒会在总线上一次性还回去，抖动从「几个时钟周期」退化成「几毫秒且不恒定」。夹爪只有 1–2 个自由度，电流环直驱可做阻抗控制，力和位置两路信号都容易打时间戳。灵巧手后置到 M5 之后。

### 5.6 迭代路径

硬件按里程碑逐步解锁：M0–M2 只用计算平台、相机、运动执行、仪器与台架跑通加速卡与单轴闭环；M3 加动作头；M4 加夹爪、SO-101、六维力接真实抓取任务；M5 之后再考虑 EtherCAT 主站、第二臂与触觉阵列。每个阶段的新增器件都对应明确验收指标，指标不达不进入下一阶段。

## 6 加速器实现路线

三档递进，权重 **1 : 7 : 2**：

| 档位 | 工具链 | 延迟确定性 | 定位 |
|---|---|---|---|
| A | PYNQ + Vitis AI DPU | ★☆☆ | 两周跑通，**只为建立基线**，不追求性能 |
| **B** | **Vitis HLS + hls4ml + Brevitas** | **★★★★★** | **主力。**全流式数据流，编译期常量延迟 |
| C | 手写 RTL + EtherCAT 主站 | ★★★★★ | 只做控制环，NN 不重写 RTL |

选 B 的理由：hls4ml 支持 QKeras/QONNX 低比特量化，全流式架构天然给出常量延迟，Vitis HLS 报告的 `latency` 可直接换算成硬件毫秒数——这是能写进文档的硬指标，也避开了 Vitis AI 编译器的黑盒感与版本地狱。

**适合上 FPGA 的网络形态**（按可完全展开程度排序）：

1. 视觉伺服小 CNN（64×64×3 → 6 维速度指令），参数 < 100 K
2. ACT 的 CVAE decoder（latent 32 → 7 DoF × 20 步），纯 MLP
3. 固定步数的流匹配 / 扩散（4–10 步小 MLP），步数写死 → 延迟恒定
4. ❌ ViT 主干 ❌ 视觉语言模型 ❌ 大词表 embedding

## 7 路线图

| 里程碑 | 周期 | 交付物 | 验收标准 |
|---|---|---|---|
| **M0** 基线与测量 | 1–3 周 | 环境、bench 框架、GPU 端 ACT 基线 | 拿到 p50 / p99 / p99.9 延迟分布 |
| **M1** 相机直连 | 4–8 周 | MIPI CSI-2 RX + ISP 全流式 IP | 曝光→片上张量延迟为常量，抖动 < 1 µs |
| **M2** 第一个确定性闭环 | 9–16 周 | 视觉伺服 CNN 全流式 + 1 kHz 力矩环 | 笔尖画圆 10 分钟无丢帧；E2E < 2 ms |
| **M3** 动作头 | 17–26 周 | ACT CVAE decoder 或 4 步流匹配 int8 | 余弦相似度 > 0.999；延迟 < 0.5 ms |
| **M4** 真实任务 | 27–36 周 | SO-101 + 力控夹爪，桌面抓取 | 10 任务 × 20 次；成功率 ≥ GPU 基线 95% |
| **M5** 硬实时总线 | 37 周+ | EtherCAT 主站 / 硬件时间戳 / 多机同步 | 1 kHz 丢帧率 0；多轴同步误差 < 1 µs |

## 8 仓库结构

一个完整工程，从硬件设计一路铺到测量与验收。每个目录都已建好并附有说明，代码将按里程碑逐步落入。

```
YuanEdge/
├─ hw/
│  └─ io-board/          确定性 IO 转接板（CERN-OHL-S-2.0）：相机触发、CAN-FD、编码器、DAC、PTP
├─ fpga/
│  ├─ hls/               数据流加速器：hls4ml 产物 + 手写动作头，附 latency/II/资源报告
│  ├─ rtl/               控制环与顶层：时间戳单元、触发分发、总线主站、CDC
│  ├─ constr/            时序约束：主时钟、false path、引脚、跨域检查
│  └─ bd/                Vivado block design + 一键 Tcl 重建（禁止 GUI 手工操作）
├─ models/
│  ├─ reference/         PyTorch fp32 黄金模型（L1 基准）
│  ├─ quant/             Brevitas 量化感知训练（L2）
│  └─ export/            ONNX 导出 + hls4ml 配置
├─ sw/
│  ├─ pynq/              板端驱动、DMA、寄存器映射（只配置与观测，不进实时环）
│  ├─ runtime/           确定性 C++ 运行时：时间触发调度、PREEMPT_RT、核心绑定
│  └─ ros2/              ROS 2 节点 + 静态 DDS 发现（编排与观测，不承担实时）
├─ bench/
│  ├─ latency/           延迟统计，示波器与 FPGA 时间戳双路交叉验证
│  ├─ parity/            五级比特级一致比对，CI 强制执行
│  ├─ jitter/            抖动直方图与归因
│  ├─ power/             功耗与能效
│  └─ report/            生成的指标卡
└─ docs/
   ├─ HARDWARE.md        硬件包清单（HWPKG-R / HWPKG-RO）
   └─ logo/              品牌标识
```

分工原则：**硬件设计与软件栈各占一半，测量与验收单独立一层**。`bench/` 不是附属工具，它是整个项目的骨架——先有测量，才有资格谈确定性。

## 9 快速开始

⚠️ **当前没有任何可运行的代码。** 下面是目标工作流，会在 M1 之后逐步可用。

```bash
git clone https://github.com/YuanGrid/YuanEdge.git
cd YuanEdge
```

计划中的依赖：Python 3.10 · PyTorch · Brevitas · ONNX · hls4ml · Vitis HLS / Vivado 2023.2+ · PYNQ 3.x · ROS 2 Humble/Jazzy · LeRobot

> 工具链版本将**锁定 2023.2** 并用 Docker 封装——Vitis/Vivado 的版本地狱是这类项目最常见的死法。

## 10 参与开发

YuanEdge 以开源方式推进，也希望以共建方式生长。项目处于早期，现在加入正是最好的时候：

- 在 [Issues](https://github.com/YuanGrid/YuanEdge/issues) 里挑战上面任何一条指标
- 有 Kria / hls4ml / Vitis HLS 经验的话，直接认领 M1 的 MIPI bring-up
- 如果你在别的平台上做过确定性推理，把测量方法带过来

有意参与的单位或个人，欢迎通过邮件 hfli@yuangrid.com 或电话 / 微信 18362630238 与我们联系。

## 11 许可证

[Apache-2.0](LICENSE)。硬件设计文件将另以 CERN-OHL-S-2.0 发布。

## 参考

- [hls4ml](https://github.com/fastmachinelearning/hls4ml) — PyTorch/ONNX 到 FPGA 的全流式编译
- [Brevitas](https://github.com/Xilinx/brevitas) — 量化感知训练
- [LeRobot](https://github.com/huggingface/lerobot) — 数据采集 / 训练 / 部署全栈
- [Kria KV260](https://www.amd.com/en/products/system-on-modules/kria/k26/kv260-vision-starter-kit.html) — 参考硬件平台
- LEAP Hand · DexHand · ACT · Diffusion Policy · SmolVLA — 上游模型与执行器开源项目
