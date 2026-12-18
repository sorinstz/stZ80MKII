# stZ80 MKII v1.2 Bill of Materials

- [Main BOM](BOM_stZ80mkII.csv) lists distributor parts for one fully populated v1.2 motherboard, including the optional SPI SRAM circuit.
- [Additional parts](aliexpress.csv) covers U1, U6, U7, the FPGA module and accessories. Both parts lists use tab separators.
- [Sockets and adapters](sockets.csv) lists optional sockets and U2 adapter choices. This file uses commas.

## Component Sourcing

Components can be sourced from major electronic component distributors such as Mouser, DigiKey, Farnell or TME.

Equivalent components may be used where their electrical characteristics, package, pinout and timing specifications are compatible with the original design.

## v1.2 assembly options

Check the revision marked on your PCB before ordering. The following quantities apply to v1.2 only.

| Parts | With SPI SRAM | Without SPI SRAM |
|---|---:|---:|
| U11, U12 | 1 each | Omit both |
| 10 kΩ resistors | 9 | 7, omit R50 and R59 |
| 100 nF capacitors | 22 | 20, omit C6 and C10 |
| DIP-8 sockets if socketing all DIP ICs | 2 | 1 for U10 |

Fit U13 and C18 in both configurations for the expansion connector's `/RAMRD` output. The SPI SRAM shares signals with CompactFlash and requires FPGA support for alternate access.

Fit R62 in both configurations. Leave LK1 open for a pulled-up `/EXP` line or bridge it with solder to ground `/EXP` for the standard CPC6128 ROM 7 indication. LK1 and the TP9 ground test point require no purchased parts.

## Assembly Notes

- Verify component orientation and polarity before soldering.
- Pay particular attention to voltage ratings and logic-level compatibility.
- Consult the corresponding schematics and hardware documentation during assembly.

### Connector and CPU checks

- U4 uses the previously sourced Adam Tech `DE09-PL-24` in this list. The design specifies `LD09P33E4GV00LF`. Check the mounting holes, pin layout and case clearance before ordering the substitute.
- R60 (3.3 kΩ) and R61 (6.2 kΩ) form the `/BUSACK` divider. The listed parts have 5% tolerance. The divider does not guarantee a valid FPGA HIGH for an NMOS Z80 at its minimum specified output voltage.
- Use a v1.2-compatible FPGA configuration. H1.45 carries FRAMDIS, H1.46 carries /FBUSACK, H2.5 carries LDIR and H2.6 carries LDOE. The last two signals exchanged positions relative to v1.1.

### U2 Flash memory

For a socketed U2 build, source the `SST39SF040` in PLCC-32 as listed in the main BOM. The original `SST39SF040-70-4C-PHE` in DIP-32 can plug directly into the motherboard socket if you find old stock. The motherboard U2 footprint uses 0.600-inch (15.24 mm) DIP-32 row spacing.

For the PLCC-32 Flash, choose one of these adapter options:

- Buy the assembled Aries `32-653000-10` PLCC-32 to DIP-32 adapter (DigiKey `A721-ND`) or similar. It includes a PLCC socket.
- For a bare PCB fabricated by JLCPCB, one suggested design is the PLCC-32-to-DIP-32 adapter in [Adapter boards for PLCC sockets](https://github.com/lowvoltage/Adapter-PLCC-to-DIP). Dimitar Kovachev designed the KiCad schematic and PCB layout. Fit the Adam Tech `PLCC-32-AT` through-hole socket (Mouser `737-PLCC-32-AT`) and DIP-32 pins. Use an adapter layout that matches the exact through-hole socket footprint.

Both options are listed in [sockets.csv](sockets.csv). Verify that the adapter preserves all SST39SF040 pin assignments, including `A18` on pin 1, before plugging it into U2.

### CompactFlash adapter

The 40-pin CF-to-IDE adapter listed in [aliexpress.csv](aliexpress.csv) requires a power connection for the CF card. The v1.2 motherboard routes **3.3 V to P1 pin 20**. The adapter has a plastic key plug at that position.

- To power the adapter through P1, remove the plug, fit a compatible female contact at position 20 and wire it to the adapter's CF supply net.
- Alternatively, leave the key plug in place and bring motherboard `VCC` to the adapter's CF supply input using a separate wire. Use a common ground.
- Before inserting a card, verify pin numbering, supply voltage and polarity, continuity from the selected supply point to CF VCC, and isolation from ground. If the adapter has a separate power input, use one supply path.

### Cyclone 10 LP module compatibility

Do not install the Cyclone 10 LP `10CL010` module as a drop-in replacement for the Cyclone IV `EP4CE10` module. The compared `10CL010` module grounds H2.5, H2.28 and H1.35. On v1.2 these carry `LDIR` (U5 direction), `FD4` (Z80 data bit 4 through U14) and `FIOWR` (CompactFlash write strobe), respectively.

Using this module would require hardware changes for the grounded contacts, updated pin assignments, and a Quartus build targeting the `10CL010`.

### FPGA development board UART

On the FPGA development board, the onboard FTDI bridge is connected through two resistors to FPGA I/O also exposed on the module header. The stZ80 MKII uses those header pins for Z80 address lines `FA0` and `FA1`. Remove the two resistors in the module's `UART_RX` and `UART_TX` paths to disconnect the onboard FTDI bridge from these address lines. Identify the resistors by tracing the connections on the actual module revision before removing them. The motherboard FT232RL uses the separate `RDIN` and `TDOUT` nets.

---

Part of the [stZ80 MKII project](https://github.com/sorinstz/stZ80MKII).
