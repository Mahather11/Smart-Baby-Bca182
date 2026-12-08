# Hardware Context

## Board

- Target board: STM32F407ZGT6, RT-Spark HW1.1 (LQFP144).
- Configuration inspected: `rtspark.ioc` (selected from `C:\Users\Lenovo\Documents\rtwow\rtspark_sensor_test`).
- **Configuration mismatch:** the selected `.ioc` identifies `Mcu.CPN=STM32F407VGT6` and `Mcu.Package=LQFP100`, not the target STM32F407ZGT6. Verify the configuration before using it as the target board's pin map.
- The `.ioc` enables I2C1 and SPI3. It contains no `Mcu.PinN.Signal=...` lines. Its raw pin signal assignments are:

```text
PB6.Mode=I2C
PB6.Signal=I2C1_SCL
PB7.Mode=I2C
PB7.Signal=I2C1_SDA
PC10.Mode=Full_Duplex_Master
PC10.Signal=SPI3_SCK
PC11.Mode=Full_Duplex_Master
PC11.Signal=SPI3_MISO
PC12.Mode=Full_Duplex_Master
PC12.Signal=SPI3_MOSI
```

## Components

| Component | Purpose | `.ioc` configuration status |
|---|---|---|
| AHT10 | Temperature and humidity | NOT YET CONFIGURED IN .ioc |
| AP3216C | Light and proximity | NOT YET CONFIGURED IN .ioc |
| ICM20608 | Motion | NOT YET CONFIGURED IN .ioc |
| ES8388 | Audio codec | NOT YET CONFIGURED IN .ioc |
| RW007 | Wireless module | NOT YET CONFIGURED IN .ioc |
| ST7789 | Display | NOT YET CONFIGURED IN .ioc |
| LEDs | Indicators | NOT YET CONFIGURED IN .ioc |
| Buzzer | Alert output | NOT YET CONFIGURED IN .ioc |
| Buttons | User input | NOT YET CONFIGURED IN .ioc |

## Pin map

Only the pin assignments explicitly present in the selected `.ioc` are listed.

| Signal or component | Pin / assignment |
|---|---|
| Pin map source warning | Extracted from a VGT6 test project. MUST VERIFY against RT-Spark HW1.1 ZGT6 schematic. |
| I2C1_SCL | PB6 |
| I2C1_SDA | PB7 |
| SPI3_SCK | PC10 |
| SPI3_MISO | PC11 |
| SPI3_MOSI | PC12 |
| AHT10 device-specific pin assignment | MISSING — not in .ioc |
| AP3216C device-specific pin assignment | MISSING — not in .ioc |
| ICM20608 device-specific pin assignment | MISSING — not in .ioc |
| ES8388 device-specific pin assignment | MISSING — not in .ioc |
| RW007 device-specific pin assignment | MISSING — not in .ioc |
| ST7789 device-specific pin assignment | MISSING — not in .ioc |
| LEDs | MISSING — not in .ioc |
| Buzzer | MISSING — not in .ioc |
| Buttons | MISSING — not in .ioc |
