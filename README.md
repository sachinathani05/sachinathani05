# Sachin Balappa Athani

**MSc Microelectronics · Newcastle University UK (2025–2026)**  
Analog/IC Layout · Physical Design  
Cadence Virtuoso · OpenLane/SKY130

[![LinkedIn](https://img.shields.io/badge/LinkedIn-sachin--athani-0077B5?style=flat&logo=linkedin)](https://www.linkedin.com/in/sachin-athani)
[![GitHub](https://img.shields.io/badge/GitHub-sachinathani05-181717?style=flat&logo=github)](https://github.com/sachinathani05/VLSI)
[![IEEE](https://img.shields.io/badge/Published-IEEE%20Xplore-00629B?style=flat)](https://ieeexplore.ieee.org/document/9688429)
[![IJRASET](https://img.shields.io/badge/Published-IJRASET-orange?style=flat)](https://www.ijraset.com/research-paper/paper-on-crop-gen-forecast)

---

## About

I'm a Microelectronics postgraduate bridging 2.5 years of industry verification experience with formal VLSI training across the full design-to-silicon stack. My background is in functional verification and test automation at Checkpoint Systems — skills I'm applying directly to RTL testbench design, UVM environments, and analog IC layout.

Two peer-reviewed publications (IEEE Xplore + IJRASET). Currently targeting **Design Verification Engineer** and **Analog/IC Layout Engineer** roles in the UK and India.

---

## ✅ Completed Projects

### Cadence Virtuoso — Analog IC Design

---

#### 🔷 45nm GPDK045 — Analog IC Design Series

| # | Project | Key Results | Status |
|---|---------|-------------|--------|
| P01 | [Two-Stage Miller-Compensated OTA](https://github.com/sachinathani05/VLSI/tree/main/Cadence%20Virtuoso/45nm/Project_01_Two_Stage_OTA_45nm) | Gain 75.6 dB · GBW 57.5 MHz · PM 60.9° · CMRR 76.4 dB · PSRR 164.4 dB · 9-corner sweep · DRC/LVS/PEX | ✅ Complete |
| P02 | [OTA_LDO Error Amplifier](https://github.com/sachinathani05/VLSI/tree/main/Cadence%20Virtuoso/45nm/Project_02_OTA_LDO_Error_Amplifier) | Gain 79.1 dB · GBW 46.87 MHz · PM 77.5° · DRC/LVS clean · M6/M7 parallel strapping fix · PEX complete | ✅ Complete |
| P03 | [1.2V LDO Voltage Regulator](https://github.com/sachinathani05/VLSI/tree/main/Cadence%20Virtuoso/45nm/Project_03_LDO_Voltage_Regulator) | Schematic PM 46.57°–74.99° · Post-layout 43.1°–73.8° · 9 PVT corners · DRC/LVS · C-only PEX | ✅ Complete |
| P04 | [6T SRAM Bit-Cell & 8×8 Array](https://github.com/sachinathani05/VLSI/tree/main/Cadence%20Virtuoso/45nm/Project_04_6T_SRAM%20_Bit-Cell_Array_(8%C3%978)) | CR=2.5 · Read SNM 140.0mV/138.6mV (pre/post) · MC yield 98.5% (200 runs) · 8×8 array · full read-path (precharge + sense amp, schematic + PEX) · DRC/LVS | ✅ Complete |

---

#### 🔷 65nm UMC — Standard Cell Design (EEE8127, Newcastle University)

**Part A — Standard Cell Design & Verification**

| Cell | Pre-layout → Post-layout | Key Result |
|------|--------------------------|------------|
| [Inverter (inv1)](https://github.com/sachinathani05/VLSI/tree/main/Cadence%20Virtuoso/65nm%20(UMC)/Standard%20Cell%20Design%20(EEE8127)/Part_A/Inverter) | tpHL: 32.05 → 35.99 ps (+12.3%) · Energy: 1.748 → 2.493 fJ (+42.6%) | Logical Effort sizing 2:1 → 1.6:1 (DRC-driven correction) · Full DRC/LVS/PEX signoff |
| [Tri-State Inverter](https://github.com/sachinathani05/VLSI/tree/main/Cadence%20Virtuoso/65nm%20(UMC)/Standard%20Cell%20Design%20(EEE8127)/Part_A/Tristate_Inverter) | tpHL: 46.74 → 50.65 ps (+8.4%) · Energy: 4.326 → 5.078 fJ (+17.4%) | Layout · DRC/LVS/PEX |
| [D Flip-Flop](https://github.com/sachinathani05/VLSI/tree/main/Cadence%20Virtuoso/65nm%20(UMC)/Standard%20Cell%20Design%20(EEE8127)/Part_A/D_Flip_Flop) | Energy: 89.49 → 174.6 fJ (+95.1%) | Master-slave hierarchical build · dual-spike structure linked to clock gating motivation |

**Part B — Experimental Characterisation**

| Experiment | Key Finding |
|-----------|-------------|
| [Fanout Analysis (FO0–FO4)](https://github.com/sachinathani05/VLSI/tree/main/Cadence%20Virtuoso/65nm%20(UMC)/Standard%20Cell%20Design%20(EEE8127)/Part_B/Experiment_1_Fanout) | Cin(schematic) = 0.703 fF · Cin(extracted) = 1.078 fF (+53%) · Cpar/Cin ≈ 3.9× · LE overestimates delay by 60% at FO4 |
| [Wire Delay (1µm vs 100µm M1)](https://github.com/sachinathani05/VLSI/tree/main/Cadence%20Virtuoso/65nm%20(UMC)/Standard%20Cell%20Design%20(EEE8127)/Part_B/Experiment_2_Wire_Delay) | Wire-added delay = 61.62 ps · C_wire = 0.113 fF/µm · Crossover length ~55µm (wire delay = one gate delay) |
| [Energy–VDD Sweep (48-stage chain)](https://github.com/sachinathani05/VLSI/tree/main/Cadence%20Virtuoso/65nm%20(UMC)/Standard%20Cell%20Design%20(EEE8127)/Part_B/Experiment_3_Energy_VDD) | MEP at 0.8V (E = 0.719 fJ, 25.5% below nominal) · EDP minimum at 1.2–1.4V · Circuit fails below 0.4V |

---

#### 🔷 90nm GPDK090

| Project | Key Results |
|---------|-------------|
| [CMOS Inverter](https://github.com/sachinathani05/VLSI/tree/main/Cadence%20Virtuoso/90nm%20(GPDK090)/CMOS%20Inverter) | Schematic · Layout · DRC/LVS · DC/transient · VM parametric sweep · W/L ratio sweep · LTSpice cross-validation |
| [Ring Oscillator](https://github.com/sachinathani05/VLSI/tree/main/Cadence%20Virtuoso/90nm%20(GPDK090)/Ring%20Oscillator) | **f = 1.45 GHz** (tp = 115 ps/stage) · W-L sweep · freq/power CSV + plots |

---

### Digital RTL — Verilog on Vivado & iVerilog

| Project | What It Shows | Tools |
|---------|--------------|-------|
| [4-Bit ALU](https://github.com/sachinathani05/VLSI/tree/main/Verilog/Vivado/ALU_4Bit) | ADD/SUB/AND/OR/XOR · carry + zero flags · synthesis utilization report | Vivado · Verilog |
| [UART Transmitter FSM](https://github.com/sachinathani05/VLSI/tree/main/Verilog/Vivado/UART%20Transmitter%20FSM) | Baud generator + 4-state FSM (IDLE/START/DATA/STOP) · simulation waveform | Vivado · Verilog |
| [Traffic Light Controller](https://github.com/sachinathani05/VLSI/tree/main/Verilog/Vivado/Traffic%20Light%20Controller) | Moore FSM · tick divider · FPGA constraints (.xdc) · synthesis report | Vivado · Verilog |
| [4-Bit Counter](https://github.com/sachinathani05/VLSI/tree/main/Verilog/Vivado/4-Bit%20Counter) | Synchronous counter · testbench · Vivado simulation | Vivado · Verilog |
| [Sequence Detector FSM (Moore)](https://github.com/sachinathani05/VLSI/tree/main/Verilog/iverilog/Sequence%20Detector%20FSM%20%28Moore%29) | 101-pattern detector · two-process FSM style · iVerilog + VCD | iVerilog · GTKWave |
| [Full Adder, Comparator, MUX 4×1, 8-bit Register](https://github.com/sachinathani05/VLSI/tree/main/Verilog/iverilog) | RTL building blocks with testbenches + waveform captures | iVerilog |

---

### Digital Logic Fundamentals — Sequential Circuits

| Module | Type |
|--------|------|
| [D Latch, SR Latch (NOR), D Flip-Flop, JK Flip-Flop](https://github.com/sachinathani05/VLSI/tree/main/Fundamentals/Sequential%20Logic) | Logic simulation (.circ) |
| [4-Bit Ripple Counter, 4-Bit Synchronous Counter](https://github.com/sachinathani05/VLSI/tree/main/Fundamentals/Sequential%20Logic) | |
| [PIPO, PISO, SIPO, SISO Shift Registers](https://github.com/sachinathani05/VLSI/tree/main/Fundamentals/Sequential%20Logic) | |

---

### Real-Time Operating System — M68K Assembly

**[RTOS in Motorola 68000 Assembly](https://github.com/sachinathani05/VLSI/tree/main/RTOS/RTOS%20in%20M68K%20Assembly)** — Newcastle University EEE8087

Built from scratch on EASy68K simulator. Features:
- Round-robin scheduler with circular TCB ready list
- Context switching — full 16-register save/restore via FLIH + RTE dispatch
- Mutex (wait/signal) with blocked task queue
- 6 system calls via `trap #0`: create, delete, wait_time, wait_mutex, signal_mutex, init_mutex
- Two application programs: stopwatch (concurrent task + polling) and radiation monitor (shared counter with mutex protection)

*Demonstrates: interrupt handling, context switching, critical sections, deadlock prevention — directly analogous to DV lab infrastructure design.*

---

### UART — Full RTL-to-GDSII Flow (OpenLane/SKY130)

**[UART RTL-to-GDSII — SKY130 130nm](https://github.com/sachinathani05/VLSI/tree/main/RTL_to_GDSII_Projects/P3_RTL_to_GDSII_OpenLane_SKY130)**

Complete physical design flow from RTL to manufacturing-ready GDSII using OpenLane 2, Yosys, OpenROAD, Magic, KLayout, and Netgen on SkyWater SKY130A.

- **Synthesis:** 267 cells, 60 flip-flops, 3034.16 µm² — 0 CHECK problems
- **Floorplan:** 40.1% core utilisation (target 40%)
- **Placement:** HPWL optimised 4127.8 → 3925.2 µm, 0.0 µm displacement
- **CTS:** H-tree, real measured clock skew **~1.6 ps**
- **Routing:** 0 congestion overflow, 0 antenna violations, 0 DRC violations
- **STA:** **0 setup/hold violations across all 9 PVT corners** — worst setup 10.55 ns, worst hold 0.144 ns
- **Sign-off:** DRC clean (Magic + KLayout independent cross-check), LVS matched uniquely (Netgen)
- **Output:** 3 GDSII files generated, ready for foundry submission

*Full debugging log included — toolchain setup on WSL2, Yosys/Pyosys version conflicts, KLayout display issues, and 10+ other real environment fixes documented.*

---

## 🔨 In Progress

### Full-Stack Digital — UVM Verification + Physical Implementation

| # | Project | Tools | Status |
|---|---------|-------|--------|
| 1 | [SPI Master — RTL & Directed Verification (Week 1 ✅)](https://github.com/sachinathani05/VLSI/tree/main/RTL_to_GDSII_Projects/P1_SPI_Master_RTL_Directed_Verification) | SystemVerilog · QuestaSim | 🟡 Week 2 In Progress |
| 2 | [AXI4-Lite Verification IP (VIP)](https://github.com/sachinathani05/VLSI/tree/main/RTL_to_GDSII_Projects/P2_AXI4_Lite_UVM_Verification) | SystemVerilog · UVM · Sequences | 🟡 In Progress |
| 4 | [STA Timing Closure — Custom Constraints & ECO](https://github.com/sachinathani05/VLSI/tree/main/RTL_to_GDSII_Projects/P4_STA_Timing_Closure) | OpenSTA · SDC · TCL Scripting | 🟡 In Progress |
| 5 | [RISC-V ALU — Full Stack Integration](https://github.com/sachinathani05/VLSI/tree/main/RTL_to_GDSII_Projects/P5_RISCV_ALU_Full_Stack) | RTL → Synthesis → P&R → GDSII | 🟡 In Progress |

### Upcoming — Cadence Virtuoso 45nm

| # | Project | Key Technique | Status |
|---|---------|--------------|--------|
| P05 | StrongARM Latch — High-Speed Comparator | Metastability · Common-centroid layout · PEX timing | 🔜 Planned |
| P06 | Switched-Capacitor Integrator | Charge injection · Capacitor matching · MOM layout | 🔜 Planned |

### MSc Dissertation — Newcastle University (2026)
*Details to follow on completion — September 2026.*

---

## 🛠 Technical Skills

### EDA & Simulation
`Cadence Virtuoso` · `Mentor Calibre (DRC/LVS/PEX)` · `Cadence Spectre` · `Xilinx Vivado` · `ModelSim / QuestaSim` · `LTSpice` · `Electric VLSI` · `OpenLane` · `OpenSTA` · `iVerilog`

### HDL & Programming
`SystemVerilog` · `UVM` · `Verilog` · `VHDL` · `Python` · `TCL Scripting` · `C/C++ (embedded)` · `M68K Assembly`

### VLSI Design Concepts
`CMOS Layout` · `DRC / LVS / PEX` · `Parasitic Extraction` · `Static Timing Analysis (STA)` · `Logical Effort Sizing` · `Coverage-Driven Verification` · `Constrained-Random Testing` · `RTL Design` · `Logic Synthesis` · `Power Optimisation` · `RTOS Design`

### Protocols & Interfaces
`SPI` · `AXI4-Lite` · `I2C` · `RS232` · `UART` · `AMBA`

### Hardware Platforms
`FPGA (Xilinx ISE / Vivado)` · `Arduino` · `ESP8266` · `RISC-V`

---

## 📄 Publications

### Smart Band Communication for Visually and Auditory Impaired People
**IEEE Xplore — ICMNWC 2021**

Wearable assistive device for deafblind communication. ESP8266 (Bolt IoT) + 3 vibrating modules (200Hz, 10mm×2.8mm). SqueezeNet CNN (TensorFlow/Keras) trained on 1,000 images across 8 gesture categories — 75–78% recognition accuracy. Google SpeechRecognition API — ~95% speech-to-text accuracy.

### Crop Gen Forecast — IoT + ML Crop Price Prediction
**IJRASET**

Soil NPK sensor (TTL-485 Modbus) + pH sensor (analogue) → NodeMCU/ESP8266 → ThingSpeak cloud. Random Forest classifier + Decision Tree regression. Flask web app with 6/12-month crop price forecasting.

---

## 🎓 Certifications

**Chip-based VLSI Design for Industrial Applications** — L&T EduTech / Coursera · June 2025  
Electric VLSI · LTSpice · VHDL on Xilinx ISE/Vivado · SPI, I2C, RS232 sensor interfacing

**VLSI CAD Part I: Logic & Part II: Layout** — University of Illinois / Coursera · March 2025  
BDD · SAT-based verification · Logic synthesis · ASIC placement · Maze routing · STA (AT/RAT/slack · Elmore delay)

---

## 🎓 Education

**MSc Microelectronics: Systems and Devices** — Newcastle University, UK · 2025–2026  
Low-Power VLSI Design · Microelectronics Design Tools · Advanced Device Fabrication · Advanced Electronic Devices · Real-Time Embedded Systems

**BE Electronics and Communication Engineering** — BNM Institute of Technology (VTU), India · 2022 · CGPA 8.2/10

---

## 💼 Industry Experience

**Software Engineer II — Checkpoint Systems, Bengaluru** · Sept 2022 – Nov 2024  
Functional verification and test automation across 3 concurrent RFID-based retail product lines. 900+ test cases, 500+ verified defects, 200+ API validations. Regression suites, root-cause documentation, defect triage — directly transferable to RTL testbench workflows.

---

## 📬 Contact

📧 sachinathani05@gmail.com  
🔗 [linkedin.com/in/sachin-athani](https://www.linkedin.com/in/sachin-athani)  
📍 Newcastle, UK · Graduate Route Visa (open to UK work)

---

*Active build — updated progressively through September 2026.*
