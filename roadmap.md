# stZ80 MKII — Development Roadmap

This document outlines planned features, improvements and future development directions for the stZ80 MKII platform.

The roadmap is indicative and subject to change as development progresses.

## Planned Features

- [ ] **ROM Flasher from CF Card**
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

## Community Contributions

Contributions are welcome!

You are encouraged to work on any of the planned features, propose improvements, or introduce entirely new ideas and functionality.

The roadmap is not a fixed specification or a limitation on what can be developed. New features, alternative implementations and creative extensions are welcome, provided they remain compatible with the stZ80 MKII hardware platform.

If you have an idea or would like to contribute:
- Open an issue to discuss a feature or proposal.
- Share your implementation ideas and technical suggestions.
- Submit pull requests for improvements and new functionality.

For larger features, discussing the proposed approach before implementation is recommended to ensure compatibility and consistency across the platform.

## Development Notes

- Roadmap items represent intentions, not commitments or release deadlines.
- Implementation priorities may change.
- Individual features may have dedicated technical specifications in the roadmap directory.
- The FPGA implementation is intended to be open for community contributions under its own license.

The goal is to build an extensible Z80-based platform together, with Amstrad CPC compatibility as its primary focus and room for much more.


