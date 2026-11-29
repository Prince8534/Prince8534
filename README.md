<div align="center">

# Prince Kumar
**RTL Design • Computer Architecture • Hardware Verification & Embedded Systems**

[![GitHub](https://img.shields.io/badge/GitHub-Prince8534-181717?style=flat-square&logo=github)](https://github.com/Prince8534)
[![SIMT CI](https://github.com/Prince8534/simt/actions/workflows/regression.yml/badge.svg)](https://github.com/Prince8534/simt/actions/workflows/regression.yml)

</div>

---

### About Me

I am an Electronics & Communication Engineering undergraduate focused on **digital hardware design**, **processor microarchitecture**, and **hardware-software co-design**. My work spans the full stack from RTL design in **Verilog** and cycle-accurate verification (`iverilog`) to custom Python assemblers, bare-metal C firmware, and cooperative RTOS scheduling.

- **Progression:** Single-Cycle 8-Bit CPU $\rightarrow$ 32-Bit RISC-V SoC & Mini-RTOS $\rightarrow$ 8-Lane SIMT GPU Core
- **Engineering Approach:** Pairing synthesizable RTL modules with custom assemblers/toolchains, self-checking testbenches, and automated regression pipelines

---

### Featured Hardware & Systems Projects

| Project | Architecture & Highlights | Stack |
| :--- | :--- | :--- |
| **[Mini SIMT GPU Core](https://github.com/Prince8534/simt)** | 8-lane SIMT execution core with hardware **IPDOM** branch divergence stack, nested reconvergence, architectural fault detection (`ebreak`, stack overflow), custom Python assembler/IPDOM analyzer, and a 13-stage **GitHub Actions** regression suite with SIMD efficiency reporting. | `Verilog-2005` `Python` `iverilog` `GitHub Actions` |
| **[32-Bit RISC-V SoC](https://github.com/Prince8534/riscv_soc)** | Bare-metal 32-bit RISC-V System-on-Chip featuring memory-mapped peripherals, a hardware timer, an interrupt-driven CLI shell, and bare-metal firmware implementing a **cooperative mini-RTOS scheduler with context switching**. | `Verilog` `RISC-V` `Bare-Metal C` `Assembly` |
| **[8-Bit Custom CPU](https://github.com/Prince8534/8-bit-cpu)** *(update link if repo name differs)* | Single-cycle 8-bit processor with a 16-bit fixed-width custom ISA (16 opcodes), `256 x 8` data memory, `R0`–`R7` register file, `{N, C, Z}` status flags, a two-pass Python assembler with label resolution, and an automated unit/integration test suite. | `Verilog` `Python` `iverilog` |

---

### Technical Stack

**Hardware Description & Verification**
![Verilog](https://img.shields.io/badge/Verilog--2005-00599C?style=flat-square)
![RISC-V](https://img.shields.io/badge/RISC--V-283272?style=flat-square)
![Icarus Verilog](https://img.shields.io/badge/Icarus%20Verilog-2E7D32?style=flat-square)
![GTKWave](https://img.shields.io/badge/GTKWave-455A64?style=flat-square)

**Firmware, Tooling & Automation**
![C](https://img.shields.io/badge/Bare--Metal%20C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnu-bash&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

---

### Core Domains

- **Processor & GPU Microarchitecture:** Single-cycle datapaths, RISC-V SoC integration, SIMT lane execution, active thread masking, and IPDOM reconvergence stacks
- **Firmware & Systems Software:** Interrupt-driven drivers, hardware timers, cooperative multitasking, context switching, and two-pass ISA assemblers
- **Verification & CI:** Self-checking Verilog testbenches, negative/fault-injection testing, automated regression runners, and Linux/Windows cross-platform workflows
