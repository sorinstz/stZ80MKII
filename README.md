# stZ80 MKII

**A real Z80, Amstrad CPC compatibility, and room for the ZX Spectrum and beyond.**

stZ80 MKII is an FPGA-based retrocomputing platform built around a real Zilog Z80 CPU.

Its primary goal is to recreate the hardware environment required for Amstrad CPC compatibility, combining original processor hardware with FPGA-based logic and peripherals.

Rather than being a complete software emulation, stZ80 MKII takes a hardware-oriented approach: a real Z80 CPU, dedicated memory and I/O interfaces, and an FPGA providing the supporting hardware architecture.

## The Platform

The platform is designed around three main principles:

- **Real hardware:** A physical Z80 processor at the heart of the system.
- **Amstrad CPC compatibility:** The primary target, recreating the essential hardware environment of the original machine.
- **Expandability:** An FPGA-based architecture that leaves room for additional hardware capabilities, including ZX Spectrum compatibility and future extensions.

## Hardware

The stZ80 MKII hardware is the foundation of the project.

This repository provides the manufacturing files and technical documentation required to understand and reproduce the published board revision, subject to the accompanying hardware license. Anyone may fabricate and assemble the unchanged board from the released files without a hardware license fee; PCB fabrication and component costs still apply.

The hardware design is proprietary and fixed: the release files may not be used to modify the board design.

See [`hardware/`](hardware/) for available documentation and manufacturing files.

### Board Photos

| Board top side | Board bottom side |
|:---:|:---:|
| *Photo placeholder — replace with a top-side board image* | *Photo placeholder — replace with a bottom-side board image* |

### System Connections

This overview shows how power, controls, storage, and external devices connect to the stZ80 MKII.
<p align="center">
  <img src="assets/stZ80%20MKII%20System%20Block%20Diagram.png" alt="stZ80 MKII system block diagram showing power, controls, and peripheral connections" width="50%">
</p>

The motherboard exposes the 50-pin CPC-style expansion bus on J4 and I²C signals on a separate header, J10.

### System Architecture

The diagram below provides a functional overview of the stZ80 MKII hardware architecture, including the processor, FPGA, memory, peripherals, audio and power connections. It is a block diagram, not an electrical schematic.

![Monochrome FPGA system architecture diagram](assets/Monochrome%20FPGA%20System%20Architecture%20Diagram.png)

### v1.1 Motherboard Overview

![Monochrome top-view layout of the stZ80 MKII v1.1 motherboard with component and connector labels](assets/Monochrome%20Mainboard%20Layout%20Schematic.png)

### Cyclone IV FPGA Module Layout

![Monochrome layout of the Cyclone IV FPGA module and its components](assets/Monochrome%20FPGA%20Module%20Layout%20and%20Components.png)

## FPGA Project

The FPGA implementation provides the programmable logic that supports the platform and its Amstrad CPC compatibility.

The FPGA project will be published separately within this repository.

Once released, the FPGA source will be open for inspection, modification and community contributions, provided that implementations remain compatible with the stZ80 MKII hardware platform and comply with the FPGA project's license.

See [`fpga/`](fpga/) for project information.

## Project Structure

- `hardware/` — Board documentation, manufacturing files and hardware licensing.
- `fpga/` — FPGA implementation and related documentation (coming later).
- `assets/` — Project images and visual resources.

## Project Status

The hardware platform is the current focus of development.

The FPGA implementation and Amstrad CPC compatibility work will be progressively published as the project develops.

## Community Contributions

Contributions are welcome!

You are encouraged to work on any of the planned features, propose improvements, or introduce entirely new ideas and functionality.

The roadmap is not a fixed specification or a limitation on what can be developed. New features, alternative implementations and creative extensions are welcome, provided they remain compatible with the stZ80 MKII hardware platform.

If you have an idea or would like to contribute:
- Open an issue to discuss a feature or proposal.
- Share your implementation ideas and technical suggestions.
- Submit pull requests for improvements and new functionality.

The goal is to build an extensible Z80-based platform together, with Amstrad CPC compatibility as its primary focus and room for much more.

## License

The hardware design is proprietary and distributed under its own license. The license permits building unchanged boards without a hardware license fee; builders pay for fabrication and components.

The FPGA implementation will have a separate open-source license when published.

See the respective project directories for applicable licensing terms.
