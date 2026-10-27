# 1. Installing the Standoff Screws and Antenna

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20EVB%20Getting%20Started%20Guide/image2.jpeg)

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20EVB%20Getting%20Started%20Guide/image3.jpeg)

# 2. Display Connection

## 2.1 Connecting a 4-inch MIPI Display

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20EVB%20Getting%20Started%20Guide/image4.png)

## 2.2 Connecting the 7-inch RGB Screen

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20EVB%20Getting%20Started%20Guide/image5.png)

# 3. Debug UART Connection

Use either Type-C debugging or USB-to-UART debugging, not both.

## 3.1 USB-to-UART Driver Installation

USB-to-UART module driver and driver installation video (Windows environment).

Dropbox: `EVB3506/Linux/4Softwareinformation/Tools/USB-CH340EDrive`

## 3.2 Type-C Debug Connection

Use a Type-A to Type-C **data cable**, connect one end to the host PC and the other directly to the EVB Type-C (`J24`) port, as shown below:

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20EVB%20Getting%20Started%20Guide/image6.jpeg)

After connecting, click Device Manager -> Ports on the host PC to view the detected port number, as shown below:

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20EVB%20Getting%20Started%20Guide/image7.jpeg)

## 3.3 USB-to-UART Connection

The connection between the debug UART (`J21`) and the USB-to-UART module is shown below:

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20EVB%20Getting%20Started%20Guide/image8.jpeg)

After connecting, click Device Manager -> Ports on the host PC to view the detected port number, as shown below:

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20EVB%20Getting%20Started%20Guide/image9.jpeg)

# 4. Power-On and Precautions

Rated voltage of the board: 12 V.

Current requirement: no less than 1 A.

**Note**：The board accepts a supply voltage range of DC 9 V-26 V.

Connect the power adapter through the `J2 DC-042` jack (2 mm inner diameter, 6 mm outer diameter).

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20EVB%20Getting%20Started%20Guide/image10.jpeg)

**Connect the power adapter through the J2 DC-042 jack (2 mm inner diameter, 6 mm outer diameter).**

1. After removing the board from the package, make sure there are no short circuits on the pins or elsewhere caused by transportation before applying power.

2. Electronic products are very sensitive to static electricity. Before handling the board, wear an anti-static wrist strap or gloves to discharge static electricity from your body.

3. Plug and unplug components only when power is off. Before connecting the power connector to the board, make sure the power supply is turned off to avoid damage to sensitive components caused by instantaneous power surges.

4. When connecting peripherals with cables, make sure the pin definitions of each peripheral match the board interfaces, to avoid short circuits and board damage caused by incorrect wire order.

5. When securing the board with screws, avoid deformation of the board that could cause an open circuit on the PCB or detachment of components.

6. When connecting peripherals such as USB devices or expansion sockets, observe the current limits.

7. When connecting serial ports and CAN ports, check whether the serial levels match, and avoid connecting UART to RS232 or RS485 levels. For UART/RS232, ensure RX-TX cross-connection. For RS485/CAN interfaces, observe A-A/B-B and H-H/L-L.

8. When selecting a power supply, make sure the voltage and current meet the power requirements of the board and peripherals.

9. When designing a complete product, consider heat dissipation and height restrictions of the board.

10. When the board is not in use, store it sealed in an anti-static mat or anti-static bag.

# 5. Debugging Tool Installation

## 5.1 Install a Debug Terminal Tool

To install MobaXterm (Windows environment), obtain it from the following path:

Dropbox: `EVB3506/Linux/4 Software information/Tools/Terminal debugging tool`

## 5.2 Install the ADB Tool

Obtain the ADB tool package from the following path:

Dropbox: `EVB3506/Linux/4 Software information/Tools/ADB tool`

For detailed usage of the ADB tool, refer to `readme.txt` in the archive.

# 6. Debugging Methods

**System account and password:**

**Buildroot system:** `root/123456`

**Ubuntu system:** `industio/123456`

## 6.1 Serial Debugging

Debugging can be performed through either USB-to-UART or Type-C (`J21`).

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20EVB%20Getting%20Started%20Guide/image11.jpeg)

1. Change Serial port to the COM port found in Device Manager.
2. Set Speed (bps) to `1500000`.
3. Click [OK], as shown below:

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20EVB%20Getting%20Started%20Guide/image12.jpeg)

The result is shown below:

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20EVB%20Getting%20Started%20Guide/image13.png)

## 6.2 ADB Debugging

### 6.2.1 Driver Installation

Windows 10/Windows 11 is recommended.

1. Driver Software `DriverAssitant_v5.11.zip`：

Dropbox：`EVB3506/Linux/4.Softwareinformation/Tools/RKdriver`

2. After downloading, first extract `DriverAssitant_v5.13.zip`, enter the extracted directory and double-click to run `DriverInstall.exe`, as shown below:

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20EVB%20Getting%20Started%20Guide/image14.png)

3. In the dialog, click `Driver Installation`, as shown below:

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20EVB%20Getting%20Started%20Guide/image15.png)

4. When the dialog reports that installation is complete, click [OK]; the completed driver installation is shown below:

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20EVB%20Getting%20Started%20Guide/image16.png)

### 6.2.2 ADB Test

1. Using a USB Type-A to Type-C data cable, connect the USB OTG port (`J1`, highlighted in the red box below) to a USB port on the PC, as shown below.

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20EVB%20Getting%20Started%20Guide/image17.jpeg)

2. Connect the power supply to the board. Once the system has booted, an Android Device will be recognized in Device Manager, as shown below.

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20EVB%20Getting%20Started%20Guide/image18.jpeg)

ADB logs in with the `root` account by default, as shown below.

buildroot：

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20EVB%20Getting%20Started%20Guide/image19.png)

ubuntu：

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20EVB%20Getting%20Started%20Guide/image20.png)

## 6.3 SSH Debugging

The mainboard supports SSH debugging. The system login credentials are:

- **buildroot system：** `root` / `123456`
- **Ubuntu system：** `industio` / `123456`

SSH debugging is shown below:

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20EVB%20Getting%20Started%20Guide/image21.jpeg)

# 7. Firmware Flashing

## 7.1 Rockchip Flashing Tool

1. Flashing tool: `RKDevTool_Release_v3.32.zip`, as shown below.

Dropbox: `EVB3506/Linux/4. Software information/Tools/RK burning tool`

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20EVB%20Getting%20Started%20Guide/image35.png)

2. Extract `RKDevTool_Release_v3.32.zip`, enter the extracted directory and double-click `RKDevTool.exe`, as shown below.

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20EVB%20Getting%20Started%20Guide/image22.png)

3. The flashing tool window opens on successful launch, as shown below.

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20EVB%20Getting%20Started%20Guide/image23.png)

## 7.2 Entering Flash Mode

There are three ways to enter flash mode; choose any one of them.

### 7.2.1 Loader Mode

**Note**：Loader mode requires that firmware has already been flashed to the board and that the firmware runs normally.

1. Disconnect the board from the power supply (9–26 V), as shown below.

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20EVB%20Getting%20Started%20Guide/image24.jpeg)

2. Connect one end of a USB Type-A to Type-C data cable to the host and the other end to the development board, as shown below.

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20EVB%20Getting%20Started%20Guide/image17.jpeg)

3. Press and hold the **RECOVERY** button on the board, as shown below.

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20EVB%20Getting%20Started%20Guide/image25.jpeg)

4. Connect the board to the power supply. After about two seconds, the flashing tool will report **"Found One LOADER Device"**, as shown below.

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20EVB%20Getting%20Started%20Guide/image26.png)

### 7.2.2 Command Mode

**Note**：Entering Loader mode requires that firmware has already been flashed to the board and that the firmware runs normally.

1. Connect one end of a USB Type-A to Type-C data cable to the host and the other end to the development board, as shown below.

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20EVB%20Getting%20Started%20Guide/image17.jpeg)

2. Connect the board to the power supply (9–26 V), as shown below.

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20EVB%20Getting%20Started%20Guide/image24.jpeg)

3. In the terminal, run `adb devices` to confirm that the device is connected, then run `adb reboot loader` to enter flash mode, as shown below.

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20EVB%20Getting%20Started%20Guide/image27.png)

### 7.2.3 Maskrom Mode

This is the method of last resort, used mainly when the system cannot boot and Loader mode cannot be entered.

1. Disconnect the board from the power supply.
2. Connect one end of a USB Type-A to Type-C data cable to the host and the other end to the development board, as shown below.

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20EVB%20Getting%20Started%20Guide/image17.jpeg)

3. Short the test points on the board and keep them shorted, as shown below.

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20EVB%20Getting%20Started%20Guide/image28.jpeg)

4. Connect the power supply to power up the board. Once the board is recognized, release the shorted test points; the tool will correctly report **"Found One MASKROM Device"**, as shown below.

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20EVB%20Getting%20Started%20Guide/image29.png)

## 7.3 Flashing Procedure

### 7.3.1 Selecting the Firmware

Click **Upgrade Firmware → Firmware** and select the firmware to be flashed, as shown below.

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20EVB%20Getting%20Started%20Guide/image30.png)

Select the firmware — a buildroot full-image firmware is used here as an example, as shown below.

**The corresponding netdisk firmware path is** `SDK Dropbox EVB3506/Linux/4.Softwareinformation/Firmware(Wholepackage)/Buildroot2024`

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20EVB%20Getting%20Started%20Guide/image31.jpeg)

### 7.3.2 Firmware Download

When the firmware is loaded the chip information is displayed; after confirming that the EVB and chip information match, click [Upgrade], as shown below:

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20EVB%20Getting%20Started%20Guide/image32.png)

When the download completes, a success message appears on the right. After the board finishes flashing, wait for the system to boot up and the tool will show at the bottom **"Found One ADB Device"**, indicating that flashing succeeded, as shown below:

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20EVB%20Getting%20Started%20Guide/image33.png)

### 7.3.3 Erase (Optional)

If flashing does not work with the methods above, try erasing the storage and flashing again.

Click [Advanced Function] and then [Erase All], as shown below:

![Image](https://github.com/industio/evb3506/blob/master/img/IDO-EVB3506-V1%20EVB%20Getting%20Started%20Guide/image34.png)

**Note**：Erase-and-flash clears data burned by the Rockchip programming tool, such as the SN and MAC address. Do not erase unless necessary!