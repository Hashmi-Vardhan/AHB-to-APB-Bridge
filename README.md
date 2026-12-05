# AHB-to-APB Bridge

A 32-bit Verilog implementation of an AMBA AHB-to-APB bridge, developed to explore on-chip bus communication, address decoding, pipelined signals and finite state machine-based peripheral control.

The bridge acts as an AHB-side slave and APB-side master, translating system bus read and write requests into peripheral transactions. This repository contains the original RTL, simulation models and historical design results.

**Tools:** `Verilog HDL` `ModelSim` `Quartus Prime` `Cyclone V`

---

## Contents

- [Architecture](#architecture)
- [Design implementation](#design-implementation)
- [Source files](#source-files)
- [Simulation and verification](#simulation-and-verification)
- [Synthesis results](#synthesis-results)
- [Known limitations and further work](#known-limitations-and-further-work)
- [References](#references)

---

## Architecture

The Advanced Microcontroller Bus Architecture (AMBA) provides a framework for on-chip communication. The original project focuses on connecting the high-performance AHB system bus to the lower-complexity APB peripheral bus; ASB is another bus described in the original AMBA reference material.

![Original AMBA system architecture](https://github.com/Hashmi-Vardhan/AHB-to-APB-Bridge/assets/133083707/ea4d35cf-492e-4e59-9830-be47ba7c7a6f)

The bridge contains an AHB slave interface and an APB controller. The simulation environment supplies an AHB master and an APB peripheral model.

![Original AHB-to-APB bridge interface diagram](https://github.com/Hashmi-Vardhan/AHB-to-APB-Bridge/assets/133083707/dc157751-d470-4681-b238-846ee2940766)

### Interface signals

<details>
<summary>AHB signal reference</summary>

![Original AHB signal reference](https://github.com/Hashmi-Vardhan/AHB-to-APB-Bridge/assets/133083707/192df179-e8df-483f-b5be-70d25092bde1)

</details>

<details>
<summary>APB signal reference</summary>

![Original APB signal reference](https://github.com/Hashmi-Vardhan/AHB-to-APB-Bridge/assets/133083707/f3a91900-65d6-4bfb-86f3-ad34e3f67cba)

</details>

---

## Design implementation

### Design objectives

- Capture address, write data and transfer direction for bus conversion.
- Decode addresses into peripheral select signals.
- Generate APB address, write data, write control and enable signals.
- Return peripheral read data to the AHB interface.
- Exercise single read/write transactions and investigate sequential burst-like stimulus.

### Address decoding

The AHB slave interface contains the following three address ranges. The upper bound of each range is exclusive.

| Address range | Peripheral select |
| :--- | :---: |
| `0x80000000` – `0x83FFFFFF` | `001` |
| `0x84000000` – `0x87FFFFFF` | `010` |
| `0x88000000` – `0x8BFFFFFF` | `100` |
| Outside these ranges | `000` |

The source generates a valid indication when the input ready signal is asserted, the address lies within the decoded region and the transfer type is NONSEQ or SEQ.

### APB controller

The controller uses eight states to sequence read and write operations, including wait and pipelined write states. Its registered outputs include address, write data, peripheral select, enable, write direction and ready indication.

The original controller state diagram and state table are retained below.

<details>
<summary>Controller state diagram</summary>

![Original APB controller state diagram](https://github.com/Hashmi-Vardhan/AHB-to-APB-Bridge/assets/133083707/eae2eaa4-4fe1-442c-8ed1-cf4f300f64de)

</details>

<details>
<summary>Controller state table</summary>

![Original APB controller state table](https://github.com/Hashmi-Vardhan/AHB-to-APB-Bridge/assets/133083707/44ff09f2-2084-467d-a254-526d8dcc6fea)

</details>

---

## Source files

| File | Module | Purpose |
| :--- | :--- | :--- |
| [Bridge_top (2).v](./Bridge_top%20%282%29.v) | `bridge_top` | Top-level bridge integration |
| [AHB_slave_interface (2).v](./AHB_slave_interface%20%282%29.v) | `ahb_slave_interface` | Address decoding, valid generation and signal pipelining |
| [APB_controller (2).v](./APB_controller%20%282%29.v) | `apb_controller` | FSM and APB output generation |
| [AHB_master.v](./AHB_master.v) | `ahb_master` | Simulation stimulus tasks |
| [APB_interface (2).v](./APB_interface%20%282%29.v) | `apb_interface` | Simulation-only peripheral model |
| [top_tb (2).v](./top_tb%20%282%29.v) | `top_tb` | Integrated simulation testbench |

The first three files are intended as synthesizable bridge RTL. The remaining modules are simulation support and are not intended for synthesis. Original filenames are preserved.

---

## Simulation and verification

### Toolchain

| Tool / target | Original configuration |
| :--- | :--- |
| HDL | Verilog |
| Simulator | ModelSim |
| Synthesis | Quartus Prime |
| FPGA family | Cyclone V |
| Device | `5CSXFC6D6F31I7ES` |

### Running the original testbench

From the repository directory, use the ModelSim transcript:

```tcl
vlib work
vlog AHB_master.v {AHB_slave_interface (2).v} {APB_controller (2).v} {APB_interface (2).v} {Bridge_top (2).v} {top_tb (2).v}
vsim work.top_tb
add wave -r sim:/top_tb/*
run -all
```

The testbench includes selectable single read, single write, incrementing four-transfer write and incrementing four-transfer read tasks. The checked-in testbench currently enables the incrementing read task; edit the initial block to select another scenario.

These commands describe the intended simulation flow. Compilation and simulation have not been rerun for this documentation update. See the known limitations below before relying on the results.

### Original simulation results

The following screenshots are retained from the original project. They are historical illustrations, not newly reproduced or self-checking test results.

#### Single write

![Original single write simulation waveform](https://github.com/Hashmi-Vardhan/AHB-to-APB-Bridge/assets/133083707/2e2d96a7-a1db-44ea-9938-7a4f913ff82a)

#### Single read

![Original single read simulation waveform](https://github.com/Hashmi-Vardhan/AHB-to-APB-Bridge/assets/133083707/b1bb7367-965a-4bb7-8c01-5de09d3c87b8)

#### Incrementing four-transfer write stimulus

![Original incrementing four-transfer write waveform](https://github.com/Hashmi-Vardhan/AHB-to-APB-Bridge/assets/133083707/81992a07-de71-4a0c-a9c5-6045ecd914a2)

#### Incrementing four-transfer read stimulus

![Original incrementing four-transfer read waveform](https://github.com/Hashmi-Vardhan/AHB-to-APB-Bridge/assets/133083707/c198413a-b483-4689-83db-f7d5649d859c)

---

## Synthesis results

The original project used Quartus Prime with the Cyclone V target listed above. To attempt synthesis, create a project containing the three bridge RTL files and select `bridge_top` as the top-level entity.

The original RTL schematics are preserved here; synthesis has not been rerun against the currently checked-in sources.

### Bridge top-level schematic

![Original bridge RTL schematic](https://github.com/Hashmi-Vardhan/AHB-to-APB-Bridge/assets/133083707/9bf6fa66-9f8e-4156-a387-68c015448727)

<details>
<summary>AHB slave interface schematic</summary>

![Original AHB slave RTL schematic](https://github.com/Hashmi-Vardhan/AHB-to-APB-Bridge/assets/133083707/e6d0770f-80f0-4c75-b7c7-b5efbbba084b)

</details>

<details>
<summary>APB controller schematic</summary>

![Original APB controller RTL schematic](https://github.com/Hashmi-Vardhan/AHB-to-APB-Bridge/assets/133083707/0680e7bc-dd34-4405-ad53-5fb7839ef58e)

</details>

---

## Known limitations and further work

This is an educational implementation, not a verified AMBA-compliant IP core. Static inspection of the current source identifies the following items for subsequent RTL and verification work:

- Correct inconsistent internal signal names and widths in `bridge_top` (including the address pipeline and peripheral-select connections).
- Drive the currently unassigned `hresp` output and define response behavior.
- Review incomplete combinational assignments and the repeated condition in the controller's `wenable` state.
- Review address, data and select alignment across pipeline stages and ready/stall conditions.
- The original master includes four-transfer stimulus tasks, but does not properly model ready-dependent burst progress; its internal burst and size signals are not exposed to the bridge. Full burst support is not established by the historical waveforms.
- Add a deterministic peripheral memory model, self-checking tests and assertions; evaluate wait-state and error handling and extend arbitration support if required.

No RTL has been changed as part of this README update. No new performance, coverage or protocol-compliance claims are made.

---

## References

- [AMBA Modules — Chapter 4](https://github.com/Hashmi-Vardhan/AHB-to-APB-Bridge/files/11969495/AMBA.Modules.pdf)
- [AMBA Specifications — Chapters 1, 2, 3 and 5](https://github.com/Hashmi-Vardhan/AHB-to-APB-Bridge/files/11969498/AMBA.Specifications.pdf)

Original reference documents and diagrams are retained from the previous README.

---

[Back to top](#ahb-to-apb-bridge)
