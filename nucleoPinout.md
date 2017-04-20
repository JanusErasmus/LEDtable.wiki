# STM32F411 Nucleo-64 Pin-out
Here is a list of the connections currently configured on the development board
```C
| Description          | CN7 (Nucleo-64) | CN6 (Arduino) | CN8 (Arduino) | CN5 (Arduino) | CN9 (Arduino) | CN10 (Nucleo-64) |  
|----------------------|:---------------:|:-------------:|:-------------:|:-------------:|:-------------:|:----------------:|
| PB3 SPI1_SCK  BLE    | -               | -             | -             | -             | 4             | 31               |
| PA6 SPI1_MISO BLE    | -               | -             | -             | 5 (D12)       | -             | 11               |
| PA7 SPI1_MOSI BLE    | -               | -             | -             | 4 (D11)       | -             | 15               |
| PA1 SPI1_CS  BLE     | 30              | -             | 2 (A1)        | -             | -             | -                |
| PC10 SPI3_SCK flash  | 1               | -             | -             | -             | -             | -                |
| PC11 SPI3_MISO flash | 2               | -             | -             | -             | -             | -                |
| PC12 SPI3_MOSI flash | 3               | -             | -             | -             | -             | -                |
| PD2  SPI3_CS  flassh | 4               | -             | -             | -             | -             | -                |
| PC0 WS2812 string1   | 38              | -             | 6 (A5)        | -             | -             | -                |
| PC1 WS2812 string2   | 36              | -             | 5 (A4)        | -             | -             | -                |
| PC2 WS2812 string3   | 35              | -             | -             | -             | -             | -                |
| PC3 WS2812 string4   | 37              | -             | -             | -             | -             | -                |
| PC4 WS2812 string5   | -               | -             | -             | -             | -             | 34               |
| PC5 WS2812 string6   | -               | -             | -             | -             | -             | 6                |
| PC6 WS2812 string7   | -               | -             | -             | -             | -             | 4                |
| PC7 WS2812 string8   | -               | -             | -             | 2 (D9)        | -             | 19               |
| 5VDC                 | -               | 5 (+5V)       | -             | -             | -             | -                |
| GND                  | -               | -             | -             | -             | -             | 20               |
```