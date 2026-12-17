# 1 Getting Started Guide

## 1.1 Introduction

IDO-EVB3506 is equipped with Rockchip's all-new RK3506B chip, using a 22nm advanced process. It integrates a triple-core ARM Cortex-A7 and Cortex-M0, with a main frequency of up to 1.5GHz. It supports the AMP multi-core heterogeneous architecture, allowing a single chip to support flexible combinations of Linux, RTOS, and Bare-metal, using the standard RPMsg inter-core communication mechanism. The SDK natively supports the LVGL lightweight UI framework, and the internal 2D hardware acceleration makes LVGL run more smoothly.

![Image](https://github.com/industio/evb3506/blob/main/img/IDO-EVB3506-V1%20Linux%20Development%20Manual/image02.png)

IDO-EVB3506-V1 Front

![Image](https://github.com/industio/evb3506/blob/main/img/IDO-EVB3506-V1%20Linux%20Development%20Manual/image03.png)

IDO-EVB3506-V1 Back

# 2 Linux Development

## 2.1 Obtaining the SDK

### Method 1: Obtain Online via repo

#### 2.1.1 Install the repo Tool

The evb3506 git repository contains the repo tool. First, download the evb3506 git repository:

```shell
git clone https://github.com/industio/evb3506.git
```

Add the git-repo directory to PATH:

```shell
cd evb3506
echo "export PATH=$(realpath git-repo):\$PATH" >> ~/.bashrc
source ~/.bashrc
```

#### 2.1.2 Pull the SDK

Non-Preempt_RT system:

```shell
mkdir ~/evb3506_sdk
cd ~/evb3506_sdk
repo init -u https://github.com/industio/evb3506.git -b main -m manifests/evb3506.xml
repo sync
```

Preempt_RT system:

```shell
mkdir ~/evb3506_sdk
cd ~/evb3506_sdk
repo init -u https://github.com/industio/evb3506.git -b main -m manifests/evb3506_preempt.xml
repo sync
```

Ubuntu Base system:

```shell
mkdir ~/evb3506_sdk
cd ~/evb3506_sdk
repo init -u https://github.com/industio/evb3506.git -b main -m manifests/evb3506_ubuntu.xml
repo sync
```

### Method 2: SDK Offline Installation Download

Download path (Dropbox): `EVB3506/Linux/4. Software information/Linux/SDK`

#### 2.1.3 Verify the MD5 Value

```bash
md5sum rk3506_linux6.1_v1.2.0.tar.gz
```

#### 2.1.4 Extract

First, prepare an empty folder to store the SDK. It is recommended to place it in the home directory. This document uses `~/evb3506` as an example:

```shell
# Extract
mkdir ~/evb3506
cd ~/evb3506
tar -xvf rk3506_linux6.1_v1.2.0.tar.gz -C ./

# Switch to non-Preempt_RT system
repo init -u https://github.com/industio/evb3506.git -b main -m manifests/evb3506.xml
# Switch to Preempt_RT system
repo init -u https://github.com/industio/evb3506.git -b main -m manifests/evb3506_preempt.xml

# Get code updates
repo sync
```

## 2.2 SDK Directory Introduction

```bash
.
├── app
├── buildroot
├── build.sh -> device/rockchip/common/scripts/build.sh
├── device
├── docs
├── envsetup.sh -> buildroot/scripts/envsetup.sh
├── external
├── hal
├── kernel -> kernel-6.1
├── kernel-6.1
├── Makefile -> device/rockchip/common/Makefile
├── oebuild.log
├── prebuilts
├── rkbin
├── rkflash.sh -> device/rockchip/common/scripts/rkflash.sh
├── rootfs
├── rtos
├── tools
├── u-boot
└── yocto
```

```bash
app: Stores upper-layer application APPs, mainly some application demos.
buildroot: Root filesystem developed based on Buildroot (2024).
device/rockchip: Stores chip board-level configurations, as well as scripts and files for SDK compilation and firmware packaging.
docs: Stores general development guide documents, chip platform-related documents, Linux system development-related documents, and other reference documents.
external: Stores third-party related repositories, including display, audio/video, camera, network, security, etc.
kernel: Stores Kernel development code.
output: Stores firmware information, compilation information, XML, host environment, etc. generated each time.
prebuilts: Stores cross-compilation toolchains.
rkbin: Stores Rockchip-related binaries and tools.
rockdev: Stores compilation output firmware, actually soft-linked to output/firmware.
tools: Stores common tools under Linux and Windows operating systems.
u-boot: Stores U-Boot code developed based on v2017.09.
rtos: Stores RTOS-related source code.
yocto: Stores yocto-related compilation scripts and code.
```

**Note:**

1. The SDK uses cross-compilation, so it must be used on an X86_64 computer. Do not download the SDK to the board.
2. Use Ubuntu 22.04 (physical machine or docker) for the compilation environment. Using other versions may cause compilation errors.
3. Do not store or extract the SDK in virtual machine shared folders or non-English directories.
4. Use a normal user throughout the process of obtaining and compiling the SDK. Root privileges are not allowed or required (unless apt is needed to install software).

## 2.3 Configuration File Introduction

In the `device/rockchip/rk3506` directory, there are configuration files for different board types (`xxxx_defconfig`), used to manage the compilation configuration of each stage of the SDK. Take `rockchip_ido_evb3506_v1_emmc_mipi_720x720_defconfig` as an example:

```bash
RK_ROOTFS_EXT4=y																					#Support EXT4 system
RK_CHIP_FAMILY="rk3506_emmc"
RK_BUILDROOT_BASE_CFG="rk3506_emmc"
RK_ROOTFS_INSTALL_MODULES=y
RK_WIFIBT_CHIP="AP6256"
# RK_ROOTFS_LOG_GUARDIAN is not set
RK_UBOOT_CFG_FRAGMENTS="rk3506b rk3506_tb"								# uboot compilation configuration
RK_UBOOT_SPL=y
RK_KERNEL_CFG="rk3506_emmc_defconfig"											# kernel compilation configuration
RK_KERNEL_CFG_FRAGMENTS="rk3506-display.config"						# kernel additional compilation configuration
RK_KERNEL_DTS_NAME="ido-evb3506-v1a-emmc-mipi-720x720"		# board dts name
RK_BOOT_COMPRESSED=y
RK_BOOT_FIT_ITS_NAME="thunderboot.its"										# fast boot configuration
RK_RECOVERY_FIT_ITS_NAME="thunderboot4recovery.its"				# its configuration used for recovery firmware compilation and packaging
RK_FLASH_SIZE=2048
RK_EXTRA_PARTITION_1_SRC="rk3506_oem"
RK_PARAMETER="parameter-emmc.txt"													# partition table used for packaging
RK_USE_FIT_IMG=y
RK_EXTRA_PARTITION_1_FSTYPE="ext4"
#RK_EXTRA_PARTITION_1_SRC="rk3506_oem"
RK_EXTRA_PARTITION_2_FSTYPE="ext4"
```

## 2.4 Partition Description

The `parameter-flash.txt` file contains the firmware partition information. Take `parameter-flash.txt` as an example:

```bash
FIRMWARE_VER:8.1
MACHINE_MODEL:RK3506
MACHINE_ID:007
MANUFACTURER: RK3506
MAGIC: 0x5041524B
ATAG: 0x00200800
MACHINE: 3506
CHECK_MASK: 0x80
PWR_HLD: 0,0,A,0,1
TYPE: GPT
GROW_ALIGN: 0
CMDLINE:mtdparts=:0x00003000@0x00002000(uboot),0x00000800@0x00005000(misc),0x00000200@0x00005800(vnvm),0x00009000@0x00005A00(recovery),0x00005000@0x0000EA00(boot),0x00050000@0x00013A00(rootfs),0x00008000@0x00063A00(oem),-@0x0006BA00(userdata:grow)
uuid:rootfs=614e0000-0000-4b53-8000-1d28000054a9
```

The `CMDLINE` property is what we focus on. Take uboot as an example: in `0x00003000@0x00002000(uboot)`, `0x00003000` is the starting position of the uboot partition, and `0x00002000` is the partition size, and so on.

# 3 Compilation

## 3.1 Select Project

```bash
ido@ido-virtual-machine:~/evb3506/rk3506_linux6.1_v1.2.0$ ./build.sh lunch
Log colors: message notice warning error fatal

Log saved at /home/ido/evb3506/rk3506_linux6.1_v1.2.0/output/sessions/2025-12-22_16-04-05
Pick a defconfig:

1. rockchip_ido_evb3506_v1_emmc_mipi_1024x600_defconfig
2. rockchip_ido_evb3506_v1_emmc_mipi_1280x800_defconfig
3. rockchip_ido_evb3506_v1_emmc_mipi_720x720_amp_defconfig
4. rockchip_ido_evb3506_v1_emmc_mipi_720x720_defconfig
5. rockchip_ido_evb3506_v1_emmc_rgb_1024x600_defconfig
6. rockchip_ido_evb3506_v1_flash_mipi_1024x600_defconfig
7. rockchip_ido_evb3506_v1_flash_mipi_1280x800_defconfig
8. rockchip_ido_evb3506_v1_flash_mipi_720x720_amp_defconfig
9. rockchip_ido_evb3506_v1_flash_mipi_720x720_defconfig
10. rockchip_ido_evb3506_v1_flash_rgb_1024x600_defconfig
Which would you like? [1]: 3
```

Select the corresponding number.

**Note:**

1. Project naming rules:

```bash
Platform: rockchip
Board silkscreen: ido_evb3506_v1.
Display interface and screen resolution: mipi-720x720, mipi_1024x600, mipi_1280x800, rgb-1024x600
Core board storage support: nand-flash, emmc
```

## 3.2 Automatic Compilation

```bash
$ ./build.sh
```

Generated firmware path after compilation: `rockdev/update.img`

## 3.3 Step-by-Step Compilation

### 3.3.1 Compile U-Boot

```bash
./build.sh uboot
```

Generated firmware path after compilation: `rockdev/uboot.img`

### 3.3.2 Compile Kernel

```bash
./build.sh kernel
```

Generated firmware path after compilation: `rockdev/boot.img`

### 3.3.3 Compile Buildroot System

```bash
./build.sh buildroot
```

Generated firmware path after compilation: `rockdev/rootfs.img`

### 3.3.4 Compile Ubuntu Image

```bash
./build.sh ubuntu
```

**Note:** The NAND configuration does not support the Ubuntu system.

### 3.3.5 Compile Recovery

```bash
./build.sh recovery
```

Generated firmware path after compilation: `rockdev/recovery.img`

### 3.3.6 Firmware Packaging

```bash
./build.sh updateimg
```

# 4 Flashing Instructions

**Note:** The board needs to enter flashing mode. For specific methods, refer to the "IDO-EVB3506-V1 Development Board Getting Started Guide".

## 4.1 Full Package Flashing

### 4.1.1 Run the RK Development Tool

![Image](https://github.com/industio/evb3506/blob/main/img/IDO-EVB3506-V1%20Linux%20Development%20Manual/image04.png)

### 4.1.2 Click Upgrade Firmware

![Image](https://github.com/industio/evb3506/blob/main/img/IDO-EVB3506-V1%20Linux%20Development%20Manual/image05.png)

### 4.1.3 Click Firmware

![Image](https://github.com/industio/evb3506/blob/main/img/IDO-EVB3506-V1%20Linux%20Development%20Manual/image06.png)

Select: `rockdev/update.img`

### 4.1.4 Click Upgrade

![Image](https://github.com/industio/evb3506/blob/main/img/IDO-EVB3506-V1%20Linux%20Development%20Manual/image07.png)

After clicking upgrade, the firmware download will start on the right side; after the download is complete, the board will automatically start.

## 4.2 Partitioned Flashing

### 4.2.1 Update Download Address

![Image](https://github.com/industio/evb3506/blob/main/img/IDO-EVB3506-V1%20Linux%20Development%20Manual/image08.png)

![Image](https://github.com/industio/evb3506/blob/main/img/IDO-EVB3506-V1%20Linux%20Development%20Manual/image09.png)

![Image](https://github.com/industio/evb3506/blob/main/img/IDO-EVB3506-V1%20Linux%20Development%20Manual/image10.png)

### 4.2.2 Flash

1. Check the checkbox before the corresponding partition.
2. Then click on the right side to select the corresponding image.
3. Click Execute to flash.

![Image](https://github.com/industio/evb3506/blob/main/img/IDO-EVB3506-V1%20Linux%20Development%20Manual/image11.png)

# 5 Driver Development

## 5.1 CAN

### 5.1.1 CAN Introduction

The CAN (Controller Area Network) bus, also known as the Controller Area Network bus, is a serial communication network that effectively supports distributed control or real-time control. The CAN bus is a bus protocol widely used in automobiles and was designed as a microcontroller communication protocol in automotive environments.

### 5.1.2 DTS Node Configuration

Common configuration: `kernel/arch/arm/boot/dts/rk3506.dtsi`

```bash
can0: can@ff320000 {
		compatible = "rockchip,rk3506-canfd", "rockchip,rk3576-canfd";
		reg = <0xff320000 0x1000>;
		interrupts = <GIC_SPI 45 IRQ_TYPE_LEVEL_HIGH>;
		clocks = <&cru CLK_CAN0>, <&cru HCLK_CAN0>;
		clock-names = "baudclk", "apb_pclk";
		resets = <&cru SRST_CAN0>, <&cru SRST_H_CAN0>;
		reset-names = "can", "can-apb";
		assigned-clocks = <&cru CLK_CAN0>;
		assigned-clock-rates = <300000000>;
		status = "disabled";
	};

	can1: can@ff330000 {
		compatible = "rockchip,rk3506-canfd", "rockchip,rk3576-canfd";
		reg = <0xff330000 0x1000>;
		interrupts = <GIC_SPI 46 IRQ_TYPE_LEVEL_HIGH>;
		clocks = <&cru CLK_CAN1>, <&cru HCLK_CAN1>;
		clock-names = "baudclk", "apb_pclk";
		resets = <&cru SRST_CAN1>, <&cru SRST_H_CAN1>;
		reset-names = "can", "can-apb";
		assigned-clocks = <&cru CLK_CAN1>;
		assigned-clock-rates = <300000000>;
		status = "disabled";
	};
```

#### Configure CAN1

Board-level configuration: `ido_evb3506_v1a-emmc.dtsi`

```bash
// Conflicts with rgb
&can0 {
	assigned-clocks = <&cru CLK_CAN0>;
	assigned-clock-rates = <200000000>;
	pinctrl-0 = <&rm_io25_can0_tx &rm_io26_can0_rx>;
	pinctrl-names = "default";
	status = "disabled";
};

&can1 {
	assigned-clocks = <&cru CLK_CAN1>;
	assigned-clock-rates = <200000000>;
	pinctrl-0 = <&rm_io17_can1_tx &rm_io18_can1_rx>;
	pinctrl-names = "default";
	status = "okay";
};
```

#### Dual CAN Configuration

Board-level configuration: `ido_evb3506_v1a-emmc.dtsi`

```bash
// Conflicts with rgb
&can0 {
	assigned-clocks = <&cru CLK_CAN0>;
	assigned-clock-rates = <200000000>;
	pinctrl-0 = <&rm_io25_can0_tx &rm_io26_can0_rx>;
	pinctrl-names = "default";
	status = "okay";
};

&can1 {
	assigned-clocks = <&cru CLK_CAN1>;
	assigned-clock-rates = <200000000>;
	pinctrl-0 = <&rm_io17_can1_tx &rm_io18_can1_rx>;
	pinctrl-names = "default";
	status = "okay";
};
```

Board-level configuration: `ido_evb3506_v1a-emmc-rgb-1024x600.dts`

```bash
&rgb {
	status = "disabled";
	pinctrl-names = "default";
	pinctrl-0 = <&rgb888_pins>;

	ports {
		rgb_out: port@1 {
			reg = <1>;
			#address-cells = <1>;
			#size-cells = <0>;

			rgb_out_panel: endpoint@0 {
				reg = <0>;
				remote-endpoint = <&panel_in_rgb>;
			};
		};
	};
};
```

In addition, the clock frequency `assigned-clock-rates` can be set. If the CAN bit rate is less than or equal to 3M, it is recommended to change the CAN clock to 100M for a more stable signal. For bit rates higher than 3M, setting the clock to 200M is sufficient.

#### Communication Test

```bash
# Check CAN devices
$ ip link show

# Disable the can0 device on the sender and receiver
$ ip link set can0 down

# Set the arbitration phase to 1M baud rate and the data phase to 1M baud rate
$ ip link set can0 type can bitrate 1000000 dbitrate 1000000 fd on
[   63.834376] rk3576_canfd ff330000.can can0: bitrate error 0.3%
[   63.834512] rk3576_canfd ff330000.can can0: bitrate error 0.3%

# Enable the can0 device on the sender and receiver
$ ip link set can0 up

# Run candump on the receiver to block and wait for messages
$ candump can0

# Run cansend on the sender to send a message
$ cansend can0 123#1122334455667788

# Check whether it is enabled successfully
$ ip link show can0
```

Summary of several problems encountered during debugging and their solutions:

##### 1. Cannot send or receive normally

Check the bus CAN_H and CAN_L, and whether the Dupont wires are loose or reversed.

##### 2. CAN Clock Frequency Configuration

If the CAN bit rate is less than or equal to 3M, it is recommended to change the CAN clock to 100M for a more stable signal. For bit rates higher than 3M, setting the clock to 200M is sufficient.

Refer to the following for how to modify the CAN clock frequency:

```bash
@@ -48,7 +48,7 @@ can0: can@ff320000 {
         resets = <&cru SRST_CAN0>, <&cru SRST_H_CAN0>;
         reset-names = "can", "can-apb";
         assigned-clocks = <&cru CLK_CAN0>;
-        assigned-clock-rates = <300000000>;
+        assigned-clock-rates = <200000000>;
         status = "disabled";
 };

@@ -61,7 +61,7 @@ can1: can@ff330000 {
         resets = <&cru SRST_CAN1>, <&cru SRST_H_CAN1>;
         reset-names = "can", "can-apb";
         assigned-clocks = <&cru CLK_CAN1>;
-        assigned-clock-rates = <300000000>;
+        assigned-clock-rates = <200000000>;
         status = "disabled";
 };
```

At certain clock frequencies, the CAN bitrate cannot obtain an accurate rate. You can adjust `assigned-clock-rates` yourself to solve this.

Check whether the required bitrate is obtained:

```bash
ip -d link show can0
```

**Note:** The can0 of evb3506 conflicts with the RGB screen. By default, only the can1 node is enabled in the dts, and this node is registered as can0 in the system.

## 5.2 Ethernet

#### Common Configuration

`kernel/arch/arm/boot/dts/rk3506.dtsi`

```bash
gmac0: ethernet@ff4c8000 {
		compatible = "rockchip,rk3506-gmac", "snps,dwmac-4.20a";
		reg = <0xff4c8000 0x2000>;
		interrupts = <GIC_SPI 66 IRQ_TYPE_LEVEL_HIGH>,
			     <GIC_SPI 69 IRQ_TYPE_LEVEL_HIGH>;
		interrupt-names = "macirq", "eth_wake_irq";
		rockchip,grf = <&grf>;
		clocks = <&cru CLK_MAC0>, <&cru CLK_MAC0_PTP>,
			 <&cru PCLK_MAC0>, <&cru ACLK_MAC0>;
		clock-names = "stmmaceth", "ptp_ref",
			      "pclk_mac", "aclk_mac";
		resets = <&cru SRST_A_MAC0>;
		reset-names = "stmmaceth";

		snps,mixed-burst;
		snps,tso;

		snps,axi-config = <&gmac0_stmmac_axi_setup>;
		snps,mtl-rx-config = <&gmac0_mtl_rx_setup>;
		snps,mtl-tx-config = <&gmac0_mtl_tx_setup>;

		phy-mode = "rmii";
		status = "disabled";

		mdio0: mdio {
			compatible = "snps,dwmac-mdio";
			#address-cells = <0x1>;
			#size-cells = <0x0>;
		};

		gmac0_stmmac_axi_setup: stmmac-axi-config {
			snps,wr_osr_lmt = <4>;
			snps,rd_osr_lmt = <8>;
			snps,blen = <0 0 0 0 16 8 4>;
		};

		gmac0_mtl_rx_setup: rx-queues-config {
			snps,rx-queues-to-use = <1>;
			queue0 {
				status = "okay";
			};
		};

		gmac0_mtl_tx_setup: tx-queues-config {
			snps,tx-queues-to-use = <1>;
			queue0 {
				status = "okay";
			};
		};
	};

	gmac1: ethernet@ff4d0000 {
		compatible = "rockchip,rk3506-gmac", "snps,dwmac-4.20a";
		reg = <0xff4d0000 0x2000>;
		interrupts = <GIC_SPI 70 IRQ_TYPE_LEVEL_HIGH>,
			     <GIC_SPI 73 IRQ_TYPE_LEVEL_HIGH>;
		interrupt-names = "macirq", "eth_wake_irq";
		rockchip,grf = <&grf>;
		clocks = <&cru CLK_MAC1>, <&cru CLK_MAC1_PTP>,
			 <&cru PCLK_MAC1>, <&cru ACLK_MAC1>;
		clock-names = "stmmaceth", "ptp_ref",
			      "pclk_mac", "aclk_mac";
		resets = <&cru SRST_A_MAC1>;
		reset-names = "stmmaceth";

		snps,mixed-burst;
		snps,tso;

		snps,axi-config = <&gmac1_stmmac_axi_setup>;
		snps,mtl-rx-config = <&gmac1_mtl_rx_setup>;
		snps,mtl-tx-config = <&gmac1_mtl_tx_setup>;

		phy-mode = "rmii";
		status = "disabled";

		mdio1: mdio {
			compatible = "snps,dwmac-mdio";
			#address-cells = <0x1>;
			#size-cells = <0x0>;
		};

		gmac1_stmmac_axi_setup: stmmac-axi-config {
			snps,wr_osr_lmt = <4>;
			snps,rd_osr_lmt = <8>;
			snps,blen = <0 0 0 0 16 8 4>;
		};

		gmac1_mtl_rx_setup: rx-queues-config {
			snps,rx-queues-to-use = <1>;
			queue0 {
				status = "okay";
			};
		};

		gmac1_mtl_tx_setup: tx-queues-config {
			snps,tx-queues-to-use = <1>;
			queue0 {
				status = "okay";
			};
		};
	};
```

#### Board-Level Configuration

```bash
&gmac0 {
	phy-mode = "rmii";
	clock_in_out = "input";

	snps,reset-gpio = <&gpio0 RK_PC3 GPIO_ACTIVE_LOW>;
	snps,reset-active-low;
	snps,reset-delays-us = <0 20000 100000>;

	pinctrl-names = "default";
	pinctrl-0 = <&eth_rmii0_miim_pins
		     &eth_rmii0_tx_bus2_pins
		     &eth_rmii0_rx_bus2_pins
		     &eth_rmii0_clk_pins>;

	phy-handle = <&rmii_phy0>;
	status = "okay";
};

&gmac1 {
	phy-mode = "rmii";
	clock_in_out = "input";

	snps,reset-gpio = <&gpio0 RK_PC4 GPIO_ACTIVE_LOW>;
	snps,reset-active-low;
	snps,reset-delays-us = <0 20000 100000>;

	pinctrl-names = "default";
	pinctrl-0 = <&eth_rmii1_miim_pins
		     &eth_rmii1_tx_bus2_pins
		     &eth_rmii1_rx_bus2_pins
		     &eth_rmii1_clk_pins>;

	phy-handle = <&rmii_phy1>;
	status = "okay";
};
```

## 5.3 LCD

IDO-EVB3506-V1 has one MIPI DSI display output interface, supporting 2-lane data output, with a maximum output of 720x720@60Hz.

#### DTS Modification:

mipi-720x720:

```bash
// SPDX-License-Identifier: (GPL-2.0+ OR MIT)
/*
 * Copyright (c) 2024 Rockchip Electronics Co., Ltd.
 */


#include <dt-bindings/display/drm_mipi_dsi.h>
#include <dt-bindings/input/rk-input.h>
#include <dt-bindings/suspend/rockchip-rk3506.h>
#include "ido_evb3506_v1a-emmc.dtsi"

/ {
	backlight: backlight {
		compatible = "pwm-backlight";
		pwms = <&pwm0_4ch_2 0 25000 0>;
		brightness-levels = <
			  0  20  20  21  21  22  22  23
			 23  24  24  25  25  26  26  27
			 27  28  28  29  29  30  30  31
			 31  32  32  33  33  34  34  35
			 35  36  36  37  37  38  38  39
			 40  41  42  43  44  45  46  47
			 48  49  50  51  52  53  54  55
			 56  57  58  59  60  61  62  63
			 64  65  66  67  68  69  70  71
			 72  73  74  75  76  77  78  79
			 80  81  82  83  84  85  86  87
			 88  89  90  91  92  93  94  95
			 96  97  98  99 100 101 102 103
			104 105 106 107 108 109 110 111
			112 113 114 115 116 117 118 119
			120 121 122 123 124 125 126 127
			128 129 130 131 132 133 134 135
			136 137 138 139 140 141 142 143
			144 145 146 147 148 149 150 151
			152 153 154 155 156 157 158 159
			160 161 162 163 164 165 166 167
			168 169 170 171 172 173 174 175
			176 177 178 179 180 181 182 183
			184 185 186 187 188 189 190 191
			192 193 194 195 196 197 198 199
			200 201 202 203 204 205 206 207
			208 209 210 211 212 213 214 215
			216 217 218 219 220 221 222 223
			224 225 226 227 228 229 230 231
			232 233 234 235 236 237 238 239
			240 241 242 243 244 245 246 247
			248 249 250 251 252 253 254 255
		>;
		default-brightness-level = <200>;
		status = "okay";
	};
};


&display_subsystem {
	logo-memory-region = <&drm_logo>;
	status = "okay";
};

&pwm0_4ch_2 {
        pinctrl-names = "active";
        pinctrl-0 = <&rm_io4_pwm0_ch2>;
        status = "okay";
};

&dsi {
	status = "okay";
	//rockchip,lane-rate = <850>;
	dsi_panel: panel@0 {
		status = "okay";
		compatible = "simple-panel-dsi";
		reg = <0>;
		backlight = <&backlight>;
		reset-gpios  = <&gpio0 RK_PB5 GPIO_ACTIVE_LOW>;
		prepare-delay-ms = <5>;
		reset-delay-ms = <1>;
		init-delay-ms = <80>;
		disable-delay-ms = <10>;
		unprepare-delay-ms = <5>;

		width-mm = <68>;
		height-mm = <121>;

		dsi,flags = <(MIPI_DSI_MODE_VIDEO | MIPI_DSI_MODE_VIDEO_BURST |
			      MIPI_DSI_MODE_LPM | MIPI_DSI_MODE_NO_EOT_PACKET)>;
		dsi,format = <MIPI_DSI_FMT_RGB888>;
		dsi,lanes  = <2>;
		panel-init-sequence = [
			39 00 04 B9 F1 12 87
			39 00 04 B2 B4 03 70
			39 00 0B B3 10 10 28 28 03 FF 00 00 00 00
			15 00 02 B4 80
			39 00 03 B5 0A 0A
			39 00 03 B6 8D 8D
			39 00 05 B8 26 22 F0 13
			39 00 1C BA 31 81 05 F9 0E 0E 20 00 00 00 00 00 00 00 44 25 00 91 0A 00 00 01 4F 01 00 00 37
			15 00 02 BC 47
			39 00 06 BF 02 10 00 80 04
			39 00 0A C0 73 73 50 50 00 00 12 73 00
			39 00 12 C1 36 00 32 32 77 E1 77 77 CC CC FF FF 11 11 00 00 32
			39 00 0D C7 10 00 0A 00 00 00 00 00 ED C5 00 A5
			39 00 05 C8 10 40 1E 03
			15 00 02 CC 0B
			39 00 23 E0 00 0A 0F 2A 33 3F 44 39 06 0C 0E 14 15 13 15 10 18 00 0A 0F 2A 33 3F 44 39 06 0C 0E 14 15 13 15 10 18
			39 00 08 E1 11 11 91 00 00 00 00
			39 00 0F E3 07 07 0B 0B 0B 0B 00 00 00 00 FF 04 C0 10
			39 00 40 E9 C8 10 0A 00 00 80 81 12 31 23 4F 86 A0 00 47 08 00 00 0C 00 00 00 00 00 0C 00 00 00 98 02 8B AF 46 02 88 88 88 88 88 98 13 8B AF 57 13 88 88 88 88 88 00 00 00 00 00 00 00 00 00 00 00 00 00 
			39 00 3E EA 97 0C 09 09 09 78 00 00 00 00 00 00 9F 31 8B A8 31 75 88 88 88 88 88 9F 20 8B A8 20 64 88 88 88 88 88 23 00 00 02 71 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 40 80 81 00 00 00 00
			39 00 04 EF FF FF 01
			05 96 01 11
			05 14 01 29
		];

		disp_timings0: display-timings {
			native-mode = <&dsi_timing0>;
			dsi_timing0: timing0 {
				clock-frequency = <48000000>;
				hactive = <720>;
				vactive = <720>;
				hfront-porch = <106>;
				hsync-len = <8>;
				hback-porch = <120>;
				vfront-porch = <20>;
				vsync-len = <4>;
				vback-porch = <20>;
				hsync-active = <0>;
				vsync-active = <0>;
				de-active = <0>;
				pixelclk-active = <0>;
			};
		};

		ports {
			#address-cells = <1>;
			#size-cells = <0>;

			port@0 {
				reg = <0>;
				panel_in_dsi: endpoint {
					remote-endpoint = <&dsi_out_panel>;
				};
			};
		};
	};

	ports {
		#address-cells = <1>;
		#size-cells = <0>;

		port@1 {
			reg = <1>;
			dsi_out_panel: endpoint {
				remote-endpoint = <&panel_in_dsi>;
			};
		};
	};

};

&dsi_dphy {
    status = "okay";
};

&dsi_in_vop {
	status = "okay";
};

&dsi_panel {
	power-supply = <&vcc3v3_lcd_n>;
};

&route_dsi{
        status = "okay";
		connect = <&vop_out_dsi>;
};

&i2c0 {
	status = "okay";
	pinctrl-names = "default";
	pinctrl-0 = <&rm_io0_i2c0_scl
		     &rm_io1_i2c0_sda>;

	gt911@14 {
		compatible = "goodix,gt9xx";
		reg = <0x14>;
		pinctrl-0 = <&touch_gpio>;
		touch-gpio = <&gpio0 RK_PA2 IRQ_TYPE_LEVEL_LOW>;
		reset-gpio = <&gpio0 RK_PA3 GPIO_ACTIVE_HIGH>;
		max-x = <720>;
		max-y = <720>;
		tp-size = <9110>;
		status = "okay";
	};
};

&vop {
	status = "okay";
};

&pinctrl {
	touch {
		touch_gpio: touch-gpio {
			rockchip,pins = <0 RK_PA2 RK_FUNC_GPIO &pcfg_pull_none>;
		};
		
		reset_gpio: reset-gpio {
			rockchip,pins = <0 RK_PA3 RK_FUNC_GPIO &pcfg_pull_none>;
		};
	};
}; 
```

mipi-1024x600:

```bash
// SPDX-License-Identifier: (GPL-2.0+ OR MIT)
/*
 * Copyright (c) 2024 Rockchip Electronics Co., Ltd.
 */


#include <dt-bindings/display/drm_mipi_dsi.h>
#include <dt-bindings/input/rk-input.h>
#include <dt-bindings/suspend/rockchip-rk3506.h>
#include "ido_evb3506_v1a-emmc.dtsi"

/ {
	backlight: backlight {
		compatible = "pwm-backlight";
		pwms = <&pwm0_4ch_2 0 25000 0>;
		brightness-levels = <
			  0  20  20  21  21  22  22  23
			 23  24  24  25  25  26  26  27
			 27  28  28  29  29  30  30  31
			 31  32  32  33  33  34  34  35
			 35  36  36  37  37  38  38  39
			 40  41  42  43  44  45  46  47
			 48  49  50  51  52  53  54  55
			 56  57  58  59  60  61  62  63
			 64  65  66  67  68  69  70  71
			 72  73  74  75  76  77  78  79
			 80  81  82  83  84  85  86  87
			 88  89  90  91  92  93  94  95
			 96  97  98  99 100 101 102 103
			104 105 106 107 108 109 110 111
			112 113 114 115 116 117 118 119
			120 121 122 123 124 125 126 127
			128 129 130 131 132 133 134 135
			136 137 138 139 140 141 142 143
			144 145 146 147 148 149 150 151
			152 153 154 155 156 157 158 159
			160 161 162 163 164 165 166 167
			168 169 170 171 172 173 174 175
			176 177 178 179 180 181 182 183
			184 185 186 187 188 189 190 191
			192 193 194 195 196 197 198 199
			200 201 202 203 204 205 206 207
			208 209 210 211 212 213 214 215
			216 217 218 219 220 221 222 223
			224 225 226 227 228 229 230 231
			232 233 234 235 236 237 238 239
			240 241 242 243 244 245 246 247
			248 249 250 251 252 253 254 255
		>;
		default-brightness-level = <200>;
		status = "okay";
	};
};


&display_subsystem {
	logo-memory-region = <&drm_logo>;
	status = "okay";
};

&pwm0_4ch_2 {
        pinctrl-names = "active";
        pinctrl-0 = <&rm_io4_pwm0_ch2>;
        status = "okay";
};

&dsi {
	status = "okay";
	//rockchip,lane-rate = <850>;
	dsi_panel: panel@0 {
		status = "okay";
		compatible = "simple-panel-dsi";
		reg = <0>;
		backlight = <&backlight>;
		reset-gpios  = <&gpio0 RK_PB5 GPIO_ACTIVE_LOW>;
		prepare-delay-ms = <5>;
		reset-delay-ms = <1>;
		init-delay-ms = <80>;
		disable-delay-ms = <10>;
		unprepare-delay-ms = <5>;

		width-mm = <68>;
		height-mm = <121>;

		dsi,flags = <(MIPI_DSI_MODE_VIDEO | MIPI_DSI_MODE_VIDEO_BURST |
			      MIPI_DSI_MODE_LPM | MIPI_DSI_MODE_NO_EOT_PACKET)>;
		dsi,format = <MIPI_DSI_FMT_RGB888>;
		dsi,lanes  = <2>;
		panel-init-sequence = [
#if 0
			39 00 04 B9 F1 12 87
			39 00 04 B2 B4 03 70
			39 00 0B B3 10 10 28 28 03 FF 00 00 00 00
			15 00 02 B4 80
			39 00 03 B5 0A 0A
			39 00 03 B6 8D 8D
			39 00 05 B8 26 22 F0 13
			39 00 1C BA 31 81 05 F9 0E 0E 20 00 00 00 00 00 00 00 44 25 00 91 0A 00 00 01 4F 01 00 00 37
			15 00 02 BC 47
			39 00 06 BF 02 10 00 80 04
			39 00 0A C0 73 73 50 50 00 00 12 73 00
			39 00 12 C1 36 00 32 32 77 E1 77 77 CC CC FF FF 11 11 00 00 32
			39 00 0D C7 10 00 0A 00 00 00 00 00 ED C5 00 A5
			39 00 05 C8 10 40 1E 03
			15 00 02 CC 0B
			39 00 23 E0 00 0A 0F 2A 33 3F 44 39 06 0C 0E 14 15 13 15 10 18 00 0A 0F 2A 33 3F 44 39 06 0C 0E 14 15 13 15 10 18
			39 00 08 E1 11 11 91 00 00 00 00
			39 00 0F E3 07 07 0B 0B 0B 0B 00 00 00 00 FF 04 C0 10
			39 00 40 E9 C8 10 0A 00 00 80 81 12 31 23 4F 86 A0 00 47 08 00 00 0C 00 00 00 00 00 0C 00 00 00 98 02 8B AF 46 02 88 88 88 88 88 98 13 8B AF 57 13 88 88 88 88 88 00 00 00 00 00 00 00 00 00 00 00 00 00 
			39 00 3E EA 97 0C 09 09 09 78 00 00 00 00 00 00 9F 31 8B A8 31 75 88 88 88 88 88 9F 20 8B A8 20 64 88 88 88 88 88 23 00 00 02 71 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 40 80 81 00 00 00 00
			39 00 04 EF FF FF 01
#endif
		/*	mipi init : F700035	*/
			15 00 02 B2 10
			15 00 02 80 AC
			15 00 02 81 B8
			15 00 02 82 09
			15 00 02 83 78
			15 00 02 84 7F
			15 00 02 85 BB
			15 00 02 86 70

			05 96 01 11
			05 14 01 29
		];

		disp_timings0: display-timings {
			native-mode = <&dsi_timing1>;
			dsi_timing0: timing0 {
				clock-frequency = <48000000>;
				hactive = <720>;
				vactive = <720>;
				hfront-porch = <106>;
				hsync-len = <8>;
				hback-porch = <120>;
				vfront-porch = <20>;
				vsync-len = <4>;
				vback-porch = <20>;
				hsync-active = <0>;
				vsync-active = <0>;
				de-active = <0>;
				pixelclk-active = <0>;
			};
			dsi_timing1: timing1 {
				clock-frequency = <52000000>;
				hactive = <1024>;
				vactive = <600>;
				hfront-porch = <5>;
				hsync-len = <10>;
				hback-porch = <60>;
				vfront-porch = <12>;
				vsync-len = <2>;
				vback-porch = <23>;
				hsync-active = <0>;
				vsync-active = <0>;
				de-active = <0>;
				pixelclk-active = <0>;
			};
		};

		ports {
			#address-cells = <1>;
			#size-cells = <0>;

			port@0 {
				reg = <0>;
				panel_in_dsi: endpoint {
					remote-endpoint = <&dsi_out_panel>;
				};
			};
		};
	};

	ports {
		#address-cells = <1>;
		#size-cells = <0>;

		port@1 {
			reg = <1>;
			dsi_out_panel: endpoint {
				remote-endpoint = <&panel_in_dsi>;
			};
		};
	};

};

&dsi_dphy {
    status = "okay";
};

&dsi_in_vop {
	status = "okay";
};

&dsi_panel {
	power-supply = <&vcc3v3_lcd_n>;
};

&route_dsi{
        status = "okay";
		connect = <&vop_out_dsi>;
};

&i2c0 {
	status = "okay";
	pinctrl-names = "default";
	pinctrl-0 = <&rm_io0_i2c0_scl
		     &rm_io1_i2c0_sda>;

	gt911@14 {
		compatible = "goodix,gt9xx";
		reg = <0x14>;
		pinctrl-0 = <&touch_gpio>;
		touch-gpio = <&gpio0 RK_PA2 IRQ_TYPE_LEVEL_LOW>;
		reset-gpio = <&gpio0 RK_PA3 GPIO_ACTIVE_HIGH>;
		max-x = <1024>;
		max-y = <600>;
		tp-size = <9110>;
		status = "okay";
	};
};

&vop {
	status = "okay";
};

&pinctrl {
	touch {
		touch_gpio: touch-gpio {
			rockchip,pins = <0 RK_PA2 RK_FUNC_GPIO &pcfg_pull_none>;
		};
		
		reset_gpio: reset-gpio {
			rockchip,pins = <0 RK_PA3 RK_FUNC_GPIO &pcfg_pull_none>;
		};
	};
};
```

mipi-1280x800:

```bash
// SPDX-License-Identifier: (GPL-2.0+ OR MIT)
/*
 * Copyright (c) 2024 Rockchip Electronics Co., Ltd.
 */


#include <dt-bindings/display/drm_mipi_dsi.h>
#include <dt-bindings/input/rk-input.h>
#include <dt-bindings/suspend/rockchip-rk3506.h>
#include "ido_evb3506_v1a-emmc.dtsi"

/ {
	backlight: backlight {
		compatible = "pwm-backlight";
		pwms = <&pwm0_4ch_2 0 25000 0>;
		brightness-levels = <
			  0  20  20  21  21  22  22  23
			 23  24  24  25  25  26  26  27
			 27  28  28  29  29  30  30  31
			 31  32  32  33  33  34  34  35
			 35  36  36  37  37  38  38  39
			 40  41  42  43  44  45  46  47
			 48  49  50  51  52  53  54  55
			 56  57  58  59  60  61  62  63
			 64  65  66  67  68  69  70  71
			 72  73  74  75  76  77  78  79
			 80  81  82  83  84  85  86  87
			 88  89  90  91  92  93  94  95
			 96  97  98  99 100 101 102 103
			104 105 106 107 108 109 110 111
			112 113 114 115 116 117 118 119
			120 121 122 123 124 125 126 127
			128 129 130 131 132 133 134 135
			136 137 138 139 140 141 142 143
			144 145 146 147 148 149 150 151
			152 153 154 155 156 157 158 159
			160 161 162 163 164 165 166 167
			168 169 170 171 172 173 174 175
			176 177 178 179 180 181 182 183
			184 185 186 187 188 189 190 191
			192 193 194 195 196 197 198 199
			200 201 202 203 204 205 206 207
			208 209 210 211 212 213 214 215
			216 217 218 219 220 221 222 223
			224 225 226 227 228 229 230 231
			232 233 234 235 236 237 238 239
			240 241 242 243 244 245 246 247
			248 249 250 251 252 253 254 255
		>;
		default-brightness-level = <200>;
		status = "okay";
	};
};


&display_subsystem {
	logo-memory-region = <&drm_logo>;
	status = "okay";
};

&pwm0_4ch_2 {
        pinctrl-names = "active";
        pinctrl-0 = <&rm_io4_pwm0_ch2>;
        status = "okay";
};

&dsi {
	status = "okay";
	//rockchip,lane-rate = <850>;
	dsi_panel: panel@0 {
		status = "okay";
		compatible = "simple-panel-dsi";
		reg = <0>;
		backlight = <&backlight>;
		reset-gpios  = <&gpio0 RK_PB5 GPIO_ACTIVE_LOW>;
		prepare-delay-ms = <5>;
		reset-delay-ms = <1>;
		init-delay-ms = <80>;
		disable-delay-ms = <10>;
		unprepare-delay-ms = <5>;

		width-mm = <68>;
		height-mm = <121>;

		dsi,flags = <(MIPI_DSI_MODE_VIDEO | MIPI_DSI_MODE_VIDEO_BURST |
			      MIPI_DSI_MODE_LPM | MIPI_DSI_MODE_NO_EOT_PACKET)>;
		dsi,format = <MIPI_DSI_FMT_RGB888>;
		dsi,lanes  = <2>;
		panel-init-sequence = [
      39 00 04 FF 98 81 03    /* Generic_Long_Write_3P(0xFF,0x98,0x81,0x03) */
      15 00 02 01 00          /* Generic_Short_Write_1P(0x01,0x00) */
      15 00 02 02 00          /* Generic_Short_Write_1P(0x02,0x00) */
      15 00 02 03 73          /* Generic_Short_Write_1P(0x03,0x73) */
      15 00 02 04 13          /* Generic_Short_Write_1P(0x04,0x13) */
      15 00 02 05 00          /* Generic_Short_Write_1P(0x05,0x00) */
      15 00 02 06 0A          /* Generic_Short_Write_1P(0x06,0x0A) */
      15 00 02 07 05          /* Generic_Short_Write_1P(0x07,0x05) */
      15 00 02 08 00          /* Generic_Short_Write_1P(0x08,0x00) */
      15 00 02 09 28          /* Generic_Short_Write_1P(0x09,0x28) */
      15 00 02 0A 00          /* Generic_Short_Write_1P(0x0A,0x00) */
      15 00 02 0B 00          /* Generic_Short_Write_1P(0x0B,0x00) */
      15 00 02 0C 00          /* Generic_Short_Write_1P(0x0C,0x00) */
      15 00 02 0D 28          /* Generic_Short_Write_1P(0x0D,0x28) */
      15 00 02 0E 00          /* Generic_Short_Write_1P(0x0E,0x00) */
      15 00 02 0F 28          /* Generic_Short_Write_1P(0x0F,0x28) */
      15 00 02 10 28          /* Generic_Short_Write_1P(0x10,0x28) */
      15 00 02 11 00          /* Generic_Short_Write_1P(0x11,0x00) */
      15 00 02 12 00          /* Generic_Short_Write_1P(0x12,0x00) */
      15 00 02 13 00          /* Generic_Short_Write_1P(0x13,0x00) */
      15 00 02 14 00          /* Generic_Short_Write_1P(0x14,0x00) */
      15 00 02 15 00          /* Generic_Short_Write_1P(0x15,0x00) */
      15 00 02 16 00          /* Generic_Short_Write_1P(0x16,0x00) */
      15 00 02 17 00          /* Generic_Short_Write_1P(0x17,0x00) */
      15 00 02 18 00          /* Generic_Short_Write_1P(0x18,0x00) */
      15 00 02 19 00          /* Generic_Short_Write_1P(0x19,0x00) */
      15 00 02 1A 00          /* Generic_Short_Write_1P(0x1A,0x00) */
      15 00 02 1B 00          /* Generic_Short_Write_1P(0x1B,0x00) */
      15 00 02 1C 00          /* Generic_Short_Write_1P(0x1C,0x00) */
      15 00 02 1D 00          /* Generic_Short_Write_1P(0x1D,0x00) */
      15 00 02 1E 40          /* Generic_Short_Write_1P(0x1E,0x40) */
      15 00 02 1F 80          /* Generic_Short_Write_1P(0x1F,0x80) */
      15 00 02 20 06          /* Generic_Short_Write_1P(0x20,0x06) */
      15 00 02 21 01          /* Generic_Short_Write_1P(0x21,0x01) */
      15 00 02 22 00          /* Generic_Short_Write_1P(0x22,0x00) */
      15 00 02 23 00          /* Generic_Short_Write_1P(0x23,0x00) */
      15 00 02 24 00          /* Generic_Short_Write_1P(0x24,0x00) */
      15 00 02 25 00          /* Generic_Short_Write_1P(0x25,0x00) */
      15 00 02 26 00          /* Generic_Short_Write_1P(0x26,0x00) */
      15 00 02 27 00          /* Generic_Short_Write_1P(0x27,0x00) */
      15 00 02 28 33          /* Generic_Short_Write_1P(0x28,0x33) */
      15 00 02 29 33          /* Generic_Short_Write_1P(0x29,0x33) */
      15 00 02 2A 00          /* Generic_Short_Write_1P(0x2A,0x00) */
      15 00 02 2B 00          /* Generic_Short_Write_1P(0x2B,0x00) */
      15 00 02 2C 04          /* Generic_Short_Write_1P(0x2C,0x04) */
      15 00 02 2D 04          /* Generic_Short_Write_1P(0x2D,0x04) */
      15 00 02 2E 05          /* Generic_Short_Write_1P(0x2E,0x05) */
      15 00 02 2F 05          /* Generic_Short_Write_1P(0x2F,0x05) */
      15 00 02 30 00          /* Generic_Short_Write_1P(0x30,0x00) */
      15 00 02 31 00          /* Generic_Short_Write_1P(0x31,0x00) */
      15 00 02 32 31          /* Generic_Short_Write_1P(0x32,0x31) */
      15 00 02 33 00          /* Generic_Short_Write_1P(0x33,0x00) */
      15 00 02 34 00          /* Generic_Short_Write_1P(0x34,0x00) */
      15 00 02 35 0A          /* Generic_Short_Write_1P(0x35,0x0A) */
      15 00 02 36 00          /* Generic_Short_Write_1P(0x36,0x00) */
      15 00 02 37 08          /* Generic_Short_Write_1P(0x37,0x08) */
      15 00 02 38 00          /* Generic_Short_Write_1P(0x38,0x00) */
      15 00 02 39 00          /* Generic_Short_Write_1P(0x39,0x00) */
      15 00 02 3A 00          /* Generic_Short_Write_1P(0x3A,0x00) */
      15 00 02 3B 00          /* Generic_Short_Write_1P(0x3B,0x00) */
      15 00 02 3C 00          /* Generic_Short_Write_1P(0x3C,0x00) */
      15 00 02 3D 00          /* Generic_Short_Write_1P(0x3D,0x00) */
      15 00 02 3E 00          /* Generic_Short_Write_1P(0x3E,0x00) */
      15 00 02 3F 00          /* Generic_Short_Write_1P(0x3F,0x00) */
      15 00 02 40 00          /* Generic_Short_Write_1P(0x40,0x00) */
      15 00 02 41 00          /* Generic_Short_Write_1P(0x41,0x00) */
      15 00 02 42 00          /* Generic_Short_Write_1P(0x42,0x00) */
      15 00 02 43 08          /* Generic_Short_Write_1P(0x43,0x08) */
      15 00 02 44 00          /* Generic_Short_Write_1P(0x44,0x00) */
      
      15 00 02 50 01          /* Generic_Short_Write_1P(0x50,0x01) */
      15 00 02 51 23          /* Generic_Short_Write_1P(0x51,0x23) */
      15 00 02 52 44          /* Generic_Short_Write_1P(0x52,0x44) */
      15 00 02 53 67          /* Generic_Short_Write_1P(0x53,0x67) */
      15 00 02 54 89          /* Generic_Short_Write_1P(0x54,0x89) */
      15 00 02 55 AB          /* Generic_Short_Write_1P(0x55,0xAB) */
      15 00 02 56 01          /* Generic_Short_Write_1P(0x56,0x01) */
      15 00 02 57 23          /* Generic_Short_Write_1P(0x57,0x23) */
      15 00 02 58 45          /* Generic_Short_Write_1P(0x58,0x45) */
      15 00 02 59 67          /* Generic_Short_Write_1P(0x59,0x67) */
      15 00 02 5A 89          /* Generic_Short_Write_1P(0x5A,0x89) */
      15 00 02 5B AB          /* Generic_Short_Write_1P(0x5B,0xAB) */
      15 00 02 5C CD          /* Generic_Short_Write_1P(0x5C,0xCD) */
      15 00 02 5D EF          /* Generic_Short_Write_1P(0x5D,0xEF) */
      
      15 00 02 5E 11          /* Generic_Short_Write_1P(0x5E,0x11) */
      15 00 02 5F 02          /* Generic_Short_Write_1P(0x5F,0x02) */
      15 00 02 60 08          /* Generic_Short_Write_1P(0x60,0x08) */
      15 00 02 61 0E          /* Generic_Short_Write_1P(0x61,0x0E) */
      15 00 02 62 0F          /* Generic_Short_Write_1P(0x62,0x0F) */
      15 00 02 63 0C          /* Generic_Short_Write_1P(0x63,0x0C) */
      15 00 02 64 0D          /* Generic_Short_Write_1P(0x64,0x0D) */
      15 00 02 65 17          /* Generic_Short_Write_1P(0x65,0x17) */
      15 00 02 66 01          /* Generic_Short_Write_1P(0x66,0x01) */
      15 00 02 67 01          /* Generic_Short_Write_1P(0x67,0x01) */
      15 00 02 68 02          /* Generic_Short_Write_1P(0x68,0x02) */
      15 00 02 69 02          /* Generic_Short_Write_1P(0x69,0x02) */
      15 00 02 6A 00          /* Generic_Short_Write_1P(0x6A,0x00) */
      15 00 02 6B 00          /* Generic_Short_Write_1P(0x6B,0x00) */
      15 00 02 6C 02          /* Generic_Short_Write_1P(0x6C,0x02) */
      15 00 02 6D 02          /* Generic_Short_Write_1P(0x6D,0x02) */
      15 00 02 6E 16          /* Generic_Short_Write_1P(0x6E,0x16) */
      15 00 02 6F 16          /* Generic_Short_Write_1P(0x6F,0x16) */
      15 00 02 70 06          /* Generic_Short_Write_1P(0x70,0x06) */
      15 00 02 71 06          /* Generic_Short_Write_1P(0x71,0x06) */
      15 00 02 72 07          /* Generic_Short_Write_1P(0x72,0x07) */
      15 00 02 73 07          /* Generic_Short_Write_1P(0x73,0x07) */
      15 00 02 74 02          /* Generic_Short_Write_1P(0x74,0x02) */
      15 00 02 75 02          /* Generic_Short_Write_1P(0x75,0x02) */
      15 00 02 76 08          /* Generic_Short_Write_1P(0x76,0x08) */
      15 00 02 77 0E          /* Generic_Short_Write_1P(0x77,0x0E) */
      15 00 02 78 0F          /* Generic_Short_Write_1P(0x78,0x0F) */
      15 00 02 79 0C          /* Generic_Short_Write_1P(0x79,0x0C) */
      15 00 02 7A 0D          /* Generic_Short_Write_1P(0x7A,0x0D) */
      15 00 02 7B 17          /* Generic_Short_Write_1P(0x7B,0x17) */
      
      15 00 02 7C 01          /* Generic_Short_Write_1P(0x7C,0x01) */
      15 00 02 7D 01          /* Generic_Short_Write_1P(0x7D,0x01) */
      15 00 02 7E 02          /* Generic_Short_Write_1P(0x7E,0x02) */
      15 00 02 7F 02          /* Generic_Short_Write_1P(0x7F,0x02) */
      15 00 02 80 00          /* Generic_Short_Write_1P(0x80,0x00) */
      15 00 02 81 00          /* Generic_Short_Write_1P(0x81,0x00) */
      15 00 02 82 02          /* Generic_Short_Write_1P(0x82,0x02) */
      15 00 02 83 02          /* Generic_Short_Write_1P(0x83,0x02) */
      15 00 02 84 16          /* Generic_Short_Write_1P(0x84,0x16) */
      15 00 02 85 16          /* Generic_Short_Write_1P(0x85,0x16) */
      15 00 02 86 06          /* Generic_Short_Write_1P(0x86,0x06) */
      15 00 02 87 06          /* Generic_Short_Write_1P(0x87,0x06) */
      15 00 02 88 07          /* Generic_Short_Write_1P(0x88,0x07) */
      15 00 02 89 07          /* Generic_Short_Write_1P(0x89,0x07) */
      15 00 02 8A 02          /* Generic_Short_Write_1P(0x8A,0x02) */
      
      39 00 04 FF 98 81 04    /* Generic_Long_Write_3P(0xFF,0x98,0x81,0x04) */
      15 00 02 6E 1A          /* Generic_Short_Write_1P(0x6E,0x1A) */
      15 00 02 6F 37          /* Generic_Short_Write_1P(0x6F,0x37) */
      15 00 02 3A A4          /* Generic_Short_Write_1P(0x3A,0xA4) */
      15 00 02 8D 1F          /* Generic_Short_Write_1P(0x8D,0x1F) */
      15 00 02 87 BA          /* Generic_Short_Write_1P(0x87,0xBA) */
      15 00 02 B2 D1          /* Generic_Short_Write_1P(0xB2,0xD1) */
      15 00 02 88 0B          /* Generic_Short_Write_1P(0x88,0x0B) */
      15 00 02 38 01          /* Generic_Short_Write_1P(0x38,0x01) */
      15 00 02 39 00          /* Generic_Short_Write_1P(0x39,0x00) */
      15 00 02 B5 02          /* Generic_Short_Write_1P(0xB5,0x02) */
      15 00 02 31 25          /* Generic_Short_Write_1P(0x31,0x25) */
      15 00 02 3B C0          /* Generic_Short_Write_1P(0x3B,0xC0) */
      
      39 00 04 FF 98 81 01    /* Generic_Long_Write_3P(0xFF,0x98,0x81,0x01) */
      15 00 02 22 09          /* Generic_Short_Write_1P(0x22,0x09) */
      15 00 02 31 00          /* Generic_Short_Write_1P(0x31,0x00) */
      15 00 02 40 53          /* Generic_Short_Write_1P(0x40,0x53) */
      15 00 02 53 5A          /* Generic_Short_Write_1P(0x53,0x5A) */
      15 00 02 55 69          /* Generic_Short_Write_1P(0x55,0x69) */
      15 00 02 50 9E          /* Generic_Short_Write_1P(0x50,0x9E) */
      15 00 02 51 99          /* Generic_Short_Write_1P(0x51,0x99) */
      15 00 02 60 06          /* Generic_Short_Write_1P(0x60,0x06) */
      15 00 02 62 20          /* Generic_Short_Write_1P(0x62,0x20) */
      15 00 02 B6 90          /* Generic_Short_Write_1P(0xB6,0x90) */
      15 00 02 B7 03          /* Generic_Short_Write_1P(0xB7,0x03) */
      
      /* Gamma parameter settings */
      15 00 02 A0 00          /* Generic_Short_Write_1P(0xA0,0x00) */
      15 00 02 A1 17          /* Generic_Short_Write_1P(0xA1,0x17) */
      15 00 02 A2 26          /* Generic_Short_Write_1P(0xA2,0x26) */
      15 00 02 A3 13          /* Generic_Short_Write_1P(0xA3,0x13) */
      15 00 02 A4 16          /* Generic_Short_Write_1P(0xA4,0x16) */
      15 00 02 A5 29          /* Generic_Short_Write_1P(0xA5,0x29) */
      15 00 02 A6 1E          /* Generic_Short_Write_1P(0xA6,0x1E) */
      15 00 02 A7 1F          /* Generic_Short_Write_1P(0xA7,0x1F) */
      15 00 02 A8 8B          /* Generic_Short_Write_1P(0xA8,0x8B) */
      15 00 02 A9 1D          /* Generic_Short_Write_1P(0xA9,0x1D) */
      15 00 02 AA 2A          /* Generic_Short_Write_1P(0xAA,0x2A) */
      15 00 02 AB 7B          /* Generic_Short_Write_1P(0xAB,0x7B) */
      15 00 02 AC 1A          /* Generic_Short_Write_1P(0xAC,0x1A) */
      15 00 02 AD 19          /* Generic_Short_Write_1P(0xAD,0x19) */
      15 00 02 AE 4E          /* Generic_Short_Write_1P(0xAE,0x4E) */
      15 00 02 AF 24          /* Generic_Short_Write_1P(0xAF,0x24) */
      15 00 02 B0 29          /* Generic_Short_Write_1P(0xB0,0x29) */
      15 00 02 B1 4F          /* Generic_Short_Write_1P(0xB1,0x4F) */
      15 00 02 B2 5C          /* Generic_Short_Write_1P(0xB2,0x5C) */
      15 00 02 B3 23          /* Generic_Short_Write_1P(0xB3,0x23) */
      
      15 00 02 C0 00          /* Generic_Short_Write_1P(0xC0,0x00) */
      15 00 02 C1 17          /* Generic_Short_Write_1P(0xC1,0x17) */
      15 00 02 C2 26          /* Generic_Short_Write_1P(0xC2,0x26) */
      15 00 02 C3 13          /* Generic_Short_Write_1P(0xC3,0x13) */
      15 00 02 C4 16          /* Generic_Short_Write_1P(0xC4,0x16) */
      15 00 02 C5 29          /* Generic_Short_Write_1P(0xC5,0x29) */
      15 00 02 C6 1E          /* Generic_Short_Write_1P(0xC6,0x1E) */
      15 00 02 C7 1F          /* Generic_Short_Write_1P(0xC7,0x1F) */
      15 00 02 C8 8B          /* Generic_Short_Write_1P(0xC8,0x8B) */
      15 00 02 C9 1D          /* Generic_Short_Write_1P(0xC9,0x1D) */
      15 00 02 CA 2A          /* Generic_Short_Write_1P(0xCA,0x2A) */
      15 00 02 CB 7B          /* Generic_Short_Write_1P(0xCB,0x7B) */
      15 00 02 CC 1A          /* Generic_Short_Write_1P(0xCC,0x1A) */
      15 00 02 CD 19          /* Generic_Short_Write_1P(0xCD,0x19) */
      15 00 02 CE 4E          /* Generic_Short_Write_1P(0xCE,0x4E) */
      15 00 02 CF 24          /* Generic_Short_Write_1P(0xCF,0x24) */
      15 00 02 D0 29          /* Generic_Short_Write_1P(0xD0,0x29) */
      15 00 02 D1 4D          /* Generic_Short_Write_1P(0xD1,0x4D) */
      15 00 02 D2 5C          /* Generic_Short_Write_1P(0xD2,0x5C) */
      15 00 02 D3 23          /* Generic_Short_Write_1P(0xD3,0x23) */
      
      39 00 04 FF 98 81 00    /* Generic_Long_Write_3P(0xFF,0x98,0x81,0x00) */




			05 96 01 11
			05 14 01 29
		];

		disp_timings0: display-timings {
                  			native-mode = <&dsi_timing2>;

                        dsi_timing2: timing2 {
                                clock-frequency = <73400000>;
                                hactive = <800>;
                                vactive = <1280>;
                                hfront-porch = <52>;
                                hsync-len = <4>;
                                hback-porch = <12>;
                                vfront-porch = <60>;
                                vsync-len = <18>;
                                vback-porch = <50>;
                                hsync-active = <0>;
                                vsync-active = <0>;
                                de-active = <0>;
                                pixelclk-active = <1>;
                        };

		};

		ports {
			#address-cells = <1>;
			#size-cells = <0>;

			port@0 {
				reg = <0>;
				panel_in_dsi: endpoint {
					remote-endpoint = <&dsi_out_panel>;
				};
			};
		};
	};

	ports {
		#address-cells = <1>;
		#size-cells = <0>;

		port@1 {
			reg = <1>;
			dsi_out_panel: endpoint {
				remote-endpoint = <&panel_in_dsi>;
			};
		};
	};

};

&dsi_dphy {
    status = "okay";
};

&dsi_in_vop {
	status = "okay";
};

&dsi_panel {
	power-supply = <&vcc3v3_lcd_n>;
};

&route_dsi{
        status = "okay";
		connect = <&vop_out_dsi>;
};

&i2c0 {
	status = "okay";
	pinctrl-names = "default";
	pinctrl-0 = <&rm_io0_i2c0_scl
		     &rm_io1_i2c0_sda>;

	gt911@14 {
		compatible = "goodix,gt9xx";
		reg = <0x14>;
		pinctrl-0 = <&touch_gpio>;
		touch-gpio = <&gpio0 RK_PA2 IRQ_TYPE_LEVEL_LOW>;
		reset-gpio = <&gpio0 RK_PA3 GPIO_ACTIVE_HIGH>;
		max-x = <800>;
		max-y = <1280>;
		tp-size = <9110>;
		touchscreen-inverted-x;
		touchscreen-inverted-y;
//		touchscreen-swapped-x-y;
		status = "okay";
	};
};

&vop {
	status = "okay";
};

&pinctrl {
	touch {
		touch_gpio: touch-gpio {
			rockchip,pins = <0 RK_PA2 RK_FUNC_GPIO &pcfg_pull_none>;
		};
		
		reset_gpio: reset-gpio {
			rockchip,pins = <0 RK_PA3 RK_FUNC_GPIO &pcfg_pull_none>;
		};
	};
};
```

#### Notes

When configuring MIPI DSI, if abnormal phenomena occur, such as a black screen, stretched image, or noise in the display, the following points should be checked:

1. Whether the display timing is configured correctly, especially the DCLK configuration.
2. Whether the power-on/off timing is correct. In the `panel_simple_prepare` and `panel_simple_unprepare` functions in `kernel/drivers/gpu/drm/panel/panel-simple.c`, the power-on/off timing and GPIO ports configured in the device tree are called.

If you choose to enable the boot logo in the U-Boot stage, you also need to check the `panel_simple_prepare` and `panel_simple_unprepare` functions in the `u-boot/drivers/video/drm/rockchip_panel.c` file.

3. Use an oscilloscope to check whether the power-on timing is correct. This mainly involves confirming whether the timing between the LCD enable pin, reset pin, and screen power-on commands is correct.

#### Debugging Method

Get information about the Video Port currently in use in the system (and the connected display controller):

```bash
root@rk3506-buildroot:/# cat /sys/kernel/debug/dri/0/summary
VOP [ff600000.vop]: ACTIVE
    Connector: DSI-1
	bus_format[100a]: RGB888_1X24
	overlay_mode[0] output_mode[0]color-encoding[1] color-range[1]
    Display mode: 720x720p66
	dclk[48000 kHz] real_dclk[47536 kHz] aclk[294912 kHz] type[48] flag[a]
	H: 720 826 834 954
	V: 720 740 744 764
    win1-0: ACTIVE
	format: BG24 little-endian (0x34324742) SDR[0] color-encoding[0] color-range[0]
	csc: y2r[0] r2r[0] r2y[0] csc mode[0]
	zpos: 0
	src: pos[0x0] rect[720x720]
	dst: pos[0x0] rect[720x720]
	buf[0]: addr: 0x0f000000 pitch: 2304 offset: 0
    post: sdr2hdr[0] hdr2sdr[0]
    pre : sdr2hdr[0]
    post CSC: r2y[0] y2r[0] CSC mode[2]
```

Generally, if you encounter a problem where the screen cannot display, you need to run the above command first to check whether the connection status and resolution are correct.

**Note:** The rk3506 Linux SDK has only one display interface and can support both RGB and MIPI interfaces, but only one can be used at a time.

## 5.4 RTC

IDO-EVB3506-V1 uses the HYM8563 as the RTC (Real Time Clock). An RTC battery must be connected to power the RTC chip to ensure that the RTC can operate normally after a short period of system power loss.

DTS configuration reference: `kernel/arch/arm/boot/dts/ido-evb3506-v1a-emmc.dtsi`

Driver reference: `kernel/drivers/rtc/rtc-hym8563.c`


```bash
	hym8563: hym8563@51 {
		status = "okay";
		compatible = "haoyu,hym8563";
		reg = <0x51>;
		#clock-cells = <0>;
		clock-frequency = <32768>;
		clock-output-names = "hym8563";
		pinctrl-names = "default";
		//pinctrl-0 = <&hym8563_int>;
		//interrupt-parent = <&gpio0>;
		//interrupts = <RK_PA0 IRQ_TYPE_LEVEL_LOW>;
		//wakeup-source;
	};
```

The RTC usage method under Linux is:

```bash
# Synchronize network time
$ ntpdate cn.pool.ntp.org

# View the current RTC date and time:
$ cat /sys/class/rtc/rtc0/date
2021-01-01

$ cat /sys/class/rtc/rtc0/time
17:18:14

$ View system time
$ date 
Wed Mar 12 18:46:59 CST 2025

# Set system time
$ date -s "2024-10-09 14:02:30"

# Adjust the RTC time to be consistent with the current system time
$ hwclock -w

# Get the current hardware RTC time (no significant deviation when reading after power-off and restart)
$ hwclock -r 
2024-10-09 14:02:35.945604+00:00

# Set the RTC time to the system time
hwclock --systohc
```

## 5.5 UART

#### Debug Port:

The debug serial port supports two baud rates: 115200 and 1500000; the default configuration is 1500000. To change the baud rate to 115200, do the following:

##### Modify the Kernel Print Baud Rate:

Take the emmc version as an example:

```bash
$ cd $sdk
$ vim kernel/arch/arm/boot/dts/ido-evb3506-v1a-emmc.dtsi
fiq_debugger: fiq-debugger {
                compatible = "rockchip,fiq-debugger";
                rockchip,serial-id = <0>;
                rockchip,wake-irq = <0>;
                rockchip,irq-mode-enable = <1>;
                rockchip,baudrate = <115200>;   /* Only 115200 and 1500000 */
                interrupts = <GIC_SPI 115 IRQ_TYPE_LEVEL_HIGH>;
        };
```

Modify `rockchip,baudrate = <115200>;`

##### Modify the Loader Print Baud Rate:

Modify the uart baudrate in `rkbin/tools/ddrbin_param.txt`:

```bash
$ cd $sdk
$ git diff rkbin/tools/ddrbin_param.txt 
diff --git a/rkbin/tools/ddrbin_param.txt b/rkbin/tools/ddrbin_param.txt
index 0dfdd3183..82ade7e7c 100644
--- a/rkbin/tools/ddrbin_param.txt
+++ b/rkbin/tools/ddrbin_param.txt
@@ -11,7 +11,7 @@ lp5_freq=
 
 uart id=
 uart iomux=
-uart baudrate=
+uart baudrate=115200
 
 sr_idle=
 pd_idle=
```

###### Regenerate the Loader:

```bash
$ cd $sdk
$ cd rkbin/tools/
$ chmod +x ddrbin_tool.py
$ ./ddrbin_tool.py  rk3506 ddrbin_param.txt ../bin/rk35/rk3506b_ddr_750MHz_v1.06.bin
```

Recompile U-Boot and Kernel:

```bash
./build.sh uboot
./build.sh kernel
```

After compilation is complete, update the loader, uboot, and kernel partitions.

#### Normal Serial Port:

##### DTS Configuration

```bash
&uart1 {
	status = "okay";
	pinctrl-names = "default";
	pinctrl-0 = <&rm_io15_uart1_tx &rm_io16_uart1_rx>;
};
```

After the serial port is configured, the corresponding software node for the hardware interface is:

```bash
UART1:   /dev/ttyS1
```

##### Send/Receive Test

You can use microcom to perform a serial port send/receive test. The command is as follows:

```bash
root@rk3506-buildroot:/# microcom -s 115200 /dev/ttyS1
```

**Note:** After the test is complete, press Ctrl+x to exit.

# 6 Development Cases

## 6.1 Qt5 Usage

For details, refer to:

Dorbox Path: `EVB3506/Linux/3.Development Manual/IDO-EVB3506-V1 EVB Qt Application Development Guide.pdf`

## 6.2 MQTT Usage

For details, refer to:

Dorbox Path: `EVB3506/Linux/3.Developmen Manual/IDO-EVB3506-V1 EVB MQTT Application Case.pdf`

## 6.3 GDB Usage

For details, refer to:

Dorbox Path: `EVB3506/Linux/3.Development Manual/IDO-EVB3506-V1 EVB GDB Development Guide.pdf`

## 6.4 Docker Usage

For details, refer to:

Dorbox Path: `EVB3506/Linux/3.Development Manual/IDO-EVB3506-V1 EVB Docker Installation and User Manual.pdf`

## 6.5 LVGL Usage

For details, refer to:

Dorbox Path: `EVB3506/Linux/3.Development Manual/IDO-EVB3506-V1 EVB LVGL Application Development Guide.pdf`

## 6.6 RT-Linux Usage

For details, refer to:

Dorbox Path: `EVB3506/Linux/3.Development Manual/IDO-EVB3506-V1 EVB RT-Linux User Manual.pdf`