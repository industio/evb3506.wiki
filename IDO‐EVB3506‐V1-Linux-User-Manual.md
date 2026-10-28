# Buildroot User Manual

**Buildroot system account/password: `root/123456`**

## 1 UART

The mainboard provides four serial ports (excluding the debug serial port), as shown below.

### 1.1 RS232

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20Linux%20User%20Manual/image02.png)

| No. | Connector Position | Level Type | Serial Device Node | Remarks |
| :---: | :---: | :---: | :---: | :---: |
| 1 | J10 | RS232 | `/dev/ttyS1` |  |
| 2 | J11 | RS232 | `/dev/ttyS2` | This function is disabled by default (pin conflict with RGB screen) |

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20Linux%20User%20Manual/image03.png)

Pin Definition:

| **No.** | **Definition** | **Level/V** | **Description** |
| :---: | :---: | :---: | :---: |
| 1 | VCC | 5V | **5V** |
| 2 | RXD | / | RXD |
| 3 | TXD | / | TXD |
| 4 | GND | GND | Power ground |

Use `microcom` for serial port transmit/receive testing. The command is as follows:

```shell
root@rk3506-buildroot:/# microcom -s 115200 -p /dev/ttyS1
```

### 1.2 RS485

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20Linux%20User%20Manual/image04.png)

| No. | Connector Position | Level Type | Serial Device Node | Remarks |
| :---: | :---: | :---: | :---: | :---: |
| 1 | J12 | RS485 | `/dev/ttyS3` | / |
| 2 | J13 | RS485 | `/dev/ttyS4` | This function is disabled by default (pin conflict with RGB screen) |

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20Linux%20User%20Manual/image05.png)

Pin Definition:

| **No.** | **Definition** | **Level/V** | **Description** |
| :---: | :---: | :---: | :---: |
| 1 | VCC | 5V | **5V** |
| 2 | RXD | / | RXD/A |
| 3 | TXD | / | TXD/B |
| 4 | GND | GND | Power ground |

Use `microcom` for serial port transmit/receive testing. The command is as follows:

```shell
root@rk3506-buildroot:/# microcom -s 115200 /dev/ttyS3
```

**Note:**

1. After the `microcom` test is complete, press `Ctrl+x` to exit.
2. `/dev/ttyS2` and `/dev/ttyS4` are disabled by default. This function requires hardware and software modification.

## 2 USB

The mainboard provides two USB connectors, as shown below:

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20Linux%20User%20Manual/image06.png)

| No. | Connector Position | Type |
| :---: | :---: | :---: |
| USB1 | J1 | OTG |
| USB2 | J6-upper | USB2.0 HOST |
| USB3 | J6-lower | USB2.0 HOST |

When USB1 is connected to a PC and powered on, it defaults to device mode (`adb` debugging is available); when connected to a USB drive or other storage device and powered on, it defaults to host mode (USB drive can be read).

When a USB host is connected to a USB drive or other storage device, it is mounted to `/mnt/udisk` by default. The command is as follows:

```shell
root@rk3506-buildroot:/# mount
...
/dev/sda1 on /mnt/udisk type vfat (rw,nodev,noexec,noatime,nodiratime,fmask=0022,dmask=0022,codepage=437,iocharset=iso8859-1,shortname=mixed,errors=remount-ro)
```

## 3 Micro SD

The mainboard provides one Micro SD interface, as shown below:

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20Linux%20User%20Manual/image07.png)

After inserting an SD card, it is mounted to `/mnt/sdcard` by default, as shown below:

```shell
root@rk3506-buildroot:/# mount
...
/dev/mmcblk0p1 on /mnt/sdcard type vfat (rw,nodev,noexec,noatime,nodiratime,fmask=0022,dmask=0022,codepage=437,iocharset=iso8859-1,shortname=mixed,errors=remount-ro)
```

| Test Item | Requirement | Test Result |
| :---: | :---: | :---: |
| Mount SD | Can automatically mount FAT32 SD card | [√] |
| | Can manually mount NTFS SD card | [√] |

**Note:** The EMMC version does not support SD card.

## 4 Ethernet

The mainboard provides two 100M Ethernet interfaces, as shown below:

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20Linux%20User%20Manual/image08.png)

| No. | Connector Position | Rate | Network Node |
| :---: | :---: | :---: | :---: |
| 1 | J5-right | 100M | `eth0` |
| 1 | J5-left | 100M | `eth1` |

DHCP service is enabled by default to obtain IP dynamically.

```shell
root@rk3506-buildroot:/# ifconfig eth0
eth0      Link encap:Ethernet  HWaddr 7A:1F:F2:40:0F:F0  
          inet addr:192.168.0.12  Bcast:192.168.0.255  Mask:255.255.255.0
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:25 errors:0 dropped:0 overruns:0 frame:0
          TX packets:4 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:3358 (3.2 KiB)  TX bytes:1368 (1.3 KiB)
          Interrupt:57 Base address:0xe000 
```

A temporary static IP can be set using the `ifconfig` command. The command is as follows:

```shell
root@rk3506-buildroot:/# ifconfig eth0 192.168.3.123
```

To set a permanent static IP, add `/etc/network/interfaces`. The command is as follows:

```shell
root@rk3506-buildroot:/# vi /etc/network/interfaces
root@rk3506-buildroot:/# cat /etc/network/interfaces
# interface file auto-generated by buildroot

auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
address 192.168.3.123
netmask 255.255.255.0
gateway 192.168.3.1

source-directory /etc/network/interfaces.d
```

Takes effect after power-off restart; this static IP setting remains effective.

| Test Item | Requirement | Test Result |
| :---: | :---: | :---: |
| `eth0` | Recognized normally and can access the Internet successfully | [√] |
| | Automatically obtain IP address |  [√] |
| | Manually modify IP address | [√] |
| <br>`eth1`<br> | Recognized normally and can access the Internet successfully | [√] |
| | Automatically obtain IP address | [√] |
| | Manually modify IP address | [√] |

## 5 RTC

The mainboard provides one RTC interface, as shown below:

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20Linux%20User%20Manual/image09.png)

RTC time setting method:

```bash
# Synchronize network time
root@rk3506-buildroot:/# ntpdate cn.pool.ntp.org

# Set system time
root@rk3506-buildroot:/# date -s "2024-10-09 14:02:30"

# Adjust RTC time to be consistent with current system time
root@rk3506-buildroot:/# hwclock -w

# Get current hardware RTC time (read time after power-off restart has no significant deviation)
root@rk3506-buildroot:/# hwclock -r 
2024-10-09 14:02:35.945604+00:00

# Set RTC time to system time
root@rk3506-buildroot:/# hwclock --systohc
```

## 6 CAN

The mainboard provides two CAN interfaces, as shown below:

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20Linux%20User%20Manual/image10.png)

| No. | Connector Position | Level Type | Device Node | Remarks |
| :---: | :---: | :---: | :---: | :---: |
| 1 | J15 | CAN | `can1` |  |
| 2 | J16 | CAN | `can0` | This function is disabled by default (pin conflict with RGB screen) |

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20Linux%20User%20Manual/image11.png)

Pin Definition:

| No. | Definition | Level/V | Description |
| :---: | :---: | :---: | :---: |
| 1 | VCC | 5V | Default 5V power output, configurable to 3.3V |
| 2 | CAN_H | / | CAN signal |
| 3 | CAN_L | / | CAN signal |
| 4 | GND | GND | Power ground |

View CAN node, taking `can1` as an example:

```shell
root@rk3506-buildroot:/# ifconfig can0
can0      Link encap:UNSPEC  HWaddr 00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00  
          NOARP  MTU:16  Metric:1
          RX packets:0 errors:0 dropped:0 overruns:0 frame:0
          TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:10 
          RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)
          Interrupt:49
```

Data transmission and reception, taking `can1` as an example:

```shell
# Check CAN device
$ ip link show

# Disable can0 device on both sender and receiver
$ ip link set can0 down

# Set arbitration phase bitrate to 1M and data phase bitrate to 1M
$ ip link set can0 type can bitrate 1000000 dbitrate 1000000 fd on
[   63.834376] rk3576_canfd ff330000.can can0: bitrate error 0.3%
[   63.834512] rk3576_canfd ff330000.can can0: bitrate error 0.3%

# Enable can0 device on both sender and receiver
$ ip link set can0 up

# Execute candump on the receiver to block and wait for messages
$ candump can0

# Execute cansend on the sender to send a message
$ cansend can0 123#1122334455667788

# Check whether it is enabled successfully
$ ip link show can0
```

**Note:**

1. `can0` requires hardware modification.
2. In kernel DTS, `can0` is disabled by default and `can1` is enabled by default; `can1` is registered as `can0` in the system by default.

## 7 4G Module

The mainboard provides one China Mobile 4G module ML307R, as shown below:

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20Linux%20User%20Manual/image12.png)
![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20Linux%20User%20Manual/image13.png)
![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20Linux%20User%20Manual/image14.png)

This module only supports the following frequency bands:

LTE-FDD: B1/B3/B5/B8

LTE-TDD: B34/B38/B39/B40/B41

Dial-up Internet access:

```shell
cat /dev/ttyUSB2 &

# Set dial-up protocol to RNDIS
echo -e "AT+MDIALUPCFG="mode",0" > /dev/ttyUSB2

# Set dial-up protocol to ECM
echo -e "AT+MDIALUPCFG="mode",1" > /dev/ttyUSB2

# Disable echo
echo -e 'ATE0\r\n' > /dev/ttyUSB2

# Query PDP context configuration
echo -e 'AT+CGDCONT?\r\n' > /dev/ttyUSB2

# Query network registration status
echo -e 'AT+COPS?\r\n' > /dev/ttyUSB2

# Set automatic dial-up command
echo -e 'AT+MDIALUP=1,1\r\n' > /dev/ttyUSB2

# Query dial-up status
echo -e 'AT+MDIALUP?\r\n' > /dev/ttyUSB2
```

View network node:

```shell
root@rk3506-buildroot:/# ifconfig eth2
eth2      Link encap:Ethernet  HWaddr AC:0C:29:A3:9B:6D  
          inet addr:192.168.0.100  Bcast:192.168.0.255  Mask:255.255.255.0
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:4 errors:0 dropped:0 overruns:0 frame:0
          TX packets:3 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:928 (928.0 B)  TX bytes:1026 (1.0 KiB)
```

Test network:

```bash
ping 8.8.8.8 -I eth2
```

**Note:**

1. The ML307R 4G module supports RNDIS and ECM modes; choose either one.
2. After dial-up Internet access, the ML307R 4G module obtains an IP address within the LAN by default.

## 8 NearLink Module

The mainboard provides one NearLink module, as shown below:

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20Linux%20User%20Manual/image15.png)
### 8.1 SLE

Use two boards for peer-to-peer testing.

One board runs: `/usr/bin/sle_client_sample`.

The other board runs: `/usr/bin/sle_server_sample`.

The test results are as follows:

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20Linux%20User%20Manual/image16.png)

### 8.2 BLE

Refer to the IDO-EVB3506-V1 Bluetooth development case document.

### 8.3 WIFI

STA connection method:

After the NearLink `wifi.so` is loaded, two network nodes, `Featureid0` and `wlan0`, are opened. `Featureid0` affects IP acquisition of `wlan0` and must be disabled. The command is as follows:

```bash
root@rk3506-buildroot:/# ifconfig Featureid0 down
```

Account and password configuration:

```bash
root@rk3506-buildroot:/# cat /etc/wpa_supplicant.conf 
ctrl_interface=/var/run/wpa_supplicant
ap_scan=1
update_config=1

network={
	ssid="SSID"			# SSID
	psk="PASSWOWD"			# Password
	key_mgmt=WPA-PSK
}
```

`ssid`: account.

`psk`: password.

Connection method:

```bash
root@rk3506-buildroot:/# wpa_supplicant -Dnl80211 -c /etc/wpa_supplicant.conf -i wlan0 &
```

Obtain IP:

```bash
root@rk3506-buildroot:/# udhcpc -i wlan0
udhcpc: started, v1.36.1
udhcpc: broadcasting discover
udhcpc: broadcasting select for 192.168.74.160, server 192.168.74.123
udhcpc: lease of 192.168.74.160 obtained from 192.168.74.123, lease time 3599
deleting routers
adding dns 192.168.74.123

root@rk3506-buildroot:/# ifconfig wlan0
wlan0     Link encap:Ethernet  HWaddr 78:22:88:85:63:96
          inet addr:192.168.74.160  Bcast:192.168.74.255  Mask:255.255.255.0
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:77 errors:0 dropped:0 overruns:0 frame:0
          TX packets:94 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000
          RX bytes:6190 (6.0 KiB)  TX bytes:11915 (11.6 KiB)
```

Test:

```bash
root@rk3506-buildroot:/# ping www.baidu.com -I wlan0
PING www.baidu.com (103.235.46.102): 56 data bytes
64 bytes from 103.235.46.102: seq=0 ttl=48 time=266.668 ms
64 bytes from 103.235.46.102: seq=1 ttl=48 time=233.898 ms
64 bytes from 103.235.46.102: seq=2 ttl=48 time=276.997 ms
64 bytes from 103.235.46.102: seq=3 ttl=48 time=229.841 ms
```

## 9 Sound Card

The mainboard provides sound card interfaces, as shown below:

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20Linux%20User%20Manual/image17.png)

| No. | Connector Position | Function |
| :---: | :---: | :---: |
| 1 | J20 | Speaker |
| 2 | J3 | Line Out |
| 3 | J4 | Line In |
| 4 | J22 | MIC |

### Sound Card Node

```shell
# Sound card node
root@rk3506-buildroot:/# aplay  -l 
**** List of PLAYBACK Hardware Devices ****
card 0: rockchipes8388 [rockchip-es8388], device 0: dailink-multicodecs ES8323 HiFi-0 [dailink-multicodecs ES8323 HiFi-0]
  Subdevices: 1/1
  Subdevice #0: subdevice #0

# Recording node
root@rk3506-buildroot:/# arecord -l
**** List of CAPTURE Hardware Devices ****
card 0: rockchipes8388 [rockchip-es8388], device 0: dailink-multicodecs ES8323 HiFi-0 [dailink-multicodecs ES8323 HiFi-0]
  Subdevices: 1/1
  Subdevice #0: subdevice #0
card 1: rockchipacodec [rockchip,acodec], device 0: ff4a8000.sai-rk3506-hifi rk3506-hifi-0 [ff4a8000.sai-rk3506-hifi rk3506-hifi-0]
  Subdevices: 1/1
  Subdevice #0: subdevice #0
```

### Audio Playback

```shell
# Audio playback
root@rk3506-buildroot:/# aplay  /tmp/xihuang 
Playing WAVE '/tmp/xihuang' : Signed 16 bit Little Endian, Rate 44100 Hz, Stereo
```

### MIC Recording

```shell
# Set volume, 0 is minimum and 31 is maximum
root@rk3506-buildroot:/# amixer -c 1 cset numid=40 31
# Record
root@rk3506-buildroot:/# arecord -D hw:1,0 -r 44100 -c 2 -f S16_LE test.wav
# Play
root@rk3506-buildroot:/# aplay test.wav
```

### LINE IN Recording

```shell
# Line in recording

# Switch to line in
root@rk3506-buildroot:/# echo -n "mic1" > /sys/class/es8388_mic/mic_channel

root@rk3506-buildroot:/# arecord -D hw:0,0 -f S16_LE -r 44100 -c 1 /tmp/test_mic1.wav
Recording WAVE '/tmp/test_mic1.wav' : Signed 16 bit Little Endian, Rate 44100 Hz, Stereo
```

## 10 Expansion Interface

The mainboard provides one expansion interface, used as GPIO by default, as shown below:

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20Linux%20User%20Manual/image18.png)

| No. | Connector Position | GPIO Label | GPIO Number |
| :---: | :---: | :---: | :---: |
| 1 | J9-1 | `gpio2_a0` | 64 |
| 2 | J9-2 | `gpio2_a3` | 67 |
| 3 | J9-3 | `gpio2_a1` | 65 |
| 4 | J9-4 | `gpio2_a4` | 68 |
| 5 | J9-5 | `gpio2_a2` | 66 |
| 6 | J9-6 | `gpio2_a5` | 69 |

GPIO settings:

Taking `gpio2_a3` as an example:

```shell
# Output
# Set gpio2_a3 to output high level
gpioset gpiochip2 3=1

# Set gpio2_a3 to output low level
gpioset gpiochip2 3=0

# Input
# Get input level state of gpiochip2
gpioget gpiochip2 3
```

**Note:**

1. The NAND version does not support it; the EMMC version supports it.
2. For the EMMC version, hardware modification is required for this function.

## 11 Display Interface

### 11.1 MIPI

The mainboard provides one MIPI interface, as shown below:

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20Linux%20User%20Manual/image19.png)

### 11.2 RGB Screen

The mainboard provides one RGB interface, as shown below:

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20Linux%20User%20Manual/image20.png)

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20Linux%20User%20Manual/image21.png)

Pin Definition:

| No. | Definition | Level/V |
| :---: | :---: | :---: |
| 1 | `RGB_PWM` | / |
| 2 | `LCD_PWREN_H_` | / |
| 3 | `TP_RST0` | / |
| 4 | `VO_LCDC_DEN/GPIO1_A0` | / |
| 5 | `TP_INT0` | / |
| 6 | `VO_LCDC_VSYNC/GPIO1_A1` | / |
| 7 | `TP_SCL0` | / |
| 8 | `VO_LCDC_HSYNC/GPIO1_A2` | / |
| 9 | `TP_SDA0` | / |
| 10 | `VO_LCDC_CLK/GPIO1_A3` | / |
| 11 | `VO_LCDC_D23/GPIO1_A4` | / |
| 12 | GND | GND |
| 13 | `VO_LCDC_D22/GPIO1_A5` | / |
| 14 | `VO_LCDC_D19/GPIO1_B0` | / |
| 15 | `VO_LCDC_D21/GPIO1_A6` | / |
| 16 | `VO_LCDC_D18/UART2_TX/GPIO1_B1` | / |
| 17 | `VO_LCDC_D20/GPIO1_A7` | / |
| 18 | `VO_LCDC_D17/CAN0_TX/GPIO1_B2` | / |
| 19 | GND | GND |
| 20 | `VO_LCDC_D16/CAN0_RX/GPIO1_B3` | / |
| 21 | `VO_LCDC_D15/GPIO1_B4` | / |
| 22 | `VO_LCDC_D11/GPIO1_C0` | / |
| 23 | `VO_LCDC_D14/GPIO1_B5` | / |
| 24 | `VO_LCDC_D10/DSM_AUD_RN/GPIO1_C1` | / |
| 25 | `VO_LCDC_D13/GPIO1_B6` | / |
| 26 | `VO_LCDC_D9/DSM_AUD_RP/GPIO1_C2` | / |
| 27 | `VO_LCDC_D12/GPIO1_B7` | / |
| 28 | `VO_LCDC_D8/UART2_RX/GPIO1_C3` | / |
| 29 | `VO_LCDC_D7/GPIO1_C4` | / |
| 30 | GND | GND |
| 31 | `VO_LCDC_D6/GPIO1_C5` | / |
| 32 | `VO_LCDC_D3/GPIO1_D0` | / |
| 33 | `VO_LCDC_D5/GPIO1_C6` | / |
| 34 | `VO_LCDC_D2/UART4_RTSN/GPIO1_D1` **** | / |
| 35 | `VO_LCDC_D4/GPIO1_C7` | / |
| 36 | `VO_LCDC_D1/UART4_RX/GPIO1_D2` | / |
| 37 | GND | GND |
| 38 | `VO_LCDC_D0/UART4_TX/GPIO1_D3` | / |
| 39 | `VCC5V0` | 5V |
| 40 | `VCC3V3` | 3V3 |

**Note:**

1. J19 is configured as RGB display by default.
2. The RGB screen requires an external adapter board.

# Ubuntu User Manual

**Ubuntu system account/password: `industio/123456`**

## 1 UART

The mainboard provides four serial ports (excluding the debug serial port), as shown below.

### 1.1 RS232

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20Linux%20User%20Manual/image22.png)

| No. | Connector Position | Level Type | Serial Device Node | Remarks |
| :---: | :---: | :---: | :---: | :---: |
| 1 | J10 | RS232 | `/dev/ttyS1` |  |
| 2 | J11 | RS232 | `/dev/ttyS2` | This function is disabled by default (pin conflict with RGB screen) |

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20Linux%20User%20Manual/image23.png)

Pin Definition:

| **No.** | **Definition** | **Level/V** | **Description** |
| :---: | :---: | :---: | :---: |
| 1 | VCC | 5V | **5V** |
| 2 | RXD | / | RXD |
| 3 | TXD | / | TXD |
| 4 | GND | GND | Power ground |

Use `microcom` for serial port transmit/receive testing. The command is as follows:

```shell
root@rk3506-buildroot:/# microcom -s 115200 -p /dev/ttyS1
```

### 1.2 RS485

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20Linux%20User%20Manual/image24.png)

| No. | Connector Position | Level Type | Serial Device Node | Remarks |
| :---: | :---: | :---: | :---: | :---: |
| 1 | J12 | RS485 | `/dev/ttyS3` |  |
| 2 | J13 | RS485 | `/dev/ttyS4` | This function is disabled by default (pin conflict with RGB screen) |

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20Linux%20User%20Manual/image25.png)

Pin Definition:

| **No.** | **Definition** | **Level/V** | **Description** |
| :---: | :---: | :---: | :---: |
| 1 | VCC | 5V | **5V** |
| 2 | RXD | / | RXD/A |
| 3 | TXD | / | TXD/B |
| 4 | GND | GND | Power ground |

Use `microcom` for serial port transmit/receive testing. The command is as follows:

```shell
root@rk3506-buildroot:/# microcom -s 115200 -p /dev/ttyS3
```

**Note:**

1. After the `microcom` test is complete, enter `Ctrl-\` to exit.
2. `/dev/ttyS2` and `/dev/ttyS4` are disabled by default. This function requires hardware and software modification.

## 2 USB

The mainboard provides two USB connectors, as shown below:

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20Linux%20User%20Manual/image26.png)

| No. | Connector Position | Type |
| :---: | :---: | :---: |
| USB1 | J1 | OTG |
| USB2 | J6-upper | USB2.0 HOST |
| USB3 | J6-lower | USB2.0 HOST |

When USB1 is connected to a PC and powered on, it defaults to device mode (`adb` debugging is available); when connected to a USB drive or other storage device and powered on, it defaults to host mode (USB drive can be read).

When a USB host is connected to a USB drive or other storage device, it is mounted to `/mnt/udisk` by default. The command is as follows:

```shell
root@ido:~# mount
...
/dev/sda1 on /home/industio/ type vfat (rw,nodev,noexec,noatime,nodiratime,fmask=0022,dmask=0022,codepage=437,iocharset=iso8859-1,shortname=mixed,errors=remount-ro)
```

## 3 Micro SD

The mainboard provides one Micro SD interface, as shown below:

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20Linux%20User%20Manual/image27.png)

After inserting an SD card, it is mounted to `/mnt/sdcard` by default, as shown below:

```shell
root@ido:~# mount
...
/dev/mmcblk0p1 on /mnt/sdcard type vfat (rw,nodev,noexec,noatime,nodiratime,fmask=0022,dmask=0022,codepage=437,iocharset=iso8859-1,shortname=mixed,errors=remount-ro)
```

| Test Item | Requirement | Test Result |
| :---: | :---: | :---: |
| Mount SD | Can automatically mount FAT32 SD card | - [x] |
| | Can manually mount NTFS SD card | - [x] |

**Note:** The EMMC version does not support SD card.

## 4 Ethernet

The mainboard provides two 100M Ethernet interfaces, as shown below:

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20Linux%20User%20Manual/image28.png)

| No. | Connector Position | Rate | Network Node |
| :---: | :---: | :---: | :---: |
| 1 | J5-right | 100M | `eth0` |
| 1 | J5-left | 100M | `eth1` |

DHCP service is enabled by default to obtain IP dynamically.

```shell
root@ido:~# ifconfig eth0
eth0      Link encap:Ethernet  HWaddr 7A:1F:F2:40:0F:F0  
          inet addr:192.168.0.12  Bcast:192.168.0.255  Mask:255.255.255.0
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:25 errors:0 dropped:0 overruns:0 frame:0
          TX packets:4 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:3358 (3.2 KiB)  TX bytes:1368 (1.3 KiB)
          Interrupt:57 Base address:0xe000 
```

A temporary static IP can be set using the `ifconfig` command. The command is as follows:

```shell
root@ido:~# ifconfig eth0 192.168.3.123
```

To set a permanent static IP, add `/etc/network/interfaces`. The command is as follows:

```shell
root@ido:~# vi /etc/network/interfaces
root@ido:~# cat /etc/network/interfaces
# interface file auto-generated by buildroot

auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
address 192.168.3.123
netmask 255.255.255.0
gateway 192.168.3.1

source-directory /etc/network/interfaces.d
```

Takes effect after power-off restart; this static IP setting remains effective.

| Test Item | Requirement | Test Result |
| :---: | :---: | :---: |
| `eth0` | Recognized normally and can access the Internet successfully | [√] |
| | Automatically obtain IP address | [√] |
| | Manually modify IP address | [√] |
| <br>`eth1`<br> | Recognized normally and can access the Internet successfully | [√] |
| | Automatically obtain IP address | [√] |
| | Manually modify IP address | [√] |

## 5 RTC

The mainboard provides one RTC interface, as shown below:

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20Linux%20User%20Manual/image29.png)

RTC time setting method:

```bash
# Synchronize network time
root@ido:~# ntpdate cn.pool.ntp.org

# Set system time
root@ido:~# date -s "2024-10-09 14:02:30"

# Adjust RTC time to be consistent with current system time
root@ido:~# hwclock -w

# Get current hardware RTC time (read time after power-off restart has no significant deviation)
root@ido:~# hwclock -r 
2024-10-09 14:02:35.945604+00:00

# Set RTC time to system time
root@ido:~# hwclock --systohc
```

## 6 CAN

The mainboard provides two CAN interfaces, as shown below:

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20Linux%20User%20Manual/image30.png)

| No. | Connector Position | Level Type | Device Node | Remarks |
| :---: | :---: | :---: | :---: | :---: |
| 1 | J15 | CAN | `can1` |  |
| 2 | J16 | CAN | `can0` | This function is disabled by default (pin conflict with RGB screen) |

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20Linux%20User%20Manual/image31.png)

Pin Definition:

| No. | Definition | Level/V | Description |
| :---: | :---: | :---: | :---: |
| 1 | VCC | 5V | Default 5V power output, configurable to 3.3V |
| 2 | CAN_H | / | CAN signal |
| 3 | CAN_L | / | CAN signal |
| 4 | GND | GND | Power ground |

View CAN node, taking `can1` as an example:

```shell
root@ido:~# ifconfig can0
can0      Link encap:UNSPEC  HWaddr 00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00  
          NOARP  MTU:16  Metric:1
          RX packets:0 errors:0 dropped:0 overruns:0 frame:0
          TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:10 
          RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)
          Interrupt:49
```

Data transmission and reception, taking `can1` as an example:

```shell
# Check CAN device
$ ip link show

# Disable can0 device on both sender and receiver
$ ip link set can0 down

# Set arbitration phase bitrate to 1M and data phase bitrate to 1M
$ ip link set can0 type can bitrate 1000000 dbitrate 1000000 fd on
[   63.834376] rk3576_canfd ff330000.can can0: bitrate error 0.3%
[   63.834512] rk3576_canfd ff330000.can can0: bitrate error 0.3%

# Enable can0 device on both sender and receiver
$ ip link set can0 up

# Execute candump on the receiver to block and wait for messages
$ candump can0

# Execute cansend on the sender to send a message
$ cansend can0 123#1122334455667788

# Check whether it is enabled successfully
$ ip link show can0
```

**Note:**

1. `can0` requires hardware modification.
2. In kernel DTS, `can0` is disabled by default and `can1` is enabled by default; `can1` is registered as `can0` in the system by default.

## 7 4G Module

The mainboard provides one China Mobile 4G module ML307R, as shown below:

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20Linux%20User%20Manual/image32.png)
![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20Linux%20User%20Manual/image33.png)
![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20Linux%20User%20Manual/image14.png)

This module only supports the following frequency bands:

LTE-FDD: B1/B3/B5/B8

LTE-TDD: B34/B38/B39/B40/B41
Dial-up Internet access:

```shell
cat /dev/ttyUSB2 &

# Set dial-up protocol to RNDIS
echo -e "AT+MDIALUPCFG="mode",0" > /dev/ttyUSB2

# Set dial-up protocol to ECM
echo -e "AT+MDIALUPCFG="mode",1" > /dev/ttyUSB2

# Disable echo
echo -e 'ATE0\r\n' > /dev/ttyUSB2

# Query PDP context configuration
echo -e 'AT+CGDCONT?\r\n' > /dev/ttyUSB2

# Query network registration status
echo -e 'AT+COPS?\r\n' > /dev/ttyUSB2

# Set automatic dial-up command
echo -e 'AT+MDIALUP=1,1\r\n' > /dev/ttyUSB2

# Query dial-up status
echo -e 'AT+MDIALUP?\r\n' > /dev/ttyUSB2
```

View network node:

```shell
root@ido:~# ifconfig eth2
eth2      Link encap:Ethernet  HWaddr AC:0C:29:A3:9B:6D  
          inet addr:192.168.0.100  Bcast:192.168.0.255  Mask:255.255.255.0
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:4 errors:0 dropped:0 overruns:0 frame:0
          TX packets:3 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:928 (928.0 B)  TX bytes:1026 (1.0 KiB)
```

**Note:**

1. The ML307R 4G module supports RNDIS and ECM modes; choose either one.
2. After dial-up Internet access, the ML307R 4G module obtains an IP address within the LAN by default.

## 8 NearLink Module

The mainboard provides one NearLink module, as shown below:

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20Linux%20User%20Manual/image35.png)

### 8.1 SLE

Use two boards for peer-to-peer testing.

One board runs: `/usr/bin/sle_client_sample`.

The other board runs: `/usr/bin/sle_server_sample`.

The test results are as follows:

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20Linux%20User%20Manual/image36.png)

### 8.2 BLE

Refer to the BLE section in BlueZ.

### 8.3 WIFI

Account and password configuration:

```bash
root@ido:~# cat /etc/wpa_supplicant.conf 
ctrl_interface=/var/run/wpa_supplicant
ap_scan=1
update_config=1

network={
	ssid="SSID"			# SSID
	psk="PASSWOWD"			# Password
	key_mgmt=WPA-PSK
}
```

`ssid`: account.

`psk`: password.

Connection method:

```bash
# Kill the system wpa_supplicant
root@ido:~# pkill wpa_supplicant
# Remove residual control interface
root@ido:~# rm -rf /var/run/wpa_supplicant/wlan0
# Connect
root@ido:~# wpa_supplicant -Dnl80211 -c /etc/wpa_supplicant.conf -i wlan0 &
```

Obtain IP:

```bash
root@ido:~# udhcpc -i wlan0
udhcpc: started, v1.36.1
udhcpc: broadcasting discover
udhcpc: broadcasting select for 192.168.74.160, server 192.168.74.123
udhcpc: lease of 192.168.74.160 obtained from 192.168.74.123, lease time 3599
deleting routers
adding dns 192.168.74.123

root@ido:~# ifconfig wlan0
wlan0     Link encap:Ethernet  HWaddr 78:22:88:85:63:96
          inet addr:192.168.74.160  Bcast:192.168.74.255  Mask:255.255.255.0
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:77 errors:0 dropped:0 overruns:0 frame:0
          TX packets:94 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000
          RX bytes:6190 (6.0 KiB)  TX bytes:11915 (11.6 KiB)
```

Test:

```bash
root@ido:~# ping www.baidu.com -I wlan0
PING www.baidu.com (103.235.46.102): 56 data bytes
64 bytes from 103.235.46.102: seq=0 ttl=48 time=266.668 ms
64 bytes from 103.235.46.102: seq=1 ttl=48 time=233.898 ms
64 bytes from 103.235.46.102: seq=2 ttl=48 time=276.997 ms
64 bytes from 103.235.46.102: seq=3 ttl=48 time=229.841 ms
```

## 9 Sound Card

The mainboard provides sound card interfaces, as shown below:

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20Linux%20User%20Manual/image37.png)

| No. | Connector Position | Function |
| :---: | :---: | :---: |
| 1 | J20 | Speaker |
| 2 | J3 | Line Out |
| 3 | J4 | Line In |
| 4 | J22 | MIC |

### Sound Card Node

```shell
# Sound card node
root@ido:~# aplay  -l 
**** List of PLAYBACK Hardware Devices ****
card 0: rockchipes8388 [rockchip-es8388], device 0: dailink-multicodecs ES8323 HiFi-0 [dailink-multicodecs ES8323 HiFi-0]
  Subdevices: 1/1
  Subdevice #0: subdevice #0

# Recording node
root@ido:~# arecord -l
**** List of CAPTURE Hardware Devices ****
card 0: rockchipes8388 [rockchip-es8388], device 0: dailink-multicodecs ES8323 HiFi-0 [dailink-multicodecs ES8323 HiFi-0]
  Subdevices: 1/1
  Subdevice #0: subdevice #0
card 1: rockchipacodec [rockchip,acodec], device 0: ff4a8000.sai-rk3506-hifi rk3506-hifi-0 [ff4a8000.sai-rk3506-hifi rk3506-hifi-0]
  Subdevices: 1/1
  Subdevice #0: subdevice #0
```

### Audio Playback

```shell
# Audio playback
root@ido:/# amixer -c 0 cset numid=56 192
numid=56,iface=MIXER,name='PCM Volume'
  ; type=INTEGER,access=rw---R--,values=2,min=0,max=192,step=0
  : values=192,192
  | dBscale-min=-96.00dB,step=0.50dB,mute=1

root@ido:~# aplay  /tmp/xihuang 
Playing WAVE '/tmp/xihuang' : Signed 16 bit Little Endian, Rate 44100 Hz, Stereo
```

### MIC Recording

```shell
# Set volume, 0 is minimum and 31 is maximum
root@ido:~# amixer -c 1 cset numid=40 31
# Record
root@ido:~# arecord -D hw:1,0 -r 44100 -c 2 -f S16_LE test.wav
# Play
root@ido:~# aplay test.wav
```

### LINE IN Recording

```shell
# Line in recording
# Switch to line in
root@ido:~# echo -n "mic1" > /sys/class/es8388_mic/mic_channel

root@ido:~# arecord -D hw:0,0 -f S16_LE -r 44100 -c 2 /tmp/test_mic1.wav
Recording WAVE '/tmp/test_mic1.wav' : Signed 16 bit Little Endian, Rate 44100 Hz, Stereo
```

## 10 Expansion Interface

The mainboard provides one expansion interface, used as GPIO by default, as shown below:

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20Linux%20User%20Manual/image38.png)

| No. | Connector Position | GPIO Label | GPIO Number |
| :---: | :---: | :---: | :---: |
| 1 | J9-1 | `gpio2_a0` | 64 |
| 2 | J9-2 | `gpio2_a3` | 67 |
| 3 | J9-3 | `gpio2_a1` | 65 |
| 4 | J9-4 | `gpio2_a4` | 68 |
| 5 | J9-5 | `gpio2_a2` | 66 |
| 6 | J9-6 | `gpio2_a5` | 69 |

GPIO settings:

Taking `gpio2_a3` as an example:

```shell
# Output
# Set gpio2_a3 to output high level
gpioset gpiochip2 3=1

# Set gpio2_a3 to output low level
gpioset gpiochip2 3=0

# Input
# Get input level state of gpiochip2
gpioget gpiochip2 3
```

**Note:**

1. The NAND version does not support it; the EMMC version supports it.
2. For the EMMC version, hardware modification is required for this function.

## 11 Display Interface

### 11.1 MIPI

The mainboard provides one MIPI interface, as shown below:

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20Linux%20User%20Manual/image39.png)

### 11.2 RGB Screen

The mainboard provides one RGB interface, as shown below:

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20Linux%20User%20Manual/image40.png)

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20Linux%20User%20Manual/image41.png)

Pin Definition:

| No. | Definition | Level/V |
| :---: | :---: | :---: |
| 1 | `RGB_PWM` | / |
| 2 | `LCD_PWREN_H_` | / |
| 3 | `TP_RST0` | / |
| 4 | `VO_LCDC_DEN/GPIO1_A0` | / |
| 5 | `TP_INT0` | / |
| 6 | `VO_LCDC_VSYNC/GPIO1_A1` | / |
| 7 | `TP_SCL0` | / |
| 8 | `VO_LCDC_HSYNC/GPIO1_A2` | / |
| 9 | `TP_SDA0` | / |
| 10 | `VO_LCDC_CLK/GPIO1_A3` | / |
| 11 | `VO_LCDC_D23/GPIO1_A4` | / |
| 12 | GND | GND |
| 13 | `VO_LCDC_D22/GPIO1_A5` | / |
| 14 | `VO_LCDC_D19/GPIO1_B0` | / |
| 15 | `VO_LCDC_D21/GPIO1_A6` | / |
| 16 | `VO_LCDC_D18/UART2_TX/GPIO1_B1` | / |
| 17 | `VO_LCDC_D20/GPIO1_A7` | / |
| 18 | `VO_LCDC_D17/CAN0_TX/GPIO1_B2` | / |
| 19 | GND | GND |
| 20 | `VO_LCDC_D16/CAN0_RX/GPIO1_B3` | / |
| 21 | `VO_LCDC_D15/GPIO1_B4` | / |
| 22 | `VO_LCDC_D11/GPIO1_C0` | / |
| 23 | `VO_LCDC_D14/GPIO1_B5` | / |
| 24 | `VO_LCDC_D10/DSM_AUD_RN/GPIO1_C1` | / |
| 25 | `VO_LCDC_D13/GPIO1_B6` | / |
| 26 | `VO_LCDC_D9/DSM_AUD_RP/GPIO1_C2` | / |
| 27 | `VO_LCDC_D12/GPIO1_B7` | / |
| 28 | `VO_LCDC_D8/UART2_RX/GPIO1_C3` | / |
| 29 | `VO_LCDC_D7/GPIO1_C4` | / |
| 30 | GND | GND |
| 31 | `VO_LCDC_D6/GPIO1_C5` | / |
| 32 | `VO_LCDC_D3/GPIO1_D0` | / |
| 33 | `VO_LCDC_D5/GPIO1_C6` | / |
| 34 | `VO_LCDC_D2/UART4_RTSN/GPIO1_D1` **** | / |
| 35 | `VO_LCDC_D4/GPIO1_C7` | / |
| 36 | `VO_LCDC_D1/UART4_RX/GPIO1_D2` | / |
| 37 | GND | GND |
| 38 | `VO_LCDC_D0/UART4_TX/GPIO1_D3` | / |
| 39 | `VCC5V0` | 5V |
| 40 | `VCC3V3` | 3V3 |

**Note:**

1. J19 is configured as RGB display by default.
2. The RGB screen requires an external adapter board.