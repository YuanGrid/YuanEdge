# YuanEdge

[中文](README.md) | **English**

> Deterministic embodied AI on a GPU+CPU+FPGA stack: an open-source FPGA inference and control path that closes the perception-to-actuation loop with fixed-cycle latency, bit-exact neural network verification, and measured microsecond-level jitter.

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![Status](https://img.shields.io/badge/status-v0.1%20design-orange.svg)](#project-status)
[![Platform](https://img.shields.io/badge/platform-Kria%20KV260%20(ZU5EV)-green.svg)](#reference-hardware)

---

## Project status

**v0.1 · design phase.** Architecture and hardware selection are settled; no code has landed yet.

This README describes **committed design goals and acceptance metrics**, not shipped features. Every metric below states how it will be measured. If you think one of them is unachievable, open an issue and say so — that is exactly the discussion we want.

The bottleneck in today's embodied AI stacks is not "the model isn't big enough." It's that **you cannot state how long a perception-to-torque cycle actually takes, or how much it varies**. That is what YuanEdge is built to fix.

---

## Why not put the whole model on the FPGA

Do the arithmetic. ZU5EV has 1,248 DSP48E2 slices at 300 MHz, roughly **1.5 TOPS** theoretical INT8 peak, and 0.5–0.8 TOPS is an honest result for a well-pipelined implementation.
Jetson Orin Nano Super is **67 TOPS**.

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

---

## Architecture: hierarchical determinism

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

Three layers:

- **L3 · GPU** — semantics and planning. Runs a VLA backbone or ACT, emitting an `action chunk` at 5–10 Hz. Slow and jittery is acceptable here.
- **L2 · CPU** — ROS 2 orchestration, data recording, health monitoring, safety limits. Never enters the real-time path.
- **L1 · FPGA** — the deterministic chain from camera to torque. 1 kHz hard real-time, latency is a compile-time constant.

### Four hard constraints

Determinism is not something you tune for. It is guaranteed by these four constraints:

1. **Weights and intermediate activations stay on-chip** (BRAM / URAM). Zero DRAM round-trips during inference.
2. **Fully streaming** (`AXI-Stream` + `#pragma HLS DATAFLOW`), never layer-by-layer register writes.
3. **Fixed iteration count** — diffusion / flow-matching ODE steps are hard-coded, no early exit. Only then is latency a constant.
4. **The real-time domain never touches Linux.** Linux on the PS configures and logs; once running, the control loop is driven by PL hardware state machines.

---

## Latency budget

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

---

## Verification: five-level bit-exact parity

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

---

## Reference hardware

Recommended build, roughly **$2,700** (excludes the training workstation). Full 39-line bill of materials in the [BOM spreadsheet](docs/YuanEdge-BOM.xlsx) (Chinese).

| Category | Selection | Price |
|---|---|---|
| FPGA | AMD Kria KV260 (ZU5EV, 4 GB DDR4) | ¥2,300 (~$320) |
| GPU | Jetson Orin Nano Super 8GB | ¥2,500 (~$350) |
| Camera | Arducam IMX296 **global shutter** MIPI | ¥500 |
| Baseline camera | OAK-D Lite (control group) | ¥800 |
| Actuator | DM4310 single-axis study → custom force-controlled parallel gripper | ¥650 → ¥1,500 |
| Test bench | Aluminium frame + rail/screw + encoders + **6-axis F/T sensor** | ¥3,900 |
| Instruments | 100 MHz scope + logic analyzer + current probe | ¥2,200 |
| Arm | LeRobot SO-101, single arm | ¥1,600 |

**Why a gripper and not a dexterous hand.** Sixteen servos hanging off one half-duplex bus take 2–3 ms to read back in full, and that number varies with load — every microsecond you save in the FPGA gets handed back on the bus, and jitter degrades from "a few clock cycles" to "several milliseconds, non-constant." A gripper has 1–2 DOF, its current loop supports direct impedance control, and force plus position both timestamp cleanly. The dexterous hand is deferred past M5.

---

## Roadmap

| Milestone | Weeks | Deliverable | Acceptance |
|---|---|---|---|
| **M0** Baseline & measurement | 1–3 | Environment, bench framework, GPU-side ACT baseline | p50 / p99 / p99.9 latency distributions captured |
| **M1** Camera direct-attach | 4–8 | MIPI CSI-2 RX + fully streaming ISP IP | exposure→on-chip tensor is constant; jitter < 1 µs |
| **M2** First deterministic loop | 9–16 | Streaming visual-servo CNN + 1 kHz torque loop | pen draws a circle for 10 min with zero dropped frames; E2E < 2 ms |
| **M3** Action head | 17–26 | ACT CVAE decoder or 4-step flow matching, int8 | cosine similarity > 0.999; latency < 0.5 ms |
| **M4** Real tasks | 27–36 | SO-101 + force-controlled gripper, tabletop pick-and-place | 10 tasks × 20 trials; success ≥ 95% of GPU baseline |
| **M5** Hard real-time bus | 37+ | EtherCAT master / hardware timestamps / multi-axis sync | zero dropped frames at 1 kHz; sync error < 1 µs |

---

## Accelerator implementation path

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

---

## Repository layout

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
└─ docs/                 Metric cards, reproduction guide, error budget
```

---

## Getting started

⚠️ **There is no runnable code yet.** The workflow below is the target; it becomes usable progressively after M1.

```bash
git clone https://github.com/YuanGrid/YuanEdge.git
cd YuanEdge
```

Planned dependencies: Python 3.10 · PyTorch · Brevitas · ONNX · hls4ml · Vitis HLS / Vivado 2023.2+ · PYNQ 3.x · ROS 2 Humble/Jazzy · LeRobot

> The toolchain will be **pinned to 2023.2** and containerized. Vitis/Vivado version hell is the most common way projects like this die.

---

## Contributing

The project is early — which makes this the best time to join. Welcome contributions:

- Challenge any metric above in [Issues](https://github.com/YuanGrid/YuanEdge/issues)
- If you have Kria / hls4ml / Vitis HLS experience, claim the M1 MIPI bring-up
- If you've built deterministic inference on other platforms, bring your measurement methodology over

---

## License

[Apache-2.0](LICENSE). Hardware design files will be released separately under CERN-OHL-S-2.0.

## References

- [hls4ml](https://github.com/fastmachinelearning/hls4ml) — fully streaming PyTorch/ONNX to FPGA compilation
- [Brevitas](https://github.com/Xilinx/brevitas) — quantization-aware training
- [LeRobot](https://github.com/huggingface/lerobot) — data collection / training / deployment stack
- [Kria KV260](https://www.amd.com/en/products/system-on-modules/kria/k26/kv260-vision-starter-kit.html) — reference hardware platform
- LEAP Hand · DexHand · ACT · Diffusion Policy · SmolVLA — upstream models and open-source actuators
