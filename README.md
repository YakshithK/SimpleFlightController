# SimpleFlightController

A rocket flight controller built from scratch around the STM32F722. No dev module: the MCU, IMU, barometer, microSD, charger, and both regulators are all on the board. The hardware is routed with a ground pour and all nets are connected (DRC reports 0 unconnected items), and the board has not been ordered or assembled yet. KiCad DRC still reports 8 error-level violations, all from mechanical holes built into the USB-C and microSD footprints: 4 zero-annular-ring PTH locating/shield pads and 4 hole-clearance checks on the USB-C shell holes. The remaining items are silkscreen warnings. Mounting holes are not in the design yet; see Future below.

![SimpleFlightController 3D render](assets/pcb-hero.png)

| Top | Bottom |
| --- | --- |
| ![PCB top view](assets/pcb-top.png) | ![PCB bottom view](assets/pcb-bottom.png) |

## Features
- STM32F722RET6 (216 MHz Cortex-M7), with USB-C, 25 MHz and 32.768 kHz crystals, and reset/boot buttons all on board
- TDK ICM-45686 IMU over SPI and Bosch BMP580 barometer over I2C for orientation and altitude
- Powered by USB-C or a 2-cell LiPo: BQ25883 charger, TPS630701 fixed-5 V buck-boost for servos, LMR51430 3.3 V buck
- microSD card over 4-bit SDMMC for flight logs, 2 servo headers for fins or TVC
- 2-layer 46.5 x 46 mm board, fully routed with a ground pour

## Technical Details

The board is built around an STM32F722RET6 (LQFP-64) that talks to the flight sensors directly: SPI to the IMU with both interrupt lines, I2C shared between the barometer and the charger, 4-bit SDMMC to the microSD card with card detect, and USB full-speed for flashing and telemetry. Two PWM channels drive the servo headers.

Power comes from USB-C (5 V VBUS) or a 2-cell LiPo on the screw terminal. A BQ25883 charges the pack; the system rail feeds a TPS630701 buck-boost that holds 5 V for the servos and an LMR51430 buck that makes 3.3 V for the MCU and sensors. VDDA is filtered through a ferrite bead with its own decoupling, and the STM32's VCAP and supply pins each get local ceramic caps.

| Schematic | PCB Layout |
| --- | --- |
| ![Schematic](assets/schematic.svg) | ![PCB layout](assets/pcb-layout.svg) |

## Bill of Materials

The build-cost BOM is [`BOM.csv`](BOM.csv). The KiCad/assembler BOM is [`production/bom.csv`](production/bom.csv). Every part row in root `BOM.csv` has a product-page link. Components are included in the single JLCPCB fabrication + assembly line, so the delivered total is the quoted order cost and not the sum of the individual part rows. Passive LCSC links are matched parts with the same value and package; confirm stock before ordering.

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
| 10 | assorted | 63 | 0201 resistors, 0402/0805 MLCCs | Ceramic decoupling and dividers throughout |

Ordering notes: C5 is marked 44 uF in the schematic and sits on VSYS (2S LiPo, 8.4 V max). The BOM links a 47 uF 0805 10 V X5R part because 16 V or higher is not available in an 0805 ceramic; check voltage derating before flying. R6 can be 390 R if 383 R is unavailable (the BOM links a 390 R 1% 0201). R5 is 5.23 k 1% 0201; the LCSC part was out of stock when checked, so the BOM links the same YAGEO part at DigiKey. J2, J3 and J4 are through-hole and are hand-soldered.

## Motivation

I wanted a from-scratch rocket flight controller to learn KiCad properly instead of building another dev board. The design follows NotARoomba's guide, but the layout, footprint library, and every datasheet value were worked out and verified by hand: the 5 V regulator is the fixed-output variant, the charger clock actually reaches the charger, and the analog rail, VCAP, and crystals all have their specified decoupling. It is a stepping stone toward larger projects.

## Future

The CubeMX firmware skeleton is checked in with a first bench bring-up attempt: servo PWM init and sweep, an ICM-45686 WHO_AM_I read over SPI1, and a BMP580 chip-ID probe over I2C1. There is still no flight code: sensor drivers, SD logging, and the servo control loop are all still to come. The clock tree is still HSI and has not been moved to the 216 MHz PLL. If the board ever flies it will also need mounting holes and an analog sense channel for battery voltage.

## AI Disclosure

AI tools were used during this project to help review the schematic and datasheet values, debug KiCad DRC issues, fix the 3D model/STEP export, prepare the BOM and README, and assist with firmware bring-up code. The board layout, footprint library, and final design choices were checked by hand.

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
| [`production/bom.csv`](production/bom.csv) | Bill of materials for the assembler |
| [`production/positions.csv`](production/positions.csv) | Component positions for the assembler |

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
| [`firmware/Drivers/`](firmware/Drivers/) | Generated CMSIS and HAL drivers |
