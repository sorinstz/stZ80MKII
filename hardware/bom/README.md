# Bill of Materials (BOM)

This directory contains the Bill of Materials (BOM) for the **stZ80 MKII** retrocomputer.

The provided files list the electronic components required to assemble the hardware, including component values, quantities, reference designators, footprints and manufacturer part numbers, where applicable.

## Component Sourcing

Components can be sourced from major electronic component distributors such as Mouser, DigiKey, Farnell or TME.

Equivalent components may be used where their electrical characteristics, package, pinout and timing specifications are compatible with the original design.

## Hardware Revision

Always ensure that the selected BOM matches the corresponding PCB hardware revision before ordering components or starting assembly.

## Assembly Notes

- Verify component orientation and polarity before soldering.
- Pay particular attention to voltage ratings and logic-level compatibility.
- Consult the corresponding schematics and hardware documentation during assembly.

### CompactFlash adapter (v1.1)

The 40-pin CF-to-IDE adapter listed in [aliexpress.csv](aliexpress.csv) requires a power connection for the CF card. The v1.1 motherboard routes `VCC` to **P1 pin 20**. The adapter has a plastic key plug at that position.

- To power the adapter through P1, remove the plug, fit a compatible female contact at position 20 and wire it to the adapter's CF supply net.
- Alternatively, leave the key plug in place and bring motherboard `VCC` to the adapter's CF supply input using a separate wire. Use a common ground.
- Before inserting a card, verify pin numbering, supply voltage and polarity, continuity from the selected supply point to CF VCC, and isolation from ground. If the adapter has a separate power input, use one supply path.

### FPGA development board UART (v1.1)

Remove the two resistors in the FPGA development board's onboard UART paths, `UART_RX` and `UART_TX`, to isolate that interface when using the motherboard's FT232RL module. Identify the resistors by signal on the actual module revision before removing them. The motherboard serial nets are `RDIN` and `TDOUT`.

---

Part of the [stZ80 MKII project](https://github.com/sorinstz/stZ80MKII).
