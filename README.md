# Knox Key

<p align="center">
  <img alt="Knox Key" src="design-images/logo.png" width="460">
</p>

got inspired after doing a talk on security keys and decided to build my own open-source USB-C FIDO2 key instead of just buying a YubiKey

## what is this thing

its a tiny 2-layer USB-C security key built around an STM32L433 and an ATECC608B secure element. started out as an STM32F072 board (originally called kryptonite) before i swapped it over to the L433.

plug it into USB-C, tap the tactile button when a site asks for user presence, and the RGB LED tells you whats going on (green for ok, red for error, blue/yellow while waiting for a tap).

![front render](design-images/PCB/3D/front.png)

![back render](design-images/PCB/3D/back.png)

## pcb layout

![pcb front](design-images/PCB/Top.png)

![pcb back](design-images/PCB/Bottom.png)

## schematic

![schematic](design-images/Schematic/Schematic.png)

## specs

- STM32L433CBTx (LQFP-48) with an 8 MHz crystal and internal USB PHY
- ATECC608B secure element over I2C (PB6/PB7) for hardware TRNG
- USB Type-C running USB 2.0 full speed with USBLC6-2SC6 ESD protection
- MCP1700 3.3V LDO powered from USB VBUS
- RGB status LED (ASMB-MTB1-0A3A2)
- tactile push button for user presence (single, double, and long press)
- 1x5 2.54mm SWD header for flashing and debugging
- 2-layer PCB, ~27 x 17mm
- designed in KiCad (files in `kicad/`)

## case

theres a 2-piece 3D printable shell in the `case/` folder:

- `case/knox_key_tray.stl` - bottom tray
- `case/knox_key_lid.stl` - top lid

## firmware

the firmware is in `firmware/knoxkey/` and implements a FIDO2 / CTAP2 authenticator. it pulls random numbers from the ATECC608B over I2C, wraps credentials with software AES, and checks the hardware button for user presence.

to build for the STM32L433:
```bash
cd firmware/knoxkey
cmake -B build/stm32l433-release -S . --preset default -DBUILD_TARGET=stm32l433
cmake --build build/stm32l433-release -j 8
```

binaries (`.elf`, `.hex`, `.bin`) end up in `build/stm32l433-release/targets/stm32l433/`. flash over the SWD header with an ST-Link or via USB DFU.

## BOM

machine-readable versions are in [`BOM.csv`](BOM.csv) and [`BOM.md`](BOM.md), and if youre hand soldering theres an interactive BOM at [`bom/ibom.html`](bom/ibom.html).

| Ref | Qty | Value | Package | Description | LCSC |
|-----|-----|-------|---------|-------------|------|
| C1, C11, C12 | 3 | 10u | 0603 | Bulk/decoupling capacitor | [C466781](https://www.lcsc.com/product-detail/C466781.html) |
| C10, C2, C3, C4, C5, C6, C7 | 7 | 100n | 0402 | Decoupling capacitor | [C6119799](https://www.lcsc.com/product-detail/C6119799.html) |
| C8, C9 | 2 | 33p | 0402 | Crystal load capacitor | [C696910](https://www.lcsc.com/product-detail/C696910.html) |
| D1 | 1 | ASMB-MTB1-0A3A2 | LED_Avago_PLCC4_3.2x2.8mm_CW | RGB status LED | - |
| J3 | 1 | Conn_01x05 | PinHeader_1x05_P2.54mm_Vertical | SWD debug header | - |
| P1 | 1 | USB_C_Plug_USB2.0 | TYPE-C-31-G-01 | USB Type-C receptacle | [C530605](https://www.lcsc.com/product-detail/C530605.html) |
| R1, R5 | 2 | 10k | 0402 | Pull-up resistor | [C60490](https://www.lcsc.com/product-detail/C60490.html) |
| R2, R3, R4 | 3 | 4k7 | 0402 | USB CC pull-down / series resistor | [C25940](https://www.lcsc.com/product-detail/C25940.html) |
| R6 | 1 | R* | 0402 | RGB LED red current-limiting resistor | - |
| R7 | 1 | G* | 0402 | RGB LED green current-limiting resistor | - |
| R8 | 1 | B* | 0402 | RGB LED blue current-limiting resistor | - |
| SW1 | 1 | SW_Push | SW_Push_1P1T_XKB_TS-1187A | User presence tactile button | [C318884](https://www.lcsc.com/product-detail/C318884.html) |
| U2 | 1 | ATECC608B-MAHDA | DFN-8-1EP_3x2mm_P0.5mm_EP1.3x1.5mm | Cryptographic secure element | [C1518773](https://www.lcsc.com/product-detail/C1518773.html) |
| U3 | 1 | MCP1700x-330xxTT | SOT-23 | 3.3V LDO regulator | [C39051](https://www.lcsc.com/product-detail/C39051.html) |
| U4 | 1 | USBLC6-2SC6 | SOT-23-6 | USB D+/D- ESD protection | [C7519](https://www.lcsc.com/product-detail/C7519.html) |
| U6 | 1 | STM32L433CBTx | LQFP-48_7x7mm_P0.5mm | Main microcontroller | - |
| Y1 | 1 | 8MHz | Crystal_SMD_3225-4Pin_3.2x2.5mm | Crystal oscillator | [C720915](https://www.lcsc.com/product-detail/C720915.html) |

**total: 29 parts (17 unique)**

\* R6, R7, and R8 still have placeholder values (`R`/`G`/`B`) in the schematic so pick actual resistor values before ordering assembly.

## manufacturing

KiCad project files live in `kicad/` (open `kicad/Knox Key Kicad.kicad_pro` in KiCad 9).

all the JLCPCB fab files are in `manufacturing/`:
- `manufacturing/knox-key-gerbers.zip` (and `manufacturing/gerbers/`) - bare board gerbers
- `manufacturing/bom.csv` - JLCPCB assembly BOM
- `manufacturing/positions.csv` - pick and place CPL
- `manufacturing/designators.csv` and `manufacturing/netlist.ipc`

upload `knox-key-gerbers.zip` for the PCB, and `bom.csv` + `positions.csv` if youre doing SMT assembly. if you edit the board, re-export these from KiCad first.

## heads up

this is a hobby project and hasnt been audited. fresh ATECC608B chips come unprovisioned so you have to load your own keys onto it. probably dont rely on this for anything mission critical without reading through the firmware yourself first.

## license

GPLv3, see [LICENSE](LICENSE).

---

made by Jonah Novoseller (Kingdragoncat)
