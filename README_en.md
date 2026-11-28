# YuanGrid / YuanEdge

[简体中文](README.md) | English

<p align="center">
  <img src="docs/logo/YuanEdge.png" alt="YuanEdge" width="880">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/FPGA-KRIA%20KV260-612B9B?style=flat-square&labelColor=B48B2E" alt="FPGA Kria KV260">
  <img src="https://img.shields.io/badge/SOC-ZYNQ%20ULTRASCALE%2B-612B9B?style=flat-square&labelColor=B48B2E" alt="SOC Zynq UltraScale+">
  <img src="https://img.shields.io/badge/GPU-JETSON%20ORIN%20NANO-612B9B?style=flat-square&labelColor=B48B2E" alt="GPU Jetson Orin Nano">
  <img src="https://img.shields.io/badge/CAMERA-MIPI%20CSI--2%20GS-612B9B?style=flat-square&labelColor=B48B2E" alt="CAMERA MIPI CSI-2 Global Shutter">
  <img src="https://img.shields.io/badge/BUS-CAN--FD%20%7C%20ETHERCAT-612B9B?style=flat-square&labelColor=B48B2E" alt="BUS CAN-FD | EtherCAT">
  <img src="https://img.shields.io/badge/LOOP-1%20kHz%20HARD%20RT-612B9B?style=flat-square&labelColor=B48B2E" alt="LOOP 1kHz HARD RT">
</p>

<p align="center">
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

YuanEdge is an open-source project from [YuanGrid](http://www.yuangrid.com) aimed at embodied AI and autonomous driving. It does not compete with the GPU for compute — it puts the FPGA into the one part of the pipeline that must be deterministic. The GPU runs the VLA backbone asynchronously and emits action chunks; the FPGA owns the entire chain from camera exposure to motor torque, at 1 kHz hard real-time, with compile-time-constant latency and under one clock cycle of jitter.

The project is after more than an accelerator card. We want to use a **CPU + GPU + FPGA heterogeneous architecture to turn the end-to-end neural control model into an object of engineering verification** — not a floating-point accuracy curve in a paper, but a complete chain that can be measured on real hardware, reproduced, and checked layer by layer: whole-network accuracy aligned to the bit, each stage of latency broken down to the microsecond, each instance of jitter attributed to a specific component. That verification capability serves two fields converging on the same constraint — **autonomous driving and embodied AI** both ask one question: how long after a command is issued does it actually reach the actuator, and with how much jitter?

Further out, a heterogeneous chain verified this way is itself a **technical prototype and system foundation**. When the ASIC window genuinely opens, the datapaths, timing contracts, verification methodology and error budgets that need to be frozen will already have been exercised here once: which operators are worth hardening, how much on-chip storage to provision, how to choose fixed-point widths, how to hold determinism at the RTL level. Those answers can only grow out of measurements on a real system, never out of an architecture diagram.

The bottleneck in today's embodied AI stacks is not that models are too small. It is that **nobody can state how long a perception-to-torque cycle actually takes, or how much it varies**. When a policy network queues behind the Linux user space, DDS discovery, DRAM contention and garbage collection, any claim of "real-time" is only statistically true. YuanEdge lifts that chain out of the software stack, puts it in synthesizable hardware where it can be counted cycle by cycle, and then measures the latency and jitter of every stage and publishes the numbers.

This is deliberately not "the whole model on an FPGA." The compute arithmetic settles that question: ZU5EV peaks at roughly 1.5 TOPS INT8, Jetson Orin Nano Super reaches 67 TOPS — a fifty- to hundred-fold gap, and putting the full model on the FPGA would only prove that FPGAs are unsuitable. What the FPGA genuinely owns is deterministic latency, nanosecond hardware timestamps, and **verifiability** — every intermediate tensor can be dumped and compared bit for bit against PyTorch. That is why YuanEdge verifies in five progressive levels: PyTorch fp32 → Brevitas quantized → HLS C simulation → RTL co-simulation → hardware, with the last three levels required to be bit-identical, all enforced in CI.

> This repository is the open-source YuanEdge project, releasing RTL, drivers and tooling under Apache-2.0.

**The project is at v0.1, design phase.** Architecture and hardware selection are settled; no code has landed. Everything below describes committed design goals and acceptance metrics, not shipped features. Every metric states how it will be measured — if you think one is unachievable, open an issue.

## Contents

- [1 Project status](#1-project-status)
- [2 Design trade-off](#2-design-trade-off-why-not-the-whole-model-on-an-fpga)
- [3 Architecture](#3-architecture)
  - [3.1 Three layers](#31-three-layers)
  - [3.2 Four hard constraints](#32-four-hard-constraints)
  - [3.3 Latency budget](#33-latency-budget)
- [4 Verification](#4-verification-five-level-bit-exact-parity)
- [5 Reference hardware](#5-reference-hardware)
  - [5.1 Bill of materials](#51-bill-of-materials)
  - [5.2 What this budget actually buys](#52-what-this-budget-actually-buys)
  - [5.3 Why a gripper and not a dexterous hand](#53-why-a-gripper-and-not-a-dexterous-hand)
  - [5.4 Iteration path](#54-iteration-path)
- [6 Accelerator implementation path](#6-accelerator-implementation-path)
- [7 Roadmap](#7-roadmap)
- [8 Repository layout](#8-repository-layout)
- [9 Getting started](#9-getting-started)
- [10 Contributing](#10-contributing)
- [11 License](#11-license)

## 1 Project status

**v0.1 · design phase.** Architecture and hardware selection are settled; no code has landed yet.

What this repository offers today is a **falsifiable design**: a metric table that states its own measurement method and acceptance threshold. Its value is that anyone can challenge those numbers — how the latency budget was derived, why jitter stays under 5 µs, under which stimuli bit-exact parity holds. Publishing at the design stage is precisely so those challenges arrive before the code does.

## 2 Design trade-off: why not the whole model on an FPGA

Do the arithmetic. ZU5EV has 1,248 DSP48E2 slices at 300 MHz, roughly **1.5 TOPS** theoretical INT8 peak, and 0.5–0.8 TOPS is an honest result for a well-pipelined implementation. Jetson Orin Nano Super is **67 TOPS**.

The FPGA has one-fiftieth to one-hundredth the compute of an edge GPU. A whole-model-on-FPGA approach loses on throughput and, almost certainly, on latency too — because it forces tiling and DRAM traffic. You would only end up proving that FPGAs are unsuitable.

What the FPGA genuinely owns:

| Dimension | GPU + Linux | FPGA (PL datapath) |
|---|---|---|
| Per-inference latency | mean optimizable, tail is poor | **compile-time constant, countable cycle by cycle** |
| Latency jitter | milliseconds (scheduling / cache / DRAM contention) | **< 1 clock cycle (3.3 ns @ 300 MHz)** |
| Dropped frames / timeouts | real, handled in software | structurally impossible |
| Timestamp accuracy | microseconds (software) | **nanoseconds (hardware)** |
| Power | 7–25 W | 2–6 W (PL + small system) |
| Verifiability | black box | every intermediate tensor can be dumped and diffed |

So YuanEdge's position is: **put the FPGA where determinism is mandatory, and the GPU where intelligence is.**

## 3 Architecture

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

### 3.1 Three layers

- **L3 · GPU** — semantics and planning. Runs a VLA backbone or ACT, emitting an `action chunk` at 5–10 Hz. Slow and jittery is acceptable here.
- **L2 · CPU** — ROS 2 orchestration, data recording, health monitoring, safety limits. Never enters the real-time path.
- **L1 · FPGA** — the deterministic chain from camera to torque. 1 kHz hard real-time, latency is a compile-time constant.

### 3.2 Four hard constraints

Determinism is not something you tune for. It is guaranteed by these four constraints:

1. **Weights and intermediate activations stay on-chip** (BRAM / URAM). Zero DRAM round-trips during inference.
2. **Fully streaming** (`AXI-Stream` + `#pragma HLS DATAFLOW`), never layer-by-layer register writes.
3. **Fixed iteration count** — diffusion / flow-matching ODE steps are hard-coded, no early exit. Only then is latency a constant.
4. **The real-time domain never touches Linux.** Linux on the PS configures and logs; once running, the control loop is driven by PL hardware state machines.

### 3.3 Latency budget

Targets, 60 fps camera at 640×480 ROI:

| Stage | Hosted by | Target latency | Jitter |
|---|---|---|---|
| Exposure + readout | Camera (global shutter) | 3–8 ms (tunable, physical floor) | < 0.1 ms |
| MIPI CSI-2 RX + ISP | PL | 0.30 ms (fixed line latency) | 0 |
| Preprocess + quantize pack | PL | 0.05 ms | 0 |
| Patch embedding / stem | PL | 0.20 ms | 0 |
| Action head (4-step flow matching, int8) | PL | 0.30 ms | 0 |
| Action interpolation + bus frame | PL | 0.10 ms | < 1 µs |
| Drive current-loop response | ESC | 0.1–1 ms | — |
| **End of exposure → torque applied** | | **≈ 1.1 ms** | **< 5 µs** |

Baseline for comparison: ROS 2 + ACT end-to-end on Jetson typically measures 40–120 ms, with a p99.9 tail beyond 200 ms.

> Camera exposure time is a physical floor and cannot be removed. YuanEdge's "determinism" refers to **the span from end of exposure to torque update**. The docs always separate "exposure latency" from "compute latency" — they are never conflated.

## 4 Verification: five-level bit-exact parity

"Verifying a neural network on an FPGA" carries little weight if it merely runs. YuanEdge uses a five-level progressive comparison, all enforced in CI:

| Level | Reference | Criterion |
|---|---|---|
| L1 | PyTorch fp32 golden model | Baseline; fixed seeds + real dataset slices |
| L2 | Brevitas quantized model (CPU sim) | Cosine similarity > 0.999, action L2 error < 1e-3 |
| L3 | HLS C simulation (`csim`) | **Bit-identical** to L2 |
| L4 | RTL co-simulation (`cosim`) | **Bit-identical** to L3 |
| L5 | FPGA hardware | **Bit-identical** to L4, on the same stimulus vectors |

L3–L5 being bit-identical is the only hard evidence behind the sentence "we actually verified the hardware implementation."
`bench/` also maintains an error budget: how much of the total error comes from quantization, accumulator truncation, and activation approximation respectively.

## 5 Reference hardware

**Finalised bill: option B, ¥19,620** (excludes the training workstation). This is the smallest complete set that lets the chain be *built, measured, and iterated on* — not a stripped-to-the-bone minimum. Full 39-line bill of materials in the [BOM spreadsheet](docs/YuanEdge-BOM.xlsx) (Chinese).

### 5.1 Bill of materials

| Purpose | Item | Model / spec | Price |
|---|---|---|---|
| **Compute & sensing** | FPGA board | AMD Kria KV260 (ZU5EV, 4 GB DDR4) | ¥2,300 |
| | Host GPU | Jetson Orin Nano Super 8GB | ¥2,500 |
| | Storage & cooling | microSD ×2 + NVMe 256GB + fan/enclosure | ¥350 |
| | Main camera | Arducam IMX296 **global shutter** MIPI | ¥500 |
| | Lens | M12 6mm + adapter ring | ¥80 |
| | Baseline camera | OAK-D Lite (control group) | ¥800 |
| **Subtotal** | | | **¥6,530** |
| **Actuators** | Single-axis study motor | DM4310 (MIT mode, CAN) | ¥650 |
| | CAN interface | USB-CAN / CAN-FD analyzer | ¥150 |
| | Motor supply | 24V/10A switching PSU | ¥220 |
| | Force-controlled gripper | Structure + screw/rail + CNC fingers | ¥900 |
| | Gripper drive | Micro BLDC + FOC driver | ¥400 |
| | Interchangeable tips | Silicone / TPU / rigid ×6 | ¥200 |
| | Arm | LeRobot SO-101, single arm | ¥1,600 |
| **Subtotal** | | | **¥4,120** |
| **Measurement** | Oscilloscope | 100 MHz, 2-channel | ¥1,400 |
| | Logic analyzer | Kingst LA1010 | ¥200 |
| | Current probe | Wide-range Hall | ¥600 |
| **Subtotal** | | | **¥2,200** |
| **Bench & fixtures** | Frame | 4040 aluminium extrusion + brackets | ¥550 |
| | Rails & screw | MGN12H ×2 + SFU1204 | ¥540 |
| | Linear axis drive | 57 closed-loop stepper + driver | ¥420 |
| | Position encoders | AS5047P ×2 | ¥180 |
| | **6-axis F/T sensor** | Entry-level domestic (XJC / Kunwei / Blandot) | ¥2,200 |
| | F/T acquisition | AD7606 8-channel simultaneous sampling | ¥260 |
| | CNC machining | Aluminium mount plates / finger fixtures | ¥550 |
| | Quick-change coupling | Arm-gripper quick changer | ¥300 |
| | Camera mount | Gantry + gimbal + quick release | ¥350 |
| | Calibration targets | Checkerboard / ArUco / sphere | ¥120 |
| | Grasp object set | YCB simplified, 3D printed, 20 pcs | ¥300 |
| | 3D printing | PLA+ / TPU, 2 kg each | ¥400 |
| | Fingertip touch | FSR membrane ×10 | ¥200 |
| **Subtotal** | | | **¥6,370** |
| **Misc** | Cabling & connectors | Terminals / jumpers / fuses | ¥400 |
| **Subtotal** | | | **¥400** |
| **Total** | | | **¥19,620** |

### 5.2 What this budget actually buys

| Capability | Provided by | Acceptance metric it serves |
|---|---|---|
| **System build-out** | KV260 + Orin + global-shutter camera + DM4310 + bench | The chain runs on real hardware, not in simulation |
| **Technical verification** | **Scope + logic analyzer + current probe + 6-axis F/T + encoders** | E2E ≈ 1.1 ms, jitter < 5 µs, 1 kHz torque loop with zero drops — all **measured**, not inferred |
| **Continuous iteration** | Interchangeable tips + quick changer + calibration targets + object set + open-source IO board | Swapping friction models, grippers or tasks still leaves comparable baselines, so metrics never lose their meaning |

**The scope and the bench are not optional.** Without a 100 MHz oscilloscope you cannot put "camera exposure trigger rising edge" and "motor phase current starts changing" on the same screen to measure that physical end-to-end latency — and it is the one number in this project that cannot be self-certified in software. Without the 6-axis F/T sensor and current probe, "response latency" can only be inferred indirectly from the drive's own readings, and the case weakens by a third. The bench is the same story: frame stiffness, rail backlash, camera-mount repeatability — if any of them is loose, it contaminates the latency measurement and invalidates every number above it.

Put another way, **a couple of thousand yuan out of the ¥19,620 exists purely to prove we are not lying.** Cut it, and whatever the remaining money builds can only be taken on our word.

### 5.3 Why a gripper and not a dexterous hand

Sixteen servos hanging off one half-duplex bus take 2–3 ms to read back in full, and that number varies with load — every microsecond you save in the FPGA gets handed back on the bus, and jitter degrades from "a few clock cycles" to "several milliseconds, non-constant." A gripper has 1–2 DOF, its current loop supports direct impedance control, and force plus position both timestamp cleanly. The dexterous hand is deferred past M5.

### 5.4 Iteration path

This hardware is not a one-off purchase; it unlocks step by step along the milestones. M0–M2 needs only compute/sensing, the bench and the instruments to bring up the accelerator and the single-axis loop. M3 adds the force-controlled gripper. M4 adds the SO-101 for real grasping tasks. EtherCAT master, a second camera and the dexterous hand come after M5. Every device added at a stage maps to one explicit acceptance metric, and no stage is entered until the previous metric is met — so even if work stops midway, every yuan spent has a traceable output attached to it.

## 6 Accelerator implementation path

Three tiers, weighted **1 : 7 : 2**:

| Tier | Toolchain | Determinism | Role |
|---|---|---|---|
| A | PYNQ + Vitis AI DPU | ★☆☆ | Two weeks to a running pipeline — **baseline only**, never for performance |
| **B** | **Vitis HLS + hls4ml + Brevitas** | **★★★★★** | **Primary.** Fully streaming dataflow, compile-time constant latency |
| C | Hand-written RTL + EtherCAT master | ★★★★★ | Control loop only; NNs are not rewritten in RTL |

Why B: hls4ml supports low-bit QKeras/QONNX quantization, streaming dataflow yields constant latency by construction, and the `latency` figure Vitis HLS reports converts directly into milliseconds of real hardware time — a metric you can put in a document. It also sidesteps the Vitis AI compiler's opacity and version hell.

**Networks that map well to the FPGA** (ordered by how completely they can be unrolled):

1. Visual-servo CNN (64×64×3 → 6-D velocity command), under 100 K parameters
2. ACT's CVAE decoder (latent 32 → 7 DoF × 20 steps), pure MLP
3. Fixed-step flow matching / diffusion (4–10 small MLPs) — steps hard-coded, so latency is constant
4. ❌ ViT backbones ❌ vision-language models ❌ large-vocabulary embeddings

## 7 Roadmap

| Milestone | Weeks | Deliverable | Acceptance |
|---|---|---|---|
| **M0** Baseline & measurement | 1–3 | Environment, bench framework, GPU-side ACT baseline | p50 / p99 / p99.9 latency distributions captured |
| **M1** Camera direct-attach | 4–8 | MIPI CSI-2 RX + fully streaming ISP IP | exposure→on-chip tensor is constant; jitter < 1 µs |
| **M2** First deterministic loop | 9–16 | Streaming visual-servo CNN + 1 kHz torque loop | pen draws a circle for 10 min with zero dropped frames; E2E < 2 ms |
| **M3** Action head | 17–26 | ACT CVAE decoder or 4-step flow matching, int8 | cosine similarity > 0.999; latency < 0.5 ms |
| **M4** Real tasks | 27–36 | SO-101 + force-controlled gripper, tabletop pick-and-place | 10 tasks × 20 trials; success ≥ 95% of GPU baseline |
| **M5** Hard real-time bus | 37+ | EtherCAT master / hardware timestamps / multi-axis sync | zero dropped frames at 1 kHz; sync error < 1 µs |

## 8 Repository layout

```
YuanEdge/
├─ hw/io-board/          Open hardware: camera trigger, CAN-FD, encoder, DAC, PTP
├─ fpga/
│  ├─ hls/               Accelerator IPs (hls4ml output + hand-written heads)
│  ├─ rtl/               Top level, timestamp unit, trigger fanout, bus master
│  ├─ constr/            Timing constraints (false paths, CDC)
│  └─ bd/                Vivado block design + one-shot Tcl rebuild
├─ models/               Reference models, QAT scripts, quantization configs
├─ sw/
│  ├─ pynq/              Board drivers, DMA, register maps
│  ├─ runtime/           Deterministic C++ runtime (PREEMPT_RT, core pinning)
│  └─ ros2/              ROS 2 nodes, static DDS discovery
├─ bench/                Latency, jitter, power, success-rate, bit-exact parity
└─ docs/                 Metric cards, reproduction guide, error budget, logo
```

## 9 Getting started

⚠️ **There is no runnable code yet.** The workflow below is the target; it becomes usable progressively after M1.

```bash
git clone https://github.com/YuanGrid/YuanEdge.git
cd YuanEdge
```

Planned dependencies: Python 3.10 · PyTorch · Brevitas · ONNX · hls4ml · Vitis HLS / Vivado 2023.2+ · PYNQ 3.x · ROS 2 Humble/Jazzy · LeRobot

> The toolchain will be **pinned to 2023.2** and containerized. Vitis/Vivado version hell is the most common way projects like this die.

## 10 Contributing

YuanEdge is developed in the open and meant to grow as a shared effort. The project is early, which makes this the best time to join:

- Challenge any metric above in [Issues](https://github.com/YuanGrid/YuanEdge/issues)
- If you have Kria / hls4ml / Vitis HLS experience, claim the M1 MIPI bring-up
- If you've built deterministic inference on other platforms, bring your measurement methodology over

Organisations and individuals interested in collaborating are welcome to reach us at hfli@yuangrid.com or by phone / WeChat +86 18362630238.

## 11 License

[Apache-2.0](LICENSE). Hardware design files will be released separately under CERN-OHL-S-2.0.

## References

- [hls4ml](https://github.com/fastmachinelearning/hls4ml) — fully streaming PyTorch/ONNX to FPGA compilation
- [Brevitas](https://github.com/Xilinx/brevitas) — quantization-aware training
- [LeRobot](https://github.com/huggingface/lerobot) — data collection / training / deployment stack
- [Kria KV260](https://www.amd.com/en/products/system-on-modules/kria/k26/kv260-vision-starter-kit.html) — reference hardware platform
- LEAP Hand · DexHand · ACT · Diffusion Policy · SmolVLA — upstream models and open-source actuators
