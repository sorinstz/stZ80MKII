# stZ80 MKII — Development Roadmap

This document outlines planned features, improvements and future development directions for the stZ80 MKII platform.

The roadmap is indicative and subject to change as development progresses.

## Planned Features

### FPGA / System

- [ ] **CF Card Bootloader / Flasher**
  - Detect a predefined FPGA button combination during startup.
  - Load and execute a Z80 bootloader from FPGA internal RAM.
  - Initialize the CompactFlash interface.
  - Load firmware images from the CF card.
  - Flash supported firmware to the appropriate memory device.
  - Provide error handling and recovery mechanisms.

### Future Possibilities

- [ ] ZX Spectrum compatibility.
- [ ] Additional FPGA-based hardware extensions.
- [ ] Hardware-assisted arithmetic operations.

## Development Status

Features are listed as development intentions, not commitments or release targets.

Implementation details may change as the platform evolves.
