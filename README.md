# stZ80 MKII

**A physical Z80 and a programmable chipset on a Mini-ITX motherboard.**

The Zilog Z80 executes software directly from parallel flash and SRAM. An Intel Cyclone IV FPGA controls the CPU clock, maps memory, generates video and handles peripheral I/O. Changing the FPGA configuration lets developers explore different systems on the same board.

The Amstrad CPC 464 and 6128 are the first targets. The board includes hardware for CPC Plus development and exposes the Z80 bus to original and community-built CPC peripherals. A ZX Spectrum configuration is another possible direction.

## The Platform

| Resource | What developers can use |
|---|---|
| CPU and memory | Physical Z80, 512 KiB SRAM and 512 KiB parallel flash mapped in 16 KiB pages |
| Optional shadow memory | 128 KiB SPI SRAM accessible to the FPGA |
| Video and audio | RGB332 VGA output, YM2149F sound generator and LM386 speaker amplifier |
| Storage and input | CompactFlash, PS/2 keyboard and joystick |
| Expansion | 50-pin CPC expansion bus on J4, I²C on J10 and USB serial via FT232RL |

## Hardware

The stZ80 MKII hardware is the foundation of the project.

This repository provides the manufacturing files and technical documentation required to understand and reproduce the published board revision, subject to the accompanying hardware license. Anyone may fabricate and assemble the unchanged board from the released files without a hardware license fee; PCB fabrication and component costs still apply.

The hardware design is proprietary and fixed: the release files may not be used to modify the board design.

See [`hardware/`](hardware/) for available documentation and manufacturing files.

### System Architecture

![Z80, parallel memory and J4 on the 5 V bus, with the Cyclone IV, CompactFlash and optional SPI SRAM on the 3.3 V side](assets/Monochrome%20FPGA%20System%20Architecture%20Diagram.png)

### Optional SPI shadow SRAM

The FPGA can observe Z80 writes, but it cannot independently address the main SRAM. The optional 23LC1024 at U11 gives it 128 KiB of separate storage. FPGA logic can mirror selected writes there and read them back later without taking the Z80 bus. The FPGA must maintain that copy and alternate SPI transfers with CompactFlash access because the two interfaces share signals.

**The hardware is ready for CPC Plus development.** One planned use of shadow SRAM is to fetch sound DMA commands for the YM2149F. Shadowing, DMA timing and CPC Plus graphics still require FPGA implementation and validation. See the [BOM](hardware/bom/) for builds with and without SPI SRAM.

### System Connections

This overview shows how power, controls, storage, and external devices connect to the stZ80 MKII.
<p align="center">
  <img src="assets/stZ80%20MKII%20System%20Block%20Diagram.png" alt="stZ80 MKII system block diagram showing power, controls, and peripheral connections" width="50%">
</p>

### J4 expansion bus

J4 exposes the 5 V Z80 address, data and control buses on a 2 × 25 header designed for compatibility with the CPC expansion interface. RAMDIS and ROMDIS let external memory replace internal memory for selected accesses. The FPGA can monitor RAMDIS and the Z80 bus acknowledgement. J4 also provides /RAMRD, interrupt and reset signals.

Use a correctly wired ribbon cable and an adapter or backplane that matches the peripheral. Check pin orientation, logic levels and current requirements before applying power. J4 omits CURSOR and LPEN. FPGA logic must release the data bus when an external device responds.

**Candidates for hardware testing** include the following original and community designs. Individual compatibility is unverified.

| Function | Examples |
|---|---|
| Backplanes | Mother X4 (MX4), Revaldinho backplanes |
| Memory | DK’tronics CPC6128 RAM expansions, Revaldinho 512 KiB and 1 MiB cards, SixROM, X-MEM |
| Storage and I/O | X-MASS, M4 Board, Albireo, SYMBiFACE II and III |
| Floppy interface | Amstrad DDI-1 or a µPD765-based CPC controller with a physical drive or Gotek emulator |
| Sound and speech | Amdrum, LambdaSpeak |

External floppy controllers and SYMBiFACE II need particular attention to overlapping I/O ports. An FPGA configuration for those cards must disable conflicting onboard responses.

### Motherboard reference

Use the [electrical schematic](hardware/documentation/schematics/Schematic_stZ80mkII.pdf) and [assembly notes](hardware/bom/README.md) when building the board. See the [illustrated motherboard overview](assets/Monochrome%20Mainboard%20Layout%20Schematic.png) for component locations.


## FPGA Project

The FPGA implementation provides the programmable logic that supports the platform and its Amstrad CPC compatibility.

The FPGA project will be published separately within this repository.

Once released, the FPGA source will be open for inspection, modification and community contributions, provided that implementations remain compatible with the stZ80 MKII hardware platform and comply with the FPGA project's license.

See the [project roadmap](roadmap.md) for planned work.

## Project Structure

- `hardware/` — Board documentation, manufacturing files and hardware licensing.
- `fpga/` — FPGA implementation and related documentation (coming later).
- `assets/` — Project images and visual resources.

## Project Status

CPC BASIC, video, sound, keyboard input and several games have been reported working. Testing continues on the hardware, expansion devices and timing-sensitive software. The FPGA implementation will be published separately.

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
