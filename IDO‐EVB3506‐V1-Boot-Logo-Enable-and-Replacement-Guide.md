# 1. Modify the Board-Level Configuration File to Enable the Boot Logo

**Note**: Enabling the boot logo requires disabling fast boot.

Modify the `($SDK path)/device/rockchip/rk3506/rockchip_ido_evb3506_v1_*_*_*_defconfig` configuration file (the corresponding configuration file selected during `./build.sh lunch`). Here, `rockchip_ido_evb3506_v1_flash_rgb_1024x600_defconfig` is used as an example.

```bash
RK_ROOTFS_UBI=y
RK_ROOTFS_INSTALL_MODULES=y
RK_WIFIBT_CHIP="AP6256"
# RK_ROOTFS_LOG_GUARDIAN is not set
# Remove the rk3506_tb U-Boot configuration
RK_UBOOT_CFG_FRAGMENTS="rk3506b"
RK_UBOOT_SPL=y
RK_KERNEL_CFG="rk3506_defconfig"
RK_KERNEL_CFG_FRAGMENTS="rk3506-display.config"
RK_KERNEL_DTS_NAME="ido-evb3506-v1a-flash-rgb-1024x600"
RK_BOOT_COMPRESSED=y
# Use '#' to comment out 'RK_BOOT_FIT_ITS_NAME' and 'RK_RECOVERY_FIT_ITS_NAME'
#RK_BOOT_FIT_ITS_NAME="thunderboot.its"
#RK_RECOVERY_FIT_ITS_NAME="thunderboot4recovery.its"
RK_FLASH_SIZE=2048
RK_EXTRA_PARTITION_1_SRC="rk3506_oem"
RK_PARAMETER="parameter-flash.txt"
RK_USE_FIT_IMG=y

```

Modify `u-boot/configs/rk3506_defconfig` as follows:

```bash
CONFIG_BOOTDELAY=3
```

After the modification, U-Boot will wait 3 seconds before booting, and the logo will display normally, as shown below:

![Image](https://github.com/industio/evb3506/blob/main/img/IDO-EVB3506-V1%20Boot%20Logo%20Enable%20and%20Replacement%20Guide/image01.png)

After the modification, recompile the firmware and test it. The boot logo can be displayed normally.

```bash
./build.sh
```

# 2. Disable Cursor Blinking During Kernel Boot (Optional)

Modify the corresponding `($SDK path)/kernel-6.1/arch/arm/boot/dts/ido-evb3506-v1a-*.dtsi`. Different device tree files are used depending on the storage type: EMMC storage corresponds to `ido-evb3506-v1a-emmc.dtsi`, and NAND flash storage corresponds to `ido-evb3506-v1a-nand.dtsi`.

Here, `ido-evb3506-v1a-nand.dtsi` is used as an example. Add `fbcon=map:off` to the `bootargs` kernel boot parameters.

![Image](https://github.com/industio/evb3506/blob/main/img/IDO-EVB3506-V1%20Boot%20Logo%20Enable%20and%20Replacement%20Guide/image02.png)

After the modification, recompile the firmware and test it. The cursor on the kernel command line is disabled during boot.

```bash
./build.sh
```

# 3. Boot Logo Image Creation

## 3.1 Create the Image

Notes for creating the boot logo image:

- The image must be in BMP format.
- The image size must not exceed 4 MB.
- The maximum BMP bit depth is 32; setting it to 8 is recommended.
- The boot logo images are divided into the U-Boot logo (`($SDK path)/kernel-6.1/logo.bmp`) and the kernel logo (`($SDK path)/kernel-6.1/logo_kernel.bmp`).

## 3.2 Boot Logo Image Creation Tool

You can use a custom third-party tool or the recommended tool. The tool link is as follows:

[https://www.irfanview.com/](https://www.irfanview.com/)

## 3.3 Tool Usage Tutorial and Image Generation

1) After installation, open the IrfanView software and click `File -> Batch Conversion` in the upper left corner to open the image conversion window.

① Select the image(s) to be converted.

② Select the target format.

③ Check the advanced options configuration.

④ Modify other parameters.

![Image](https://github.com/industio/evb3506/blob/main/img/IDO-EVB3506-V1%20Boot%20Logo%20Enable%20and%20Replacement%20Guide/image03.png)

Note: The resolution must be set to less than or equal to the screen resolution.

Set the size and BMP bit depth, then click OK to complete the settings.

![Image](https://github.com/industio/evb3506/blob/main/img/IDO-EVB3506-V1%20Boot%20Logo%20Enable%20and%20Replacement%20Guide/image04.png)

![Image](https://github.com/industio/evb3506/blob/main/img/IDO-EVB3506-V1%20Boot%20Logo%20Enable%20and%20Replacement%20Guide/image05.png)

## 3.4 Replace the Boot Logo

Replace `logo.bmp` and `logo_kernel.bmp` in the `kernel-6.1` directory of the SDK source code.

## 3.5 Compile and Flash

```bash
./build.sh
```

## 3.6 Flash to the Development Board and Check the Effect

![Image](https://github.com/industio/evb3506/blob/main/img/IDO-EVB3506-V1%20Boot%20Logo%20Enable%20and%20Replacement%20Guide/image06.png)

# 4. EMMC Version Supports User-Space Logo Update

Copy the custom `logo.bmp` and `logo_kernel.bmp` to `/userdata`, then reboot the system:

```plain
mount /dev/mmcblk0p7 /userdata
cp logo.bmp logo_kernel.bmp /userdata
umount /userdata
reboot
```

After reboot, check whether the logo displayed on the screen corresponds to the `logo.bmp` and `logo_kernel.bmp` just copied to `/userdata`.

To restore, delete the logo images in `/userdata` and reboot again:

```plain
mount /dev/mmcblk0p7 /userdata
rm /userdata/logo.bmp /userdata/logo_kernel.bmp
umount /userdata
reboot
```