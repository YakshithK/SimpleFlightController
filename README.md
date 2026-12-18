# SimpleFlightController

A simple flight controller built around STM32F722 with a MCU, IMU, barometer, microSD, charger and regulators.

![SimpleFlightController 3D render](assets/pcb-hero.png)

| Top | Bottom |
| --- | --- |
| ![PCB top view](assets/pcb-top.png) | ![PCB bottom view](assets/pcb-bottom.png) |

## Features
- STM32F722RET6 (216 MHz Cortex-M7), with USB-C, 25 MHz and 32.768 kHz crystals
- TDK ICM-45686 IMU over SPI and Bosch BMP580 barometer over I2C for orientation / altitude
- Powered by USB-C or a 2-cell LiPo: BQ25883 charger, TPS630701 fixed-5 V buck-boost for servos, LMR51430 3.3 V buck
- microSD card over 4-bit SDMMC for flight logs, 2 servo headers for fins or TVC
- 2-layer 46 x 46 mm

## Technical Details

The board is built around an STM32F722RET6 (LQFP-64) that talks to the flight sensors directly: SPI to the IMU with both interrupt lines, I2C shared between the barometer and the charger, 4-bit SDMMC to the microSD card with card detect, and USB full-speed for flashing and telemetry. Two PWM channels drive the servo headers.

Power comes from USB-C (5 V VBUS) or a 2-cell LiPo on the screw terminal. A BQ25883 charges the pack; the system rail feeds a TPS630701 buck-boost that holds 5 V for the servos and an LMR51430 buck that makes 3.3 V for the MCU and sensors. VDDA is filtered through a ferrite bead with its own decoupling, and the STM32's VCAP and supply pins each get local ceramic caps.

| Schematic | PCB Layout |
| --- | --- |
| ![Schematic](assets/schematic.svg) | ![PCB layout](assets/pcb-layout.svg) |

## Bill of Materials

The build-cost BOM is [`BOM.csv`](BOM.csv). The KiCad/assembler BOM is [`production/bom.csv`](production/bom.csv); the JLCPCB SMT BOM and placement files are [`production/jlc_bom.csv`](production/jlc_bom.csv) and [`production/jlc_cpl.csv`](production/jlc_cpl.csv). Every part row in root `BOM.csv` has a product-page link. Components are included in the single JLCPCB fabrication + assembly line, so the delivered total is the quoted order cost and not the sum of the individual part rows. All resistors and ceramic capacitors are 0402 or 0805 with LCSC part numbers; confirm stock before ordering. U1 (BMP580, LCSC C22391138) is marked Standard Only on JLCPCB, so the assembled order uses Standard PCBA rather than Economic PCBA.

Root `BOM.csv` row summary (full links and LCSC part numbers in the file):

| Item | Reference | Qty | Part | Notes |
| --- | --- | --- | --- | --- |
| 1 | U6 | 1 | STM32F722RET6 | 216 MHz Cortex-M7, LQFP-64 |
| 2 | U3 | 1 | TDK ICM-45686 | IMU over SPI, dual interrupt lines |
| 3 | U1 | 1 | Bosch BMP580 | Barometer over I2C |
| 4 | U2 | 1 | TI BQ25883 | 2-cell boost charger with I2C control |
| 5 | U8 | 1 | TI TPS630701 | Fixed 5 V buck-boost for the servo rail |
| 6 | U5 | 1 | TI LMR51430 | 3.3 V buck for MCU and sensors |
| 7 | USB1 | 1 | USB-C 16-pin | 5 V in, USB FS data, CC 5.1 k pull-downs |
| 8 | U4 | 1 | microSD socket | 4-bit SDMMC plus card detect |
| 9 | X1, X2 | 2 | 25 MHz / 32.768 kHz crystals | C0G load caps to match each crystal's CL |
| 10 | assorted | 63 | 0402 resistors, 0402/0805 MLCCs | Ceramic decoupling and dividers throughout |

Ordering notes: The JLCPCB order is for 2 assembled boards (minimum PCBA quantity). C5 is marked 44 uF in the schematic and sits on VSYS (2S LiPo, 8.4 V max); the BOM links a 47 uF 0805 10 V X5R part because 16 V or higher is not available in an 0805 ceramic; check voltage derating before flying. C19 is the STM32F722 VCAP_1 decoupling capacitor: the LQFP-64 package exposes a single VCAP_1 pin (pin 30, not pin 47), and the BOM's 4.7 uF 0402 X5R capacitor decouples it to GND. C36 is a separate 2.2 uF capacitor on the VSYS input. All resistors are 0402 1% parts with LCSC numbers (R5 is LCSC C25907 and R6 is the 383 R LCSC C276269). J2, J3 and J4 are through-hole and are hand-soldered.

## AI Disclosure

AI tools were used during this project to help review the schematic and datasheet values, check KiCad DRC and footprint/courtyard libraries, fix footprint overlaps, pad geometry and silkscreen placement (including small local trace reroutes for moved parts), look up replacement LCSC part numbers, regenerate production/CAD files, and draft repository documentation. The rest of the board was laid out and routed by hand.

## Repo Index

### Start Here

| Path | Purpose |
| --- | --- |
| [`README.md`](README.md) | Project overview, features, bill of materials, and this repository map |
| [`BOM.csv`](BOM.csv) | Bill of materials |
| [`JOURNAL.md`](JOURNAL.md) | Build journal with dated entries and images |
| [`firmware/README.md`](firmware/README.md) | Firmware skeleton, bench bring-up code, and notes |

### Hardware: KiCad

| Path | Purpose |
| --- | --- |
| [`simpleflightcontroller_pcb/SimpleFlightController.kicad_pro`](simpleflightcontroller_pcb/SimpleFlightController.kicad_pro) | KiCad project settings |
| [`simpleflightcontroller_pcb/SimpleFlightController.kicad_sch`](simpleflightcontroller_pcb/SimpleFlightController.kicad_sch) | Source schematic |
| [`simpleflightcontroller_pcb/SimpleFlightController.kicad_pcb`](simpleflightcontroller_pcb/SimpleFlightController.kicad_pcb) | Source PCB layout |

### Hardware: LCSC Part Libraries

| Path | Purpose |
| --- | --- |
| [`simpleflightcontroller_pcb/lcsc.txt`](simpleflightcontroller_pcb/lcsc.txt) | LCSC part numbers imported into the KiCad libraries |
| [`simpleflightcontroller_pcb/lcsc.py`](simpleflightcontroller_pcb/lcsc.py) | Helper script that runs easyeda2kicad for every ID in lcsc.txt |

### Hardware: CAD Files

| Path | Purpose |
| --- | --- |
| [`CAD/SimpleFlightController.step`](CAD/SimpleFlightController.step) | Complete 3D STEP model of the PCB assembly with component models; U4 microSD and J2 screw terminal use closest-fit KiCad library 3D models; the KiCad project is the CAD source |

### Hardware: Production Files

| Path | Purpose |
| --- | --- |
| [`production/SimpleFlightController-gerbers.zip`](production/SimpleFlightController-gerbers.zip) | Zipped Gerbers + drill, ready to upload to the fab |
| [`production/gerbers/`](production/gerbers/) | Gerber plot, drill, and pick-and-place files |
| [`production/jlc_bom.csv`](production/jlc_bom.csv) | JLCPCB SMT BOM (SMD parts only, LCSC part numbers; excludes hand-soldered J2, J3, J4) |
| [`production/jlc_cpl.csv`](production/jlc_cpl.csv) | JLCPCB pick-and-place file generated from the current PCB (SMD parts only) |
| [`production/bom.csv`](production/bom.csv) | KiCad bill of materials for all parts |
| [`production/positions.csv`](production/positions.csv) | Full component position export for all parts |

### Hardware: Visual References

| Path | Purpose |
| --- | --- |
| [`assets/pcb-hero.png`](assets/pcb-hero.png) | 3D render of the assembled board |
| [`assets/pcb-top.png`](assets/pcb-top.png) | Top-side PCB render |
| [`assets/pcb-bottom.png`](assets/pcb-bottom.png) | Bottom-side PCB render |
| [`assets/schematic.svg`](assets/schematic.svg) | Schematic preview |
| [`assets/pcb-layout.svg`](assets/pcb-layout.svg) | PCB layout preview |

### Firmware: STM32CubeMX

| Path | Purpose |
| --- | --- |
| [`firmware/SimpleFlightController.ioc`](firmware/SimpleFlightController.ioc) | CubeMX pinout, clock, and peripheral configuration |
| [`firmware/Core/`](firmware/Core/) | Generated application and HAL glue code |
| `firmware/Drivers/` | Generated CMSIS and HAL drivers, excluded from git; recreate with STM32CubeMX |
