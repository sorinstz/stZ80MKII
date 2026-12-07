# ROM / Flasher from CF card

**Component:** FPGA / Z80  
**Status:** Proposed  
**Priority:** TBD

## 0. Scope
  No need for external flash chip programmer. 

## 1. Overview

Implement a recovery and firmware flashing mechanism using the existing CompactFlash interface.

The bootloader will be stored in the FPGA's internal RAM and executed by the real Z80 CPU during system startup.

## 2. Activation

A predefined combination of FPGA buttons must be pressed during power-on or system reset to activate the flasher.

If the combination is not detected, the system follows its normal startup sequence.

## 3. Bootloader Execution

1. FPGA detects the activation combination.
2. FPGA initializes the required bootloader execution environment.
3. Z80 CPU executes the bootloader from FPGA internal RAM.
4. Bootloader initializes the CompactFlash interface.

## 4. Firmware Selection

The bootloader accesses the CF card and searches for supported firmware images.

The selection mechanism and file format are to be defined.

## 5. Flashing Procedure

The bootloader loads the selected image and programs the target flash memory.

The implementation must include appropriate erase, programming and verification procedures.

## 6. Error Handling and Recovery

- CF card not detected.
- Invalid or unsupported firmware image.
- Flash programming failure.
- Interrupted flashing operation.

The system must provide a recovery path that does not depend on the firmware being updated.

## 7. Open Technical Questions

- How will the FPGA provide the bootloader to the Z80?
- How will memory and bus ownership be handled?
- What is the maximum bootloader size?
- Which flash devices will be supported?
- How will firmware images be identified and validated?
- How will interrupted updates be recovered?

## 8. Acceptance Criteria

- [ ] Bootloader activation through FPGA buttons.
- [ ] Successful execution from FPGA internal RAM.
- [ ] CF card initialization.
- [ ] Firmware image detection and loading.
- [ ] Flash programming and verification.
- [ ] Normal startup remains unaffected.
- [ ] Recovery mechanism tested.
