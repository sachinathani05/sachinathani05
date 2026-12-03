# Sachin Balappa Athani

**MSc Microelectronics · Newcastle University UK (2025–2026)**  
Analog IC Design · Full-Custom Layout · Mixed-Signal Verification  
Cadence Virtuoso · Spectre · Assura DRC/LVS/RCX · GPDK045

[![LinkedIn](https://img.shields.io/badge/LinkedIn-sachin--athani-0077B5?style=flat&logo=linkedin)](https://www.linkedin.com/in/sachin-athani)
[![GitHub](https://img.shields.io/badge/GitHub-sachinathani05-181717?style=flat&logo=github)](https://github.com/sachinathani05/VLSI)
[![Cadence Certifications](https://img.shields.io/badge/Cadence%20Certifications-Credly-F26722?style=flat)](https://www.credly.com/users/sachin-athani.d4e717bf/badges)
[![IEEE](https://img.shields.io/badge/Published-IEEE%20Xplore-00629B?style=flat)](https://ieeexplore.ieee.org/document/9688429)
[![IJRASET](https://img.shields.io/badge/Published-IJRASET-orange?style=flat)](https://www.ijraset.com/research-paper/paper-on-crop-gen-forecast)

---

## About

Seven full-custom analog designs in 45nm GPDK045 — two-stage OTA, OTA-LDO error amplifier, LDO voltage regulator, StrongARM latch comparator, 1.2 GHz CP-PLL, 6T SRAM array and a bandgap reference — taken from schematic through characterisation, full-custom layout and DRC/LVS/PEX in Cadence Virtuoso. Multi-corner PVT and Monte Carlo analysis across the series; the bandgap layout is in progress.

MSc Microelectronics, Newcastle University (2026). 2.5 years industry experience in functional verification and test automation — the root-cause documentation discipline from that role carries directly into DRC waiver logs and layout sign-off.

Two peer-reviewed publications (IEEE Xplore + IJRASET). Targeting **Analog IC Design** and **Analog Layout Engineer** roles in Bengaluru and the UK.

---

## Analog IC Design — 45nm GPDK045

All projects: Cadence Virtuoso IC6.1.5 · Spectre · Assura DRC / LVS / RCX · PVT corners · Monte Carlo

---

### ✅ Completed

| # | Project | Key Results |
|---|---------|-------------|
| P01 | [Two-Stage Miller-Compensated OTA](https://github.com/sachinathani05/VLSI/tree/main/Cadence%20Virtuoso/45nm/Project_01_Two_Stage_OTA_45nm) | Gain 75.6 dB · GBW 57.5 MHz · PM 60.9° · CMRR 76.4 dB · PSRR 164.4 dB · 9-corner PVT · DRC/LVS/PEX |
| P02 | [OTA — LDO Error Amplifier](https://github.com/sachinathani05/VLSI/tree/main/Cadence%20Virtuoso/45nm/Project_02_OTA_LDO_Error_Amplifier) | Gain 79.1 dB · GBW 46.87 MHz · PM 77.5° (CL=10pF, TT/27°C) · DRC/LVS clean · M6/M7 parallel-strapping fix |
| P03 | [1.2V LDO Voltage Regulator](https://github.com/sachinathani05/VLSI/tree/main/Cadence%20Virtuoso/45nm/Project_03_LDO_Voltage_Regulator) | VIN 1.8V → VOUT 1.2V · 100µA–50mA · Post-layout PM 43.1°–73.8° (9 corners) · PSR 71.8 dB@100Hz · dropout 220mV · 5-entry DRC waiver log with root-cause |
| P04 | [6T SRAM Bitcell + 8×8 Array](https://github.com/sachinathani05/VLSI/tree/main/Cadence%20Virtuoso/45nm/Project_04_6T_SRAM_Bit-Cell_Array_(8x8)) | CR=2.5 · Read SNM 140.0mV pre / 138.6mV post-layout · MC yield 98.5% (200 runs) · full read path (precharge + sense amp) · DRC/LVS/PEX |
| P05 | [StrongARM Latch Comparator](https://github.com/sachinathani05/VLSI/tree/main/Cadence%20Virtuoso/45nm/Project_05_StrongARM_Latch) | Post-layout @1.1V: 48.7ps @10mV (TT/27°C) · worst PVT 94.4ps (ss/125°C) · energy 82.4fJ · kickback 9.8mV · systematic offset 1.03mV · custom per-device Monte Carlo σ=10.5mV (200 runs) · 9-corner PVT · 11T corrected topology |
| P06 | [1.2 GHz Integer-16 Charge-Pump PLL — Full-Custom Layout](https://github.com/sachinathani05/VLSI/tree/main/Cadence%20Virtuoso/45nm/Project_06_PLL_1p2GHz_Integer16_CP) | 75 MHz → 1.2 GHz (N=16) schematic lock · CP 49.07µA, 0.015% mismatch · full-custom layout 335×200µm (0.067mm², ≈9× smaller than reference) · DRC/LVS/antenna/IR/EM clean · post-layout RCX finding: ≈7fF wiring C per VCO node limits VCO to ≈0.75GHz (root-caused) |

---

### 🟡 In Progress

| # | Project | Status |
|---|---------|--------|
| P07 | Bandgap Reference (BGR) | Self-biased architecture · PTAT+CTAT cancellation · Vref≈1.25V · schematic + simulation complete · layout in progress |

---

## Standard Cell & Process-Node Exploration

### 65nm UMC — Standard Cell Design (EEE8127, Newcastle University)

**Part A — Standard Cell Design & Verification**

| Cell | Pre → Post-layout | Key Result |
|------|-------------------|------------|
| [Inverter (inv1)](https://github.com/sachinathani05/VLSI/tree/main/Cadence%20Virtuoso/65nm%20(UMC)/Standard%20Cell%20Design%20(EEE8127)/Part_A/Inverter) | tpHL: 32.05 → 35.99 ps (+12.3%) · Energy: 1.748 → 2.493 fJ (+42.6%) | Logical Effort sizing 2:1 → 1.6:1 (DRC-driven) · DRC/LVS/PEX signoff |
| [Tri-State Inverter](https://github.com/sachinathani05/VLSI/tree/main/Cadence%20Virtuoso/65nm%20(UMC)/Standard%20Cell%20Design%20(EEE8127)/Part_A/Tristate_Inverter) | tpHL: 46.74 → 50.65 ps (+8.4%) · Energy: 4.326 → 5.078 fJ (+17.4%) | Layout · DRC/LVS/PEX |
| [D Flip-Flop](https://github.com/sachinathani05/VLSI/tree/main/Cadence%20Virtuoso/65nm%20(UMC)/Standard%20Cell%20Design%20(EEE8127)/Part_A/D_Flip_Flop) | Energy: 89.49 → 174.6 fJ (+95.1%) | Master-slave hierarchical build |

**Part B — Experimental Characterisation**

| Experiment | Key Finding |
|-----------|-------------|
| [Fanout Analysis (FO0–FO4)](https://github.com/sachinathani05/VLSI/tree/main/Cadence%20Virtuoso/65nm%20(UMC)/Standard%20Cell%20Design%20(EEE8127)/Part_B/Experiment_1_Fanout) | Cin(extracted) = 1.078 fF (+53% vs schematic) · Cpar/Cin ≈ 3.9× · LE overestimates delay by 60% at FO4 |
| [Wire Delay (1µm vs 100µm M1)](https://github.com/sachinathani05/VLSI/tree/main/Cadence%20Virtuoso/65nm%20(UMC)/Standard%20Cell%20Design%20(EEE8127)/Part_B/Experiment_2_Wire_Delay) | Crossover length ~55µm · C_wire = 0.113 fF/µm |
| [Energy–VDD Sweep (48-stage chain)](https://github.com/sachinathani05/VLSI/tree/main/Cadence%20Virtuoso/65nm%20(UMC)/Standard%20Cell%20Design%20(EEE8127)/Part_B/Experiment_3_Energy_VDD) | MEP at 0.8V (E = 0.719 fJ) · circuit fails below 0.4V |

### 90nm GPDK090

| Project | Key Results |
|---------|-------------|
| [CMOS Inverter](https://github.com/sachinathani05/VLSI/tree/main/Cadence%20Virtuoso/90nm%20(GPDK090)/CMOS%20Inverter) | Schematic · Layout · DRC/LVS · VM/W-L parametric sweeps · LTSpice cross-validation |
| [Ring Oscillator](https://github.com/sachinathani05/VLSI/tree/main/Cadence%20Virtuoso/90nm%20(GPDK090)/Ring%20Oscillator) | f = 1.45 GHz (tp = 115 ps/stage) · W-L sweep · freq/power characterisation |

---

## Device Physics — COMSOL

**[Interface Trap Effects on MOSFET Characteristics — COMSOL Multiphysics Study](https://github.com/sachinathani05/VLSI/tree/main/Device_Simulation/Interface-Trap-MOSFET-COMSOL)** — MSc dissertation. MOSCAP 1D → nMOSFET 2D (Dit sweep, mobility decomposition, device scaling) → CMOS inverter.

---

## Other Projects

- **[UART RTL-to-GDSII — OpenLane / SKY130](https://github.com/sachinathani05/VLSI/tree/main/RTL_to_GDSII_Projects/P3_RTL_to_GDSII_OpenLane_SKY130)** — synthesis (267 cells, 60 FFs, 0 violations) · floorplan 40.1% utilisation · CTS skew ~1.6 ps · 0 DRC/antenna/routing violations · 0 setup/hold violations across 9 PVT corners · 3 GDSII files
- **[SPI Master — Directed Verification](https://github.com/sachinathani05/VLSI/tree/main/RTL_to_GDSII_Projects/P1_SPI_Master_RTL_Directed_Verification)** — 5-state Moore FSM · 6/6 directed tests passing · 6 RTL bugs found and fixed
- **[Digital RTL — Verilog (Vivado / iVerilog)](https://github.com/sachinathani05/VLSI/tree/main/Verilog)** — 4-bit ALU · UART transmitter FSM · traffic light controller · 4-bit counter · sequence detector · adder / comparator / MUX / register
- **[RTOS — Motorola 68000 Assembly (EEE8087)](https://github.com/sachinathani05/VLSI/tree/main/RTOS)** — round-robin scheduler · 16-register context switch · mutex with blocked queue · 6 system calls · two applications

---

## 🛠 Technical Skills

### Circuit Design & Simulation
`Cadence Spectre` · `Cadence Virtuoso ADE / ADE-XL` · `LTSpice` · `Verilog-A`

### Physical Design & Verification
`Cadence Virtuoso Layout` · `Assura DRC / LVS / RCX` · `Mentor Calibre (DRC/LVS/PEX, 65nm)`

### Process Nodes
`45nm GPDK045` · `65nm UMC` · `90nm GPDK090` · `SKY130 130nm`

### Scripting & Automation
`SKILL (Cadence)` · `Python` · `TCL`

### Digital (secondary)
`SystemVerilog` · `Verilog` · `OpenLane` · `OpenSTA` · `Xilinx Vivado`

---

## 📄 Publications

### Smart Band Communication for Visually and Auditory Impaired People
**IEEE Xplore — ICMNWC 2021**  
Wearable assistive device for deafblind communication. ESP8266 + SqueezeNet CNN (TensorFlow/Keras) trained on 1,000 images, 8 gesture categories, 75–78% recognition accuracy. Google SpeechRecognition API, ~95% speech-to-text accuracy.

### Crop Gen Forecast — IoT + ML Crop Price Prediction
**IJRASET**  
Soil NPK + pH sensors → NodeMCU/ESP8266 → ThingSpeak. Random Forest + Decision Tree. Flask web app with 6/12-month crop price forecasting.

---

## 🎓 Certifications

**Chip-based VLSI Design for Industrial Applications** — L&T EduTech / Coursera · June 2025  
**VLSI CAD Part I: Logic & Part II: Layout** — University of Illinois / Coursera · March 2025  
🏅 [Cadence Certifications — Credly](https://www.credly.com/users/sachin-athani.d4e717bf/badges)

---

## 🎓 Education

**MSc Microelectronics: Systems and Devices** — Newcastle University, UK · 2025–2026  
Low-Power VLSI Design · Microelectronics Design Tools · Advanced Device Fabrication · Advanced Electronic Devices · Real-Time Embedded Systems

**BE Electronics and Communication Engineering** — BNM Institute of Technology (VTU), India · 2022 · CGPA 8.2/10

---

## 💼 Industry Experience

**Software Engineer II — Checkpoint Systems, Bengaluru** · Sept 2022 – Nov 2024  
Functional verification and test automation across 3 concurrent RFID-based retail product lines. 900+ test cases, 500+ verified defects, 200+ API validations. Regression suites and root-cause documentation — the same rigour applied to DRC waiver logs and layout sign-off in the projects above.

---

## 📬 Contact

📧 sachinathani05@gmail.com  
🔗 [linkedin.com/in/sachin-athani](https://www.linkedin.com/in/sachin-athani)  
📍 Newcastle, UK · Graduate Route Visa · open to roles in the UK and India (Bengaluru)

---

*Last updated December 2026.*
