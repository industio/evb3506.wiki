# 1 Technical Specifications

## 1.1 Hardware Parameters

Hardware parameters are shown in the following table:

| Basic Parameters |  |
| :---: | --- |
| SOC | RockChip RK3506B/RK3506J |
| CPU | Triple-core Cortex-A7 + single-core Cortex-M0; the A7 cores reach 1.5GHz, and the M0 core runs at 200MHz |
| GPU | 2D Graphic Engine |
| Memory | 256MB/512MB DDR3/DDR3L 16bit |
| Storage | 1. 256MB/512MB NAND    2. 8GB eMMC   Choose one of the above configurations   1 × TF-Card Slot **(unavailable on the eMMC version)** |
| Hardware Parameters |  |
| Ethernet | Supports dual 100M Ethernet (100 Mbps) |
| Wireless Network | Supports 4G LTE Cat1 mobile communication   Supports 2.4GHz WLAN+BLE+SLE |
| Display Interface | Video output:   1 x RGB (1280×1280@60fps);   1 x MIPI_DSI_TX (2Lane Output/1.5Gbps per Lane, 1280×1280@60fps); |
| Audio Interface | 1 × SPEAKER, mono speaker output   1 × LINEIN   1 × LINEOUT   1 × MIC |
| USB | 1 × USB2.0 OTG   2 × USB2.0 HOST |
| Expansion Interface | 1 × Debug UART TTL   1 × RS232 (up to 2 ports)   1 × RS485 (up to 2 ports)   1 × CAN (up to 2 ports)   1 × I2C   1 × FSPI **(unavailable on the NAND FLASH version)**   34 × GPIO (max) |
| Other |  |
| Board Dimensions | 120mm × 73.9mm |

---

## 1.2 Operating Environment

The operating environment is shown in the following table:

| Operating Environment |  |
| :---: | --- |
| Operating Temperature | -20～+80℃ |
| Operating Humidity | 0~90% RH non-condensing |
| Storage Temperature | -40～+85℃ |

---

## 1.3 System Support

System support is shown in the following table:

| No. | Operating System | Support | Description |
| :---: | :---: | :---: | :---: |
| 1 | Buildroot | - [x] | / |
| 2 | Ubuntu Base | - [x] | / |

---
# 2 Electrical Performance

## 2.1 Standard Power Supply

Standard power supply performance is shown below:

| Attribute |  | Min | Typical | Max |
| :---: | --- | :---: | :---: | :---: |
| Standard Power Supply | Voltage | 9V | 12V | 26V |
|  | Ripple | / | / | 100mV |
|  | Current | 0.5A | / | / |

## 2.2 Bare Board Operating Current

Bare board operating current: the operating current without connecting any peripherals, as shown in the following table:

| Attribute |  | Min | Typical | Max |
| :---: | --- | :---: | --- | --- |
| Standard Power Supply (12V adapter) | Static desktop operating current | / | 70mA | 80mA |
|  | Shutdown current | / |  |  |
|  | CPU load operating current | / |  |  |

## 2.3 USB Power Supply

USB power supply is shown in the following table:

| Attribute |  | Voltage | Typical Current | Max Current |
| :---: | --- | :---: | :---: | :---: |
| Standard Power Supply | TYPEC2.0 OTG | / | / | 1000mA |
|  | USB2.0 HOST | / | / | 1000mA |

**Note:** The total current of USB peripherals is recommended not to exceed 2000mA; otherwise, the machine may not operate normally.

## 2.4 MIPI Screen Operating Current

MIPI screen operating current is shown in the following table:

| Attribute |  | Min | Typical | Max |
| :---: | --- | :---: | :---: | :---: |
| MIPI Screen Operating Current | 3.3V operating current | / | 400mA | 800mA |
|  | 5V operating current | / | / | / |
|  | 12V operating current | / | / | / |

---
