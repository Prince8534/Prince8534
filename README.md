<div align="center">

# Prince Kumar
**RTL Design • Computer Architecture • Hardware Verification**

[![GitHub](https://img.shields.io/badge/GitHub-Prince8534-181717?style=flat-square&logo=github)](https://github.com/Prince8534)
[![SIMT CI](https://github.com/Prince8534/simt/actions/workflows/regression.yml/badge.svg)](https://github.com/Prince8534/simt/actions/workflows/regression.yml)

</div>

---

### About Me

I am an Electronics & Communication Engineering undergraduate focused on **digital hardware design**, **parallel processor architectures**, and **automated RTL verification**. I enjoy building processors from the microarchitectural level up—pairing synthesizable Verilog-2005 designs with custom Python assemblers, static analyzers, and self-checking regression pipelines.

- **Primary Focus:** GPU/SIMT execution models, control-flow divergence handling, and cycle-accurate RTL verification
- **Workflow Philosophy:** Every hardware module should be backed by deterministic testbenches, automated performance telemetry, and continuous integration

---

### Featured Project: [Mini SIMT GPU Execution Core](https://github.com/Prince8534/simt)

An **8-lane Single Instruction, Multiple Threads (SIMT)** execution core written in **Verilog-2005**, complete with a custom Python toolchain and automated regression verification.

| Layer | Implementation Highlights |
| :--- | :--- |
| **RTL Microarchitecture** | 8-lane lockstep execution pipeline, active thread masking, hardware **IPDOM (Immediate Post-Dominator)** divergence stack, nested branch reconvergence, and architectural fault detection (`ebreak`, illegal instruction, stack overflow) |
| **Software Toolchain** | Custom Python ISA assembler (`.hex` & `.lst` generation), static control-flow IPDOM analyzer, and loadable branch/JOIN metadata memory generators (`.mem`) |
| **Verification & CI** | 13-stage automated regression suite (`iverilog` + `vvp` + `unittest`) covering uniform, divergent, nested-divergent, and vector-add kernels, executed on every push via **GitHub Actions** |
| **Performance Telemetry** | Automated lane-utilization and SIMD execution efficiency analyzer generating structured CSV and Markdown reports |

---

### Technical Stack & Tooling

**Hardware Description & Simulation**
![Verilog](https://img.shields.io/badge/Verilog--2005-00599C?style=flat-square)
![Icarus Verilog](https://img.shields.io/badge/Icarus%20Verilog-2E7D32?style=flat-square)
![GTKWave](https://img.shields.io/badge/GTKWave-455A64?style=flat-square)
![FPGA](https://img.shields.io/badge/FPGA%20Design-B71C1C?style=flat-square)

**Languages, Scripting & Automation**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnu-bash&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux%20%2F%20MSYS2-FCC624?style=flat-square&logo=linux&logoColor=black)

**Core Engineering Domains**
- **Digital Logic & RTL:** Finite State Machines, Datapath/Control Partitioning, Parameterized Hardware Stacks, Memory-Mapped Metadata Interfaces
- **Verification Methodology:** Self-Checking Testbenches, Negative/Fault-Injection Testing, Cycle-Accurate Trace Logging, Automated Regression Suites
- **Computer Architecture:** SIMT Warp/Lane Execution, Predication & Reconvergence, Custom RISC-style Instruction Encoding

---

### Current Focus

- Expanding RTL linting and cycle-accurate simulation workflows with **Verilator**
- Preparing the SIMT core architecture for **FPGA synthesis** and resource/timing analysis
- Deepening fundamentals in **Electromagnetics, Transmission Lines, and High-Speed Digital Interconnects**

<!--
**Prince8534/Prince8534** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
