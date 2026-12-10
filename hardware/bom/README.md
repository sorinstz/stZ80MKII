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

### U2 Flash memory (v1.1)

For a socketed U2 build, source the `SST39SF040` in PLCC-32 as listed in the main BOM. The original `SST39SF040-70-4C-PHE` in DIP-32 can plug directly into the motherboard socket if you find old stock. The motherboard U2 footprint uses 0.600-inch (15.24 mm) DIP-32 row spacing.

For the PLCC-32 Flash, choose one of these adapter options:

- Buy the assembled Aries `32-653000-10` PLCC-32 to DIP-32 adapter (DigiKey `A721-ND`) or similar. It includes a PLCC socket.
- For a bare PCB fabricated by JLCPCB, one suggested design is the PLCC-32-to-DIP-32 adapter in [Adapter boards for PLCC sockets](https://github.com/lowvoltage/Adapter-PLCC-to-DIP). Dimitar Kovachev designed the KiCad schematic and PCB layout. Fit the Adam Tech `PLCC-32-AT` through-hole socket (Mouser `737-PLCC-32-AT`) and DIP-32 pins. Use an adapter layout that matches the exact through-hole socket footprint.

Both options are listed in [sockets.csv](sockets.csv). Verify that the adapter preserves all SST39SF040 pin assignments, including `A18` on pin 1, before plugging it into U2.

### CompactFlash adapter (v1.1)

The 40-pin CF-to-IDE adapter listed in [aliexpress.csv](aliexpress.csv) requires a power connection for the CF card. The v1.1 motherboard routes `VCC` to **P1 pin 20**. The adapter has a plastic key plug at that position.

- To power the adapter through P1, remove the plug, fit a compatible female contact at position 20 and wire it to the adapter's CF supply net.
- Alternatively, leave the key plug in place and bring motherboard `VCC` to the adapter's CF supply input using a separate wire. Use a common ground.
- Before inserting a card, verify pin numbering, supply voltage and polarity, continuity from the selected supply point to CF VCC, and isolation from ground. If the adapter has a separate power input, use one supply path.

### Cyclone 10 LP module option (v1.1)

The v1.1 motherboard can accommodate the Cyclone 10 LP `10CL010` module variant. The module header contact labeled `IO30` is tied to ground on this variant. On the v1.1 motherboard, that contact mates with `H2.5` (`LDOE`), which drives the active-low output enable of `U5`, the SN74LVC245AN on the 3.3 V peripheral data bus. Grounding `LDOE` keeps U5 enabled continuously.

To use this module, retarget and recompile the Quartus project for the fitted `10CL010` device. Use the module's pin mapping and omit an FPGA output assignment for `LDOE`, since the module grounds that contact. The project maintainer has not compiled a Cyclone 10 LP build.

### FPGA development board UART (v1.1)

On the FPGA development board, the onboard FTDI bridge is connected through two resistors to FPGA I/O also exposed on the module header. The stZ80 MKII uses those header pins for Z80 address lines `FA0` and `FA1`. Remove the two resistors in the module's `UART_RX` and `UART_TX` paths to disconnect the onboard FTDI bridge from these address lines. Identify the resistors by tracing the connections on the actual module revision before removing them. The motherboard FT232RL uses the separate `RDIN` and `TDOUT` nets.

---

Part of the [stZ80 MKII project](https://github.com/sorinstz/stZ80MKII).
