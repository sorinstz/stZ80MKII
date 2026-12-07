# FPGA-Based ROM Flasher

**Component:** FPGA / Z80 / ROM  
**Status:** Proposed  
**Priority:** TBD

## 1. Overview

Implement a standalone ROM flashing mechanism using the FPGA's internal Block RAM (BRAM) and the real Z80 CPU.

The FPGA BRAM will contain both a minimal Z80 bootloader and the ROM images to be programmed into the physical ROM device.

No CompactFlash card or external storage device is required.

The bootloader will execute directly on the Z80 during the flashing process, using the FPGA-provided BRAM as its ROM source and the physical ROM device as the programming target.

## 2. FPGA BRAM Organization

The FPGA will provide 32 KB of BRAM, organized as follows:

| Z80 Address | Size | Content |
|---|---:|---|
| `0000h–1FFFh` | 8 KB | Minimal Z80 bootloader |
| `2000h–5FFFh` | 16 KB | ROM image source window |
| Remaining BRAM | 8 KB | Reserved / implementation-dependent |

The 16 KB source window will expose one ROM image at a time.

The FPGA will initially provide the CPC OS image through this window. After the first image has been programmed, the FPGA will switch the window to expose the BASIC image.

## 3. Activation and Bootloader Execution

A predefined combination of FPGA buttons must be detected during system startup or reset.

When the combination is detected:

1. The FPGA selects the ROM flasher operating mode.
2. The FPGA maps its internal BRAM into the Z80 address space.
3. The bootloader is exposed at `0000h`.
4. The CPC OS image is exposed at `2000h–5FFFh`.
5. The Z80 executes the bootloader.

If the activation combination is not detected, the system follows its normal startup sequence.

## 4. ROM Programming Procedure

The ROM programming process is performed by the Z80 bootloader, using the FPGA BRAM as the source of the ROM data.

### Stage 1 – CPC OS

1. The bootloader reads the first 16 KB image from the FPGA BRAM window at `2000h–5FFFh`.
2. The FPGA provides access to the physical ROM programming interface.
3. The bootloader copies the image into the physical ROM device.
4. The programmed data is verified.

### Stage 2 – BASIC

1. After successful programming of the first image, the FPGA switches the BRAM source window to expose the BASIC image.
2. The Z80 bootloader reads the second 16 KB image from the same `2000h–5FFFh` address window.
3. The bootloader copies the image into the appropriate physical ROM address range.
4. The programmed data is verified.

### Stage 3 – Completion

After both images have been successfully programmed:

1. The FPGA exits ROM flasher mode.
2. The system restores its normal memory and ROM mapping.
3. The system can be restarted using the newly programmed ROM contents.

## 5. Hardware and FPGA Requirements

- 32 KB of FPGA internal BRAM for the bootloader and ROM images.
- A dedicated 16 KB BRAM source window in the Z80 address space.
- FPGA-controlled switching between the CPC OS and BASIC images.
- FPGA-controlled access to the physical ROM programming interface.
- Appropriate Z80 bus and memory mapping control.
- Support for the physical ROM device's erase and programming requirements.

## 6. Error Handling and Recovery

The implementation should account for:

- Invalid or missing ROM image data.
- ROM erase or programming failure.
- Data verification failure.
- Interrupted programming operations.
- Failure to complete either programming stage.

The bootloader should provide a clear indication of programming status and errors.

The original bootloader in FPGA BRAM must remain available independently of the physical ROM contents.

## 7. Open Technical Questions

- Exact physical ROM programming interface and control signals.
- FPGA control of the physical ROM address and data lines.
- Required ROM erase/programming algorithms and timings.
- Exact destination offsets for CPC OS and BASIC.
- BRAM initialization and ROM image generation workflow.
- Data verification strategy.
- User feedback during programming.
- Recovery behavior after power loss.

## 8. Acceptance Criteria

- [ ] Activation through the predefined FPGA button combination.
- [ ] Successful execution of the bootloader by the real Z80.
- [ ] CPC OS image exposed through the 16 KB BRAM window.
- [ ] Successful programming and verification of the CPC OS.
- [ ] BASIC image exposed through the same BRAM window.
- [ ] Successful programming and verification of BASIC.
- [ ] Correct restoration of normal system memory and ROM mapping.
- [ ] Normal startup unaffected when the flasher is not activated.
- [ ] Recovery mechanism tested.

## 9. Design Principle

The ROM flasher is a standalone FPGA-based facility.

All required bootloader code and ROM images are stored in FPGA internal BRAM. No CompactFlash card or external storage is required.

The real Z80 executes the programming software, while the FPGA provides the ROM images and controls the hardware interface required to program the physical ROM device.
