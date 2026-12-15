# Firmware

STM32CubeMX project for the SimpleFlightController. Pinout, clocks, and peripherals are configured in [`SimpleFlightController.ioc`](SimpleFlightController.ioc); open it in STM32CubeMX to regenerate the HAL code under `Core/` and `Drivers/`.

## Status

Bench bring-up firmware only. There is no flight controller loop, attitude estimator, or flight mode logic yet. The code in [`Core/Src/main.c`](Core/Src/main.c) is a first attempt to prove the board's sensor and servo paths work:

- Configures TIM2 channels 1 and 2 (PA0, PA1) as 50 Hz servo PWM, 1 us resolution, 1000-2000 us pulse range.
- Reads the ICM-45686 `WHO_AM_I` register (0x72, expected 0xE9) over SPI1 using PA4 as a manual chip select.
- Probes the BMP580 chip ID register (0x01, expected 0x50) on I2C1, trying address 0x46 then 0x47.
- Sweeps both servo outputs in opposite directions in the main loop and toggles the PB8 status LED every 500 ms.

The SPI1 data size was fixed to 8 bits and the chip-select pin is driven as a GPIO output in user code; if the project is regenerated in STM32CubeMX, check those settings again.

## Bring-up notes and known limits

- The clock tree is still the generated HSI configuration; the 216 MHz PLL setup is not enabled yet.
- ICM-45686 register access, BMP580 configuration beyond chip-ID probing, SDMMC logging, USB telemetry, and the servo control loop are not implemented.
- Pin map: ICM-45686 on SPI1 (PA4 CS, PA5 SCK, PA6 MISO, PA7 MOSI), BMP580 on I2C1 (PB6 SCL, PB7 SDA), servos on TIM2 CH1/CH2 (PA0/PA1), microSD on SDMMC1, USB on PA11/PA12.
- The board has not been assembled or tested, so none of this firmware has run on hardware yet.

## Build

Open `SimpleFlightController.ioc` in STM32CubeMX to generate a project for STM32CubeIDE or EWARM and build the `Debug` target. The generated `Drivers/` directory is excluded from git and is recreated by CubeMX.
