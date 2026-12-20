# 20-Channel MOS Gas Sensor Array Measurement System (Portable E-Nose)

[![MCU](https://img.shields.io/badge/MCU-STM32F401CCU6-blue.svg)](https://www.st.com/)
[![EDA](https://img.shields.io/badge/EDA-Altium%20Designer-orange.svg)](https://www.altium.com/)
[![IDE](https://img.shields.io/badge/IDE-STM32CubeIDE-green.svg)](https://www.st.com/en/development-tools/stm32cubeide.html)
[![Status](https://img.shields.io/badge/Status-Hardware%20Verified%20(v1.0)-success.svg)]()

A compact, low-noise, 20-channel Metal-Oxide-Semiconductor (MOS) gas sensor array acquisition and micro-heater control system designed as a proof-of-concept **Portable Electronic Nose (E-Nose)**. Developed for non-invasive disease diagnostics (breath VOC analysis) and real-time environmental monitoring.

> **Academic Context:** Project 1 (*Đồ án 1*) – School of Materials Science and Engineering, Hanoi University of Science and Technology (HUST)  
> **Author:** Cao Hoàng Long  
> **Supervisor:** Assoc. Prof. Dr. Nguyễn Văn Duy  

---

<!-- ===================================================================== -->
<!-- 📸 IMAGE PLACEHOLDER 1: HERO / COMPLETE SYSTEM OVERVIEW               -->
<!-- ===================================================================== -->
> **[📸 INSERT IMAGE HERE: Complete Hardware Setup]**  
> *Suggested image:* Photo of the assembled 20-channel E-Nose PCB connected to the sensor array module, HMI screen, and USB/power cables (corresponds to **Figure 4.2** in the report).  
> *Markdown syntax:* `![Complete System Setup](docs/images/system_overview.jpg)`

---

## 📖 Table of Contents
- [Overview & Motivation](#-overview--motivation)
- [Key Features & Specifications](#-key-features--specifications)
- [System Architecture](#-system-architecture)
- [Hardware Design](#-hardware-design)
- [Firmware & Auto-Ranging Algorithm](#-firmware--auto-ranging-algorithm)
- [Experimental Results & Current State](#-experimental-results--current-state)
- [Repository Structure](#-repository-structure)
- [Known Limitations & Roadmap](#-known-limitations--roadmap)
- [References](#-references)

---

## 🎯 Overview & Motivation

Traditional diagnostic methods (e.g., Gas Chromatography-Mass Spectrometry) are bulky, expensive, and non-portable. Metal-Oxide-Semiconductor (MOS) gas sensor arrays offer high sensitivity, fast response, and low cost, but designing multi-channel readout hardware presents major engineering challenges:
1. **Ultra-Wide Resistance Dynamic Range:** Sensor resistance ($R_{\text{sen}}$) varies from hundreds of Ohms ($\Omega$) to over $100\text{ M}\Omega$ depending on gas concentration and sensing material.
2. **Precision Micro-Heater Control:** MOS sensors require stable operating temperatures ($150^\circ\text{C} - 450^\circ\text{C}$). Switching noise from standard PWM heater drivers easily couples into high-impedance analog measurement paths.
3. **Scalability & Mixed-Signal Isolation:** Reading 20 channels simultaneously without bulky discrete resistor networks while isolating digital/power switching noise from a 16-bit ADC.

This project solves these challenges using an **auto-ranging dynamic voltage divider** paired with **linear DC micro-heater drivers**.

---

## ✨ Key Features & Specifications

| Parameter | Specification | Verified Performance |
| :--- | :--- | :--- |
| **Microcontroller** | STM32F401CCU6 (ARM Cortex-M4 + FPU @ 84 MHz) | Stable 20-channel sweep & peripheral control |
| **Sensor Capacity** | 20 MOS Channels (organized as $4 \text{ clusters} \times 5 \text{ sensors}$) | Expandable up to 32 channels using unused MUX pins |
| **Resistance Measurement Range** | Few hundred $\Omega$ up to $100\text{ M}\Omega$ | Verified from $275\ \Omega$ to $385\text{ k}\Omega$ + `OPEN (>100M)` detection |
| **Auto-Ranging Reference** | Dual 10-bit Digital Potentiometers (`AD5235`, $250\text{ k}\Omega$, 1024 steps) | Dynamic midpoint voltage tracking ($V_{\text{out}} \approx V_{\text{in}}/2$) |
| **Analog Front-End (AFE)** | $4\times$ `TMUX1108` (3 pA leakage) + `OPA333` Zero-Drift Buffers + `ADS1115` (16-bit ADC) | Ultra-low crosstalk ($0.37\text{ mV}$ noise floor on open channel at $R_{\text{ref}}=225\text{ k}\Omega$) |
| **Micro-Heater Control** | 4 Independent Linear Channels (`MCP4822` 12-bit DAC + `OPA2340` + `APM4015P` P-MOSFET) | $0 - 4.095\text{ V}$ output, $1\text{ mV}$ resolution, **$\approx 0.25\%$ average relative error** |
| **Power Architecture** | 12V DC / 2S LiPo input $\rightarrow$ `MP2315` Buck + isolated Analog/Digital LDOs | Average current **$0.15\text{ A}$** ($\approx 1.8\text{ W}$), zero overheating over 3h continuous run |
| **Interfaces & HMI** | USB-UART (`CH340G`), `TJC3224` Touch HMI, Active Buzzer, SWD | Real-time PC data logging & visual status feedback |

---

## 🏗 System Architecture

The 20 sensors are grouped into **4 clusters of 5 sensors**. During each scan step ($S_1$ through $S_5$), four 8:1 ultra-low-leakage analog multiplexers (`TMUX1108`) simultaneously route 4 sensors into 4 independent dynamic voltage dividers (`AD5235`). Buffered voltages (`OPA333`) are sampled in parallel by a 4-channel 16-bit Delta-Sigma ADC (`ADS1115`). Simultaneously, 4 linear feedback loops provide ripple-free DC heating power to each sensor cluster.

<!-- ===================================================================== -->
<!-- 📸 IMAGE PLACEHOLDER 2: SYSTEM BLOCK DIAGRAM & SIGNAL FLOW            -->
<!-- ===================================================================== -->
> **[📸 INSERT IMAGE HERE: System Architecture & Signal Flow Diagram]**  
> *Suggested image:* Overall system block diagram and detailed SPI/I2C/UART signal flow (corresponds to **Figure 3.1** and **Figure 3.2** in the report).  
> *Markdown syntax:* `![System Architecture](docs/images/block_diagram.png)`

---

## 🔧 Hardware Design

Designed in **Altium Designer** as a compact 2-layer mixed-signal PCB with strict spatial partitioning:

1. **Hybrid Low-Noise Power Supply:**
   - **Main Step-Down:** `MP2315` synchronous buck converter ($12\text{ V} \rightarrow 5\text{ V}$, $500\text{ kHz}$, $3\text{ A}$ max) for high-efficiency heater power delivery.
   - **Isolated Analog/Digital Rails:** Dedicated `AMS1117-5V` (`5VA`) for the `AD5235`, `TMUX1108`, and `OPA333`; dual independent `AP2112K-3.3` LDOs separating `3.3V_MCU` (digital logic) from `3.3V_ADC` (analog reference/sensor bias).
2. **Linear Micro-Heater Driver ($\times 4$ Channels):**
   - Combines a 12-bit SPI DAC (`MCP4822`, Gain $\times 2 \rightarrow 0 - 4.095\text{ V}$), rail-to-rail op-amp (`OPA2340`), and P-channel MOSFET (`APM4015P`) in a common-source configuration.
   - Negative feedback is taken directly from the MOSFET Drain to the non-inverting (`+`) op-amp input (compensating for the $180^\circ$ phase inversion of the P-MOSFET), forcing $V_{\text{Heater}} = V_{\text{DAC}}$ regardless of $R_{\text{DS(on)}}$ drift or threshold variations.
3. **20-Channel Readout Front-End:**
   - Connects to the external sensor array board via a standardized **$2 \times 17$ (34-pin) IDC header (`J2`)**.
   - High-impedance analog traces are kept short near the bottom edge, surrounded by stitched ground polygons (`Via Stitching`) to suppress EMI.

<!-- ===================================================================== -->
<!-- 📸 IMAGE PLACEHOLDER 3: SCHEMATIC & PCB LAYOUT (2D / 3D)              -->
<!-- ===================================================================== -->
> **[📸 INSERT IMAGE HERE: Altium Hierarchical Schematic & 2D/3D PCB Layout]**  
> *Suggested images:*  
> 1. Hierarchical top-level schematic (**Figure 3.4**)  
> 2. 2D PCB routing & 3D render (**Figure 3.5**)  
> *Markdown syntax:*  
> `![PCB 3D Render](docs/images/pcb_3d.png)`  
> `![Schematic Overview](docs/images/schematic.png)`

---

## 💻 Firmware & Auto-Ranging Algorithm

Developed in C using **STM32CubeIDE (HAL)**, the firmware executes a deterministic 5-block sweep (`Block 1/5` to `Block 5/5`) to measure all 20 channels:

1. **MUX Channel Selection:** Sets address pins `Mux-A0..A2` (`PB3..PB5`) and enables `ENMux` (`PB12`) to connect 4 sensors simultaneously.
2. **Initial Measurement & Auto-Ranging:** Sets an initial reference resistance $R_{\text{ref}}$ (e.g., $10\text{ k}\Omega$) on `AD5235` via `SPI1` and reads $V_{\text{out}}$ from `ADS1115` via `I2C1`.
   - If $V_{\text{out}}$ is too low ($R_{\text{sen}} \gg R_{\text{ref}}$), $R_{\text{ref}}$ steps up ($100\text{ k}\Omega \rightarrow 225\text{ k}\Omega$).
   - If $V_{\text{out}}$ is too high ($R_{\text{sen}} \ll R_{\text{ref}}$), $R_{\text{ref}}$ steps down (e.g., $1,175\ \Omega$).
3. **Resistance Calculation & Open-Circuit Detection:**
   $$R_{\text{sen}} = R_{\text{ref}} \times \left(\frac{V_{\text{in}}}{V_{\text{out}}} - 1\right)$$
   If $V_{\text{out}}$ falls below the noise threshold at maximum $R_{\text{ref}} = 225\text{ k}\Omega$ (e.g., $V_{\text{out}} \approx 0.37\text{ mV}$), the channel is flagged as `OPEN (>100M)`.
4. **Data Streaming & HMI:** Formats and streams full-sweep telemetry over `USART1` (`CH340G`) to the PC and updates the `TJC3224` touch display via `USART2` (`0xFF 0xFF 0xFF` packet termination).

---

## 📊 Experimental Results & Current State

**Current Project State:** Hardware v1.0 is fully fabricated, assembled, and bench-tested with precision reference resistors and continuous endurance runs.

<!-- ===================================================================== -->
<!-- 📸 IMAGE PLACEHOLDER 4: ASSEMBLED PCB & BENCH TESTING                 -->
<!-- ===================================================================== -->
> **[📸 INSERT IMAGE HERE: Fabricated PCB (Top/Bottom) & Test Bench]**  
> *Suggested images:*  
> 1. Close-up of the soldered Top and Bottom PCB layers (**Figure 4.1**)  
> 2. Precision reference resistor array test setup (**Figure 4.4**)  
> *Markdown syntax:* `![Assembled PCB](docs/images/pcb_assembled.jpg)`

### 1. Micro-Heater Output Accuracy (`MCP4822` – `OPA2340` – `APM4015P`)
Tested across 6 voltage setpoints from $0\text{ V}$ to $4.095\text{ V}$, achieving an average relative error of **$\approx 0.25\%$** (exceeding the $< 0.5\%$ design target):

| $V_{\text{set}}$ | $V_{\text{H1}}$ | $V_{\text{H2}}$ | $V_{\text{H3}}$ | $V_{\text{H4}}$ | Avg. Relative Error |
| :---: | :---: | :---: | :---: | :---: | :---: |
| $0\text{ mV}$ | $0\text{ mV}$ | $0\text{ mV}$ | $0\text{ mV}$ | $0\text{ mV}$ | $0.00\%$ |
| $1000\text{ mV}$ | $995\text{ mV}$ | $998\text{ mV}$ | $1007\text{ mV}$ | $1002\text{ mV}$ | $0.40\%$ |
| $2000\text{ mV}$ | $1983\text{ mV}$ | $1990\text{ mV}$ | $1998\text{ mV}$ | $2004\text{ mV}$ | $0.41\%$ |
| $3000\text{ mV}$ | $2990\text{ mV}$ | $2995\text{ mV}$ | $3000\text{ mV}$ | $3003\text{ mV}$ | $0.15\%$ |
| $4000\text{ mV}$ | $3985\text{ mV}$ | $3993\text{ mV}$ | $4001\text{ mV}$ | $4005\text{ mV}$ | $0.18\%$ |
| $4095\text{ mV}$ | $4085\text{ mV}$ | $4090\text{ mV}$ | $4096\text{ mV}$ | $4100\text{ mV}$ | $0.13\%$ |

### 2. Auto-Ranging & 3-Hour Continuous Deployment Test
- **Endurance & Power:** Operated continuously for **3 hours** with zero MCU hangs, consistent sweep data, no component overheating, and an average current draw of **$0.15\text{ A}$** at $12\text{ V}$.
- **Crosstalk Isolation:** In `Block 2/5`, an open-circuit channel (`Sen4-S2`, $R_{\text{ref}} = 225\text{ k}\Omega$) adjacent to active channels carrying up to $980\text{ mV}$ measured only **$0.37\text{ mV}$**, confirming minimal leakage and crosstalk.

<!-- ===================================================================== -->
<!-- 📸 IMAGE PLACEHOLDER 5: UART SERIAL LOG & HEATER/SAMPLING PLOTS       -->
<!-- ===================================================================== -->
> **[📸 INSERT IMAGE HERE: UART Terminal Output & Measurement Curves]**  
> *Suggested images:*  
> 1. Screenshot of the 20-channel UART full sweep terminal output (**Figure 4.6**)  
> 2. Heater voltage linearity graph & ADC settling/sampling curves (**Figure 4.3** & **Figure 4.5**)  
> *Markdown syntax:* `![UART Serial Log](docs/images/uart_output.png)`

---

## 📁 Repository Structure

```text
├── Hardware/
│   ├── Altium_Project/        # Hierarchical schematics (.SchDoc) & 2-layer PCB (.PcbDoc)
│   ├── Gerber_Files/          # Manufacturing Gerbers & drill files
│   └── BOM/                   # Bill of Materials (BOM)
├── Firmware/
│   ├── Core/                  # STM32F401 HAL initialization, auto-ranging & heater control
│   ├── Drivers/               # Custom drivers for AD5235, MCP4822, TMUX1108, ADS1115, TJC3224
│   └── Enose_20Ch.ioc         # STM32CubeMX pinout & peripheral configuration
├── Docs/
│   ├── Report/                # Full project report (.docx / .pdf)
│   └── images/                # Place project photos, schematics, and plots here
└── README.md
```

---

## 🚀 Known Limitations & Roadmap

- [ ] **On-Board Auto-Calibration Resistor:** Add a precision $0.1\%$ reference resistor to automatically calibrate out the $\pm 20\%$ end-to-end tolerance of the `AD5235` digital potentiometers in firmware.
- [ ] **Closed-Loop Heater Temperature PID:** Add high-side current sensing on the micro-heater channels to measure heater resistance directly and close the thermal PID loop (enabling temperature modulation / thermal cycling).
- [ ] **Channel Expansion ($20 \rightarrow 32$ Channels):** Utilize the 3 remaining unused inputs on each `TMUX1108` (currently using 5 of 8 channels) to scale to 32 sensors without additional multiplexer ICs.
- [ ] **Pneumatic & IoT Integration:** Integrate solenoid valve/pump drivers for automated gas sampling/purging and add BLE/Wi-Fi telemetry with TinyML/PC pattern recognition.

---

## 📚 References

1. K. Persaud and G. Dodd, *"Analysis of discrimination mechanisms in the mammalian olfactory system using a model nose,"* Nature, vol. 299, pp. 352–355, 1982.
2. F. Röck, N. Barsan, and U. Weimar, *"Electronic nose: Current status and future trends,"* Chemical Reviews, vol. 108, no. 2, pp. 705–725, 2008.
3. V. Galstyan et al., *"Electronic noses based on metal oxide nanowires: A review,"* Nanotechnology Reviews, vol. 11, no. 1, pp. 901–920, 2022.
4. Datasheets: `STM32F401CCU6` (ST), `AD5235` (Analog Devices), `TMUX1108` / `ADS1115` / `OPA333` / `OPA2340` (Texas Instruments), `MCP4822` (Microchip), `MP2315` (MPS).