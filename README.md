<div align="center">

# Hi, I'm Mohammed Omer Farooq

**M.Tech VLSI Design & Embedded Systems | ASIC Physical Design (RTL-to-GDSII) • Analog & Custom Layout • RFSoC Hardware**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Mohammed%20Omer%20Farooq-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mohammed-omer-farooq-208276237)
[![Email](https://img.shields.io/badge/Email-contact.omers.bus%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:contact.omers.bus@gmail.com)
[![Location](https://img.shields.io/badge/Bengaluru-India-1F2937?style=for-the-badge&logo=googlemaps&logoColor=white)](#)

</div>

---

### About Me

I am an **M.Tech candidate in VLSI Design & Embedded Systems** at **Dayananda Sagar College of Engineering (DSCE), Bengaluru**, building my career in **ASIC Physical Design (PnR, STA, Timing Closure, DRC/LVS)** and **Analog / Custom IC Layout**.

- **Primary Career Focus — Physical Design & Custom IC Layout:** Hands-on RTL-to-GDSII implementation (Floorplanning, Power Planning, Placement, CTS, Routing, STA, ECO Timing Closure, DRC/LVS, DFM) on 28nm/32nm nodes using **Synopsys IC Compiler** & **OpenROAD**, alongside 180nm CMOS schematic/layout & low-power adiabatic circuit design in **Cadence Virtuoso**.
- **Hands-On Hardware & RTL Experience:** Currently working on **Zynq UltraScale+ RFSoC ZU49DR** telemetry modulation & multi-waveform hardware design (Pure VHDL RTL & Vitis HLS) as a Project Trainee at **ISRO–ISTRAC** and Intern at **FalconX Electro Technologies**, complemented by SystemVerilog Assertion-Based Verification (SVA) and TinyML hardware fault modeling.

---

### Experience & Training

- **Project Trainee — ISRO–ISTRAC, Bengaluru** *(Aug 2026 – Present)*
  - Designing and validating an L/S-band **Telemetry Modulation Simulator (PCM, BPSK, PM)** in **100% pure VHDL RTL** on **AMD/Xilinx RFSoC ZU49DR** (`Vivado`), verified across **15/15** hardware test cases on a **RIGOL DSA832E** spectrum analyzer.
- **Intern — FalconX Electro Technologies Pvt. Ltd., Bengaluru** *(Sep 2026 – Present)*
  - Working on RFSoC ZU49DR hardware integration, RF-DAC signal chain testing, and **Vitis HLS** multi-waveform prototyping (**SOQPSK-TG, OFDM, OTFS**, Mach 1–5 Doppler channel modeling, ±0.05 dB digital gain control).
- **Physical Design Trainee — Takshila Institute of VLSI Technologies, Bengaluru** *(Jan 2025 – Present)*
  - Executed end-to-end **RTL-to-GDSII** physical design using **Synopsys IC Compiler (ICC)** for multiclock designs (`~400 MHz`, `50K+` standard cells, multiple macros) on **28nm/32nm** nodes — covering floorplanning, IO/power planning, placement, CTS, routing, STA, ECO timing closure, and DRC/LVS verification.

---

### Core Technical Skills & EDA Toolchain

| Domain | Tools & Technologies |
| :--- | :--- |
| **ASIC Physical Design (PnR & Signoff)** | Synopsys IC Compiler (ICC), OpenROAD (RTL-to-GDSII), Cadence Genus (Synthesis), Cadence Tempus (STA), Floorplanning, Placement, CTS, Routing, Timing Closure, ECO, DRC/LVS, DFM |
| **Analog / Custom IC & Low-Power VLSI** | Cadence Virtuoso (Schematic, ADE Transient/Power Analysis, Custom Layout), 180nm–28nm CMOS, Adiabatic / Charge-Recovery Logic (ECRL), Memory Cell Design & Layout |
| **RTL, FPGA & Verification** | Xilinx Vivado, Zynq UltraScale+ RFSoC (ZU49DR), VHDL, Verilog, SystemVerilog (SVA & Functional Coverage), Cadence Xcelium, Synopsys VCS, Icarus Verilog |
| **Scripting & Embedded** | Tcl, Python, MATLAB, C/C++, TinyML (TFLite INT8), QNX-Style RTOS Concepts |

---

### Featured VLSI, Physical Design & Hardware Projects

#### ASIC Physical Design & Custom IC Layout
| Project | Technology / Tools | Key Highlights |
| :--- | :--- | :--- |
| **[AES-128 Core Physical Design](https://github.com/MomerF/aes128_openroad_project)** | OpenROAD RTL-to-GDSII | Automated RTL-to-GDSII Physical Design flow (floorplan, placement, CTS, routing, GDSII) for AES-128 core. |
| **[Adiabatic 2:1 TG-MUX (Low-Power VLSI)](https://github.com/MomerF/adiabatic-2to1-tg-mux-180nm)** | Cadence Virtuoso, 180nm CMOS | ECRL-based Adiabatic Transmission-Gate 2:1 MUX achieving **75% average power reduction** (`20 µW → 5 µW`) vs. conventional CMOS TG-MUX. |
| **ORCA TOP Physical Design Implementation** *(Training / PD Flow)* | Synopsys ICC, 28nm/32nm | Full PnR flow (50K+ cells, ~400 MHz): floorplanning, power grid, placement, CTS, routing, STA & ECO timing closure, DRC/LVS signoff. *(Foundry PDK/GDSII omitted for NDA compliance.)* |
| **Memory Block Element Design & Layout** *(Academic)* | Cadence Virtuoso | Transistor-level schematic capture, simulation, and DRC/LVS-clean custom layout of memory cell building blocks. |

#### RFSoC Hardware, Verification & Embedded Systems
| Project | Technology / Tools | Key Highlights |
| :--- | :--- | :--- |
| **[RFSoC ZU49DR Telemetry Simulators (NDA-Safe Showcase)](https://github.com/MomerF/rfsoc-zu49dr-telemetry-showcase)** | Xilinx Vivado, RFSoC ZU49DR, Pure VHDL & Vitis HLS | **M.Tech Project (ISRO–ISTRAC, ongoing):** Pure VHDL PCM/BPSK/PM L/S-band simulator (15/15 RIGOL DSA832E tests).<br>**Internship:** Vitis HLS multi-waveform simulator (SOQPSK-TG, OFDM, OTFS, Mach 1–5 Doppler, ±0.05 dB gain). |
| **[GaN HEMT MMIC AI Fault Monitor (TinyML)](https://github.com/MomerF/gan-mmic-ai-fault-monitor)** | Verilog RTL Fault Sim, Python, TFLite INT8 | 2,208-sample SA0/SA1 fault dataset across 11 nets; 3-tier ML (RF/SVM/1D-CNN) reaching **89.1% binary accuracy (94.3% F1)**, quantized to **81.4 KB INT8** (**0.12 mW** on nRF52840). |
| **[Vending Machine FSM Verification (SVA)](https://github.com/MomerF/vending-machine-sva-verification)** | SystemVerilog, SVA, Cadence Xcelium / VCS | 5-state Moore FSM verified with 7 SVA properties, 8 directed test suites (**21/21 PASS**), and **90.0% functional coverage**. |
| **[QNX-Style Priority-Aware RTOS Simulation](https://github.com/MomerF/qnx-rtos-dining-philosophers)** | Python, RTOS Scheduling, IPC | QNX Neutrino-inspired Pulse IPC, ForkServer Resource Manager, PIP, Priority Aging, and EDF tracking (**0 deadlocks**, **0 EDF misses**, **Jain's FI = 0.946**). |

---

### Open to Opportunities

Seeking entry-level / fresher roles in **ASIC Physical Design**, **Analog & Custom IC Layout**, **STA / Signoff**, and **VLSI / FPGA Hardware Engineering**.

- **LinkedIn:** [linkedin.com/in/mohammed-omer-farooq-208276237](https://www.linkedin.com/in/mohammed-omer-farooq-208276237)
- **Email:** `contact.omers.bus@gmail.com`
