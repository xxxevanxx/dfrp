# DFRP — DLSS Frame Rate Push

**DFRP (DLSS Frame Rate Push)** is an experimental, standalone AI-assisted frame-generation and frame-pacing project. It explores optional **2×** and **3×** generated-frame modes, serving as an open, hardware-agnostic alternative designed to rival proprietary frame-generation ecosystems like **NVIDIA DLSS** and **AMD FSR**—with a core focus on smooth motion, low latency, image quality, and efficient GPU and memory use.

---

## Project Goals

- **Broad GPU Compatibility:** Explore support for **NVIDIA RTX 20, 30, 40, and 50 series** GPUs, alongside **AMD GPUs**.
- **True Independence:** Keep DFRP completely independent from proprietary DLSS and FSR libraries, while reporting hardware compatibility and limitations transparently.
- **Honest Performance Telemetry:** Display **native rendered FPS** and **generated display FPS** separately so users always see true rendering performance.
- **Deep Diagnostics:** Measure and profile frame pacing, input latency, visual artifacts, GPU compute load, and VRAM usage in real time.
- **Stability & Control:** Provide safe fallback mechanisms and granular, user-controlled settings.

---

## How DFRP Compares

| Feature | NVIDIA DLSS FG | AMD FSR FG | DFRP (Goal) |
| :--- | :---: | :---: | :---: |
| **Vendor Lock-in** | NVIDIA Only | Cross-Vendor | **Vendor-Independent** |
| **Proprietary SDK Required** | Yes | Yes | **No (Standalone)** |
| **Multi-Frame Modes** | Hardware-Dependent | 2× | **Optional 2× & 3×** |
| **Native vs. Generated Telemetry** | Limited | Limited | **Separated & Transparent** |
| **Open Architecture** | Closed Source | Open Source | **Open & Experimental** |

---

## Roadmap

- [x] Core architecture planning & project specification
- [ ] Motion estimation / optical-flow compute pipeline prototype
- [ ] Frame-pacing scheduler for 2× and 3× interpolation modes
- [ ] Real-time telemetry overlay (Native FPS, Generated FPS, Frame Time, VRAM)
- [ ] Cross-vendor GPU compatibility layer & safe fallback system
- [ ] Public benchmark suite & initial alpha release

---

## Important Notice

Generated frames can make motion appear smoother, **but they do not increase the game's native rendering or simulation rate** and may add input latency or visual artifacts. Actual results depend on the specific game, GPU architecture, drivers, and available motion data. 

**DFRP is experimental** and does not guarantee a specific FPS uplift, image quality level, or universal hardware compatibility.

---

## Contributing

DFRP is currently in active early-stage development. Feedback, architectural discussions, benchmarking insights, and pull requests from graphics programmers and enthusiasts are welcome as the core pipeline takes shape.
