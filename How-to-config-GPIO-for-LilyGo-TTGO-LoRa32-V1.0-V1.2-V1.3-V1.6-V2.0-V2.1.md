# LILYGO TTGO LoRa32 V1.0/V1.2/V1.3/V1.6/V2.0 Board
## ESP32 Series of SoCs Embedded, Dual-core 32-bit Microprocessor
* Wireless features: Wi-Fi 802.11 b/g/n, Bluetooth v4.2 and Bluetooth LE Specifications
* Programming Platforms: Arduino-ide, Micropython
* Clock Frequency: Main Frequency up to 240MHz

## Onboard Functions
* Flash: 4M
* Driver: CH9102F
* Button: Reset + BOOT
* Power Supply Mode: Support USB
## Long Range Low Power LoRa Transceiver
* Transceiver Rate: 300 kbps
* Option Chip: SX1276(868/915/923Mhz), SX1278(433Mhz)
* Working Power Supply: 3.3v
* 0.96 Inch OLED
* Size: 0.96 inch
* High resolution: 128 * 64px
* Color: White Letters on Blue Background
* Driver IC: SSD1306

## BOARD PINS
| Name        | V1.0 | V1.2/V1.3 | V1.6 | V2.0/V2.1 |
| ----------- | ---- | ----------- | ---- | ---- |
| OLED RST    | 16   | N/A         | N/A  | N/A  |
| OLED SDA    | 4    | 21          | 21   | 21   |
| OLED SCL    | 15   | 22          | 22   | 22   |
| SDCard CS   | N/A  | N/A         | 13   | 13   |
| SDCard MOSI | N/A  | N/A         | 15   | 15   |
| SDCard MISO | N/A  | N/A         | 2    | 2    |
| SDCard SCLK | N/A  | N/A         | 14   | 14   |
| DS3231 SDA  | N/A  | 21          | N/A  | N/A  |
| DS3231 SCL  | N/A  | 22          | N/A  | N/A  |
| LORA MOSI   | 27   | 27          | 27   | 27   |
| LORA MISO   | 19   | 19          | 19   | 19   |
| LORA SCLK   | 5    | 5           | 5    | 5    |
| LORA CS     | 18   | 18          | 18   | 18   |
| LORA RST    | 14   | 23          | 23   | 23   |
| LORA DIO0   | 26   | 26          | 26   | 26   |

![image](https://github.com/user-attachments/assets/4a3db233-e49a-4329-a2a7-3ec7d25b6151)

***
# Step 1: Download tool&firmware
*Install firmware howto at [How to install firmware for TTGO LoRa32 series](https://github.com/nakhonthai/ESP32APRS_LoRa/wiki/How-to-install-firmware-for-TTGO-LoRa32-V1.0)

# Step 2: Use web configuration
*Go to tab MOD and fix GPIO for V1.0
![image](https://github.com/user-attachments/assets/2187cb19-eff7-43cd-a982-3f362f4a7d1e)

*Go to tab MOD and fix GPIO for V1.2,V1.3,V1.6,V2.0,V2.1
![image](https://github.com/user-attachments/assets/40f59959-452b-429a-8ddf-01ed4e96dc72)

# Step 3: Apply & Reboot system
*Go to group [RF GPIO Modify] and [I2C_0] Click Apply
*Go to tab SYSTEM push [REBOOT]
