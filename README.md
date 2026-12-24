# Lakshana Ramalingam

M.E. VLSI Design (2025) | Chennai, India

My main interest is analog IC design. I work through circuit biasing and small-signal calculations, then compare them with LTspice simulations. During my M.E., I also worked on RTL design, FPGA and ASIC implementation, and SystemVerilog/UVM verification. I am open to entry-level analog, mixed-signal, digital design, verification and physical design roles.

[Portfolio](https://lakshana3.github.io/) · [Resume](https://lakshana3.github.io/Lakshana_Ramalingam_Public_VLSI_CV.pdf) · [LinkedIn](https://linkedin.com/in/rlakshana)

## Analog and mixed-signal work

- **Common-source amplifier design (2026):** compared resistive, diode-connected PMOS and current-mirror loads using Level 1 and TSMC 180 nm BSIM3 models. For the Level 1 resistive stage, my refined hand calculation gave a 6.965 MHz cutoff, compared with 6.966 MHz in LTspice. Also studied MOSFET characterization, CMOS inverter behaviour and on-chip resistors.
- **Bandgap reference — SKY130:** VSD workshop study of PTAT/CTAT, biasing and startup. Original schematic, simulation sweeps and layout are pending to be uploaded.
- [Direct-conversion RF transceiver specification](https://github.com/Lakshana3/vsdRFtxRx): system-level receiver noise and gain budget from my 2021 VSD internship.

## RTL, FPGA and verification

- [Sparse CNN accelerator — M.E. final-year project (2025)](https://github.com/Lakshana3/Sparse-CNN-Accelerator): sparsity-aware Radix-4 Booth MAC RTL, Icarus Verilog testbench and representative single-block OpenLane2/SKY130 physical implementation.
- [FPGA CNN accelerator (2025)](https://github.com/Lakshana3/VLSI-RTL-UVM-Portfolio/tree/main/FPGA-CNN-Accelerator): iterated Booth encoder, activation selector and pipelined MAC RTL in Vivado, with a 10 ns target constraint; 33,024 comparisons passed in the corrected RTL reference regression. Updated Vivado implementation metrics remain pending.
- [APB](https://github.com/Lakshana3/VLSI-RTL-UVM-Portfolio/tree/main/APB-UVM-Verification), [FIFO](https://github.com/Lakshana3/VLSI-RTL-UVM-Portfolio/tree/main/FIFO-Design-and-UVM-Verification) and [UART](https://github.com/Lakshana3/VLSI-RTL-UVM-Portfolio/tree/main/UART-Design-and-UVM-Verification) (2024 M.E. second-semester UVM coursework): APB4 register-bank verification (wait states, byte strobes and error responses), parameterized synchronous FIFO verification (ordering and boundary cases), and independent 8-N-1 UART TX/RX verification (timing and framing-error recovery). Revalidation regressions achieved 100% of defined functional coverage bins with zero UVM errors or fatals.
- [RISC-V MYTH workshop](https://github.com/Lakshana3/RISC-V-MYTH-Workshop-Portfolio): TL-Verilog calculator and pipelined RISC-V coursework.

## Other engineering projects

- [Tcl VLSI automation](https://github.com/Lakshana3/tcl-scripting-vlsi-automation) — CSV-driven Yosys and OpenTimer inputs.
- [OpenLANE physical design](https://github.com/Lakshana3/Advanced-Physical-Design-using-OpenLANE-Sky130) — VSD workshop (16–20 October 2020); custom inverter layout and RTL-to-GDSII flow.
- [Verilog and SKY130](https://github.com/Lakshana3/RTL-Design-using-Verilog-with-SKY130-Technology) — synthesis and gate-level simulation labs.
- [Semiconductor packaging](https://github.com/Lakshana3/Semiconductor_Packaging) — ANSYS Icepak flip-chip BGA thermal study.
- [UART Rockers](https://github.com/UART-Rockers/UART-Design-and-Verification) — separate group learning project.

**Tools:** LTspice, Verilog, SystemVerilog/UVM, Vivado, OpenLane2, Yosys, Tcl, Python. Currently developing ngspice, SKY130 analog layout and variation analysis skills.
