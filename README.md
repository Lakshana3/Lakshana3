# Lakshana Ramalingam

**M.E. VLSI Design (2025)** · VLSI design and verification candidate · RTL, UVM and analog IC design

I design transistor-level circuits from hand analysis first, then check selected calculations in SPICE. My recent work compares long-channel (Level 1) and TSMC 180 nm BSIM3 behaviour in common-source amplifiers, with selected hand calculations compared against LTspice results.

[LinkedIn](https://linkedin.com/in/rlakshana) · [Portfolio](https://lakshana3.github.io/) · [Resume (PDF)](https://lakshana3.github.io/Lakshana_Ramalingam_Public_VLSI_CV.pdf)

---

## Featured VLSI projects

| Project | Focus |
|---|---|
| [**Sparse CNN accelerator — M.E. final-year project**](https://github.com/Lakshana3/Sparse-CNN-Accelerator) | Academic Radix-4 Booth MAC and OpenLane2/SKY130 implementation; separate corrected RTL passed 65,536 exhaustive Booth products and 18,592 output checks. Historical PPA is not sign-off evidence. |
| [**Tcl scripting for VLSI automation**](https://github.com/Lakshana3/tcl-scripting-vlsi-automation) | Tcl-driven synthesis and timing input generation using Yosys and OpenTimer. |
| **FPGA implementation of a low-power CNN accelerator** (private repository) | Academic FPGA implementation using Vivado; separately corrected RTL reference passed 33,024 block checks. Vivado reimplementation pending. |
| [**Semiconductor packaging**](https://github.com/Lakshana3/Semiconductor_Packaging) | Flip-chip BGA thermal simulation using ANSYS Icepak. |
| [**RISC-V MYTH workshop**](https://github.com/Lakshana3/RISC-V-MYTH-Workshop-Portfolio) | Completed workshop assignments: TL-Verilog calculator, pipelined RISC-V core and Makerchip diagrams/waveforms. |

## Analog design work

| Project | What it shows | Tools |
|---|---|---|
| **CS amplifier load study (private coursework)** | Resistive, diode-connected and current-mirror loads in Level 1 and TSMC 180 nm BSIM3: gain, bandwidth, GBW, output swing and THD, using hand analysis and LTspice comparisons; evidence currently private | LTspice, BSIM3 |
| [**Bandgap voltage reference (SKY130)**](https://github.com/Lakshana3/BGR-design-using-Sky130) | In progress: planned BJT bandgap with PTAT/CTAT branches, self-biased current mirror and startup; original simulations and layout pending | ngspice, Magic, Netgen |
| [**Direct-conversion RF transceiver spec**](https://github.com/Lakshana3/vsdRFtxRx) | Block-level spec and receive link budget for a 20 MHz LTE signal at 2.4 GHz | System-level analysis |

## Digital design, verification and implementation

| Project | Summary |
|---|---|
| APB protocol verification in UVM | M.E. project (previously completed); AI-assisted reconstruction; class-based UVM regression passed (318 transactions, zero UVM errors/fatals, seed 42); private evidence. |
| FIFO design and verification using UVM | M.E. project: parameterized FIFO; reconstructed RTL and UVM testbench; class-based UVM regression passed (1,034 checks, zero UVM errors/fatals, seed 42); private evidence. |
| UART design and verification using UVM | M.E. project: UART transmitter and receiver RTL and UVM testbench reconstructed; class-based UVM regression passed (310 TX, 304 RX, one framing-error test, zero UVM errors/fatals, seed 42); private evidence. |
| [UART Rockers group project](https://github.com/UART-Rockers/UART-Design-and-Verification) | Separate collaborative learning project on UART design and verification; not the M.E. coursework repository. |
| [Physical design with OpenLANE](https://github.com/Lakshana3/Advanced-Physical-Design-using-OpenLANE-Sky130) | Custom inverter cell from Magic layout to LEF, integrated into an RTL-to-GDSII flow (VSD workshop) |
| [RTL design in Verilog (SKY130)](https://github.com/Lakshana3/RTL-Design-using-Verilog-with-SKY130-Technology) | Synthesis, GLS and optimisation labs (VSD workshop) |

## Tools

**Analog:** LTspice · TSMC 180 nm BSIM3 · learning ngspice, Magic, Netgen and SKY130 analog flow
**Scripting:** Python · TCL
**Digital:** Verilog · SystemVerilog/UVM · OpenLane2 · Vivado

