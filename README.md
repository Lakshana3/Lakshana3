# Lakshana Ramalingam

**M.E. VLSI Design (2025)** · VLSI design and verification candidate · RTL, UVM and analog IC design

I design transistor-level circuits from hand analysis first, then check selected calculations in SPICE. My recent work compares long-channel (Level 1) and TSMC 180 nm BSIM3 behaviour in common-source amplifiers, with selected hand calculations compared against LTspice results.

[LinkedIn](https://linkedin.com/in/rlakshana) · [Portfolio](https://lakshana3.github.io/) · [Resume (PDF)](https://lakshana3.github.io/Lakshana_Ramalingam_Public_VLSI_CV.pdf)

---

## Featured VLSI projects

| Project | Focus |
|---|---|
| [**Sparse CNN accelerator — M.E. final-year project**](https://github.com/Lakshana3/Sparse-CNN-Accelerator) | Academic Radix-4 Booth MAC and OpenLane2/SKY130 implementation; separate corrected RTL passed 65,536 exhaustive Booth products and 18,592 output checks. Full-array generic synthesis passed for 16 engines and 128 blocks; corrected physical sign-off pending. |
| [**Tcl scripting for VLSI automation**](https://github.com/Lakshana3/tcl-scripting-vlsi-automation) | Tcl-driven synthesis and timing input generation using Yosys and OpenTimer. |
| **FPGA implementation of a low-power CNN accelerator** | Academic FPGA implementation using Vivado; separately corrected RTL reference passed 33,024 block checks. Vivado reimplementation pending. |
| [**Semiconductor packaging**](https://github.com/Lakshana3/Semiconductor_Packaging) | Flip-chip BGA thermal simulation using ANSYS Icepak. |
| [**RISC-V MYTH workshop**](https://github.com/Lakshana3/RISC-V-MYTH-Workshop-Portfolio) | Completed workshop assignments: TL-Verilog calculator, pipelined RISC-V core and Makerchip diagrams/waveforms. |

## Analog design work

| Project | What it shows | Tools |
|---|---|---|
| **CS amplifier load study** | Resistive, diode-connected and current-mirror loads in Level 1 and TSMC 180 nm BSIM3: gain, bandwidth, GBW, output swing and THD, using hand analysis and LTspice comparisons; Level 1 AC cross-checked in ngspice (19 December 2026) | LTspice, BSIM3 |
| [**Bandgap voltage reference (SKY130)**](https://github.com/Lakshana3/BGR-design-using-Sky130) | In progress: planned BJT bandgap with PTAT/CTAT branches, self-biased current mirror and startup circuit, with temperature, supply and corner results; layout pending | ngspice, Magic, Netgen |
| [**Direct-conversion RF transceiver spec**](https://github.com/Lakshana3/vsdRFtxRx) | Block-level spec and receive link budget for a 20 MHz LTE signal at 2.4 GHz | System-level analysis |

## Digital design, verification and implementation

| Project | Summary |
|---|---|
| APB protocol verification in UVM | M.E. coursework (March 2024); later APB4 implementation tests reads/writes, byte strobes, wait states and errors. December 2026 class-based UVM regression: 318 transactions, zero UVM errors/fatals. |
| FIFO design and verification using UVM | M.E. coursework (June 2024); parameterized FIFO with queue scoreboard and boundary testing. December 2026: 1,034 UVM scoreboard checks; separate RTL corner regression passed 25,205 operations. |
| UART design and verification using UVM | M.E. coursework; later 8-N-1 TX/RX implementation. December 2026 UVM regression: 310 TX, 304 valid RX and one framing-error test; separate RTL corner regression passed 768 RX frames. |
| [UART Rockers group project](https://github.com/UART-Rockers/UART-Design-and-Verification) | Separate collaborative learning project on UART design and verification; not the M.E. coursework repository. |
| [Physical design with OpenLANE](https://github.com/Lakshana3/Advanced-Physical-Design-using-OpenLANE-Sky130) | Custom inverter cell from Magic layout to LEF, integrated into an RTL-to-GDSII flow (VSD workshop) |
| [RTL design in Verilog (SKY130)](https://github.com/Lakshana3/RTL-Design-using-Verilog-with-SKY130-Technology) | Synthesis, GLS and optimisation labs (VSD workshop) |

All three December 2026 UVM regressions passed with 100% of defined functional covergroups (seed 42), not code coverage or exhaustive proof.

## Tools

**Analog:** LTspice · TSMC 180 nm BSIM3 · learning ngspice, Magic, Netgen and SKY130 analog flow
**Scripting:** Python · TCL
**Digital:** Verilog · SystemVerilog/UVM · OpenLane2 · Vivado

