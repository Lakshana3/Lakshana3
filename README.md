# Lakshana Ramalingam

**M.E. VLSI Design (2025)** · VLSI design and verification candidate · RTL, UVM and analog IC design

I design transistor-level circuits from hand analysis first, then check every number in SPICE. My recent work compares long-channel (Level 1) and TSMC 180 nm BSIM3 behaviour in common-source amplifiers, with selected hand calculations compared against LTspice results.

[LinkedIn](https://linkedin.com/in/rlakshana) · [Portfolio](https://lakshana3.github.io/)

---

## Analog design work

| Project | What it shows | Tools |
|---|---|---|
| **CS amplifier load study (private coursework)** | Resistive, diode-connected and current-mirror loads in Level 1 and TSMC 180 nm BSIM3: gain, bandwidth, GBW, output swing and THD, using hand analysis and LTspice comparisons; evidence currently private | LTspice, BSIM3 |
| [**Bandgap voltage reference (SKY130)**](https://github.com/Lakshana3/BGR-design-using-Sky130) | In progress: planned BJT bandgap with PTAT/CTAT branches, self-biased current mirror and startup; original simulations and layout pending | ngspice, Magic, Netgen |
| [**Direct-conversion RF transceiver spec**](https://github.com/Lakshana3/vsdRFtxRx) | Block-level spec and receive link budget for a 20 MHz LTE signal at 2.4 GHz | System-level analysis |

## Digital design, verification and implementation

| Project | Summary |
|---|---|
| APB protocol verification in UVM | M.E. project (previously completed); source files reconstructed, new simulator regression pending. |
| FIFO design and verification using UVM | M.E. project: parameterized FIFO, full/empty/overflow cases, randomized sequences, scoreboard and functional coverage. |
| UART design and verification using UVM | M.E. project: UART transmitter and receiver RTL design and UVM verification; public source evidence pending. |
| [UART Rockers group project](https://github.com/UART-Rockers/UART-Design-and-Verification) | Separate collaborative learning project on UART design and verification; not the M.E. coursework repository. |
| [Sparse CNN accelerator (M.E. thesis)](https://github.com/Lakshana3/Sparse-CNN-Accelerator) | Radix-4 Booth MAC with sparsity gating, RTL to GDSII in OpenLane2/SKY130; see repository. ICCSP 2025 paper. |
| [Physical design with OpenLANE](https://github.com/Lakshana3/Advanced-Physical-Design-using-OpenLANE-Sky130) | Custom inverter cell from Magic layout to LEF, integrated into an RTL-to-GDSII flow (VSD workshop) |
| [RTL design in Verilog (SKY130)](https://github.com/Lakshana3/RTL-Design-using-Verilog-with-SKY130-Technology) | Synthesis, GLS and optimisation labs (VSD workshop) |
| [TCL for VLSI automation](https://github.com/Lakshana3/tcl-scripting-vlsi-automation) | TCL scripts that turn a design CSV into synthesis and timing inputs (VSD workshop) |
| [Semiconductor packaging](https://github.com/Lakshana3/Semiconductor_Packaging) | ANSYS Icepak thermal simulation of a flip-chip BGA (VSD-IAT workshop) |

## Tools

**Analog:** LTspice · TSMC 180 nm BSIM3 · learning ngspice, Magic, Netgen and SKY130 analog flow
**Scripting:** Python · TCL
**Digital:** Verilog · SystemVerilog/UVM · OpenLane2 · Vivado

## Publication

Lakshana R and M. Malathi, "Design and Analysis of a Radix-4 Booth Multiplier with Approximate Computing and Sparsity Adaptation for Convolutional Neural Network Acceleration," 11th ICCSP, 2025.
