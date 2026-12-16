---
layout: default
title: "Tzu-Hsien Kao"
---

# Tzu-Hsien Kao

## Contact

- **Email**: [jasonkao0810@gmail.com](mailto:jasonkao0810@gmail.com)
- **LinkedIn**: [https://www.linkedin.com/in/tzuhsienkao/](https://www.linkedin.com/in/tzuhsienkao/)

## About

My interest in systems engineering grew from an unexpected starting point. In high school I followed a humanities-oriented track and became genuinely drawn to philosophy — cosmology, epistemology, logic, and the philosophy of science. I pursued those questions at NTU, where alongside philosophy of mind and classical Chinese philosophy, I also wandered into databases, programming languages, and courses on cloud computing and algorithms from other departments.

Somewhere along the way, the questions I found most compelling started looking more like CS than philosophy. I worked through the fundamentals on my own — discrete mathematics, algorithms, data structures, operating systems, computer architecture — and eventually entered NTU's CS graduate program, focusing on system-level performance through RDMA-based distributed memory research.

That path from philosophy to embedded systems engineering is not one I planned. It came from following what was interesting at each step.

Outside of work, I have a genuine interest in hardware development and audio production, with practical involvement in both. My open-source condenser microphone design came from a real production need and has been built and put to use by Vtubers and small recording studios.

## Education / Academic Background

### **Master’s in Computer Science — National Taiwan University**
*2014 – 2017*
- Research on remote swap over RDMA networking to integrate RAM
- Focused on system-level performance and distributed memory

### **Bachelor’s in Philosophy — National Taiwan University**
*2009 – 2012*

## Professional Experience

### **Software Engineer II — Canonical (Silicon Partner Engineering)**
*2025 – Present*

- Partner engineering for silicon and platform enablement on Ubuntu, focused on IoT platforms and new RISC-V platforms
- Ported a partner's NPU software stack from Yocto to Ubuntu, including proprietary binary integration and functional validation
- RISC-V platform enablement on Ubuntu, including toolchain integration for vendor-specific instruction set extensions
- Collaborated with partners to identify, build, and validate Ubuntu packages requiring vendor RISC-V instruction extensions, verified on vendor QEMU environments
- Boot asset and U-Boot build issue troubleshooting
- CI integration and build pipeline support for Ubuntu distributions

**Public contributions:**
- **ALSA UCM configuration (upstream)** — MediaTek MT8391 EVK: set the DisplayPort audio muxes in the use-case verb
  ([alsa-ucm-conf commit](https://github.com/alsa-project/alsa-ucm-conf/commit/c8f4abac4aa886b2a4e26209eea2712e29d9b4fe))
- **MediaTek Genio Flash Tool — Snap Packaging**
  - Built and maintained Snap packaging for the flash tool
  - Improved tool availability and deployment on Ubuntu

---

### **Software Engineer — Qualcomm (Customer Engineering)**
*2019 – 2024*

- Customer-facing BSP support for Qualcomm IoT platforms across audio, wearable, automotive, XR, and industrial product lines
- Build and debug across multiple subsystems with independent build systems, spanning Android, Yocto, and RTOS HLOS variants
- Contributed to Qualcomm Linux platform bring-up, including containerized Yocto build integration
- Peripheral enablement (I2C, I2S, SPI, UART, PCIe, etc.) via device tree configuration and driver bring-up across HLOS, boot, and ADSP subsystems, adapting to per-platform SoC constraints
- Maintained support across isolated release branches and legacy toolchain environments
- Collaborated with cross-functional teams to validate and deliver SoC/platform functionality

**Public speaking / workshop**
- Speaker at Qualcomm Taipei IoT Event 2024: “Qualcomm Linux Build Integration”
  - Delivered a workshop on Linux build integration and best practices

---

### **Software Developer — WASAI Technology**
*2018*

- Collaborated with FPGA hardware team to accelerate genome alignment
- Ported and integrated BWA-MEM algorithm to FPGA-based system
- Developed C programs for algorithm offloading and result retrieval; correctness validated in collaboration with biology domain experts

---

### **Software Engineer Intern — ADLINK Technology**
*2016*
- Investigated RDMA and PCIe networking issues on ADLINK x86 hardware
- Built a functional RDMA remote swap prototype on ADLINK hardware, providing groundwork for subsequent Master's thesis research

## Projects

### Open Condenser Microphone — Open Hardware (2026)
- Code-driven true condenser microphone: PCB layout, schematic, BOM, and CPL fully generated from Python scripts
- Dickson charge pump (68 V HV rail), transformer-coupled balanced XLR output, OPA1641 low-noise op-amp stage
- SPICE simulation suite (ngspice) for HV startup, noise spectrum, and AC frequency response
- CI pipeline with DRC/ERC checks and schematic↔PCB net consistency verification
- [GitHub: koshizuow/open-condenser-mic](https://github.com/koshizuow/open-condenser-mic)

### Yorishiro — Real-Time GPU Face Tracking for Linux (2026)
- Desktop app with its own face and hand tracker: MediaPipe FaceMesh landmarks fitted to 52 ARKit blendshapes, plus an eye model trained on synthetic data
- Tracking core in Rust, running on any Vulkan GPU (ncnn) or on the CPU (ONNX Runtime); GPU first to keep CPU load low next to streaming and games
- Output to OBS as a PipeWire video stream with alpha, or a v4l2loopback virtual camera
- [GitHub: koshizuow/yorishiro](https://github.com/koshizuow/yorishiro)

### stream-mic — Low-Latency Voice Processing as a Virtual Microphone (2026)
- Real-time DSP chain in Rust on 128-sample blocks at 48 kHz: DeepFilterNet3 denoise, EQ, de-esser, gate, compressor, reverb, true-peak limiter; about 7.5 ms end to end with denoise off
- Measurement-based auto setup: sets gate, compression and loudness (-18 LUFS) from a short recording of the room and the voice
- Linux via PipeWire virtual devices, Windows via WASAPI with per-process loopback; Tauri 2 desktop app
- [GitHub: koshizuow/stream-mic](https://github.com/koshizuow/stream-mic)

### Home Recording Studio — Design and Build (2026–)
- Control room and vocal booth planned from room acoustics: room-mode analysis (Bonello criterion, modal-sum simulation) and early-reflection modeling to choose the partition position and the listening and microphone positions
- Wall assemblies chosen with a transfer-matrix sound insulation model, checked against published laboratory measurements: independent double-stud walls with no boards inside the cavity, avoiding the low-frequency loss of triple-leaf walls
- Under construction; acoustic measurements and photos to follow

### Authorized Chinese Translation — C Compiler Book (2019)
- Non-official Chinese translation of Rui Ueyama’s book [《低レイヤを知りたい人のためのCコンパイラ作成入門》](https://www.sigbus.info/compilerbook)
- Translation authorized by the author
- [Publicly available online](https://koshizuow.gitbook.io/compilerbook/)

### Earlier
- HangOut — Hackathon Taiwan 2015, Best Popularity Award (location-based presentation sharing, Python/Tornado)

## Other Experience

- Studio recording, live PA/sound reinforcement, and music event production
- Independent music artist management and Vtuber production support
