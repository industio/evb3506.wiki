# 1. Installing the Standoff Screws and Antenna

![Image](https://cdn.nlark.com/yuque/0/2025/png/21432105/1745743059777-eec1f626-8d76-423b-a623-5c46dc423b1a.png?x-oss-process=image%2Fcrop%2Cx_46%2Cy_90%2Cw_826%2Ch_432)

![Image](https://cdn.nlark.com/yuque/0/2025/png/21432105/1748503020456-88567de6-336d-4fff-8b8d-605fa84a290c.png)

# 2. Display Connection

## 2.1 Connecting a 4-inch MIPI Display

![Image](https://cdn.nlark.com/yuque/0/2026/png/68504033/1793011055487-e3925edd-0afd-4d6f-a010-9de0bf7d4d76.png)

## 2.2 Connecting the 7-inch RGB Screen

![Image](https://cdn.nlark.com/yuque/0/2026/png/68504033/1793011088558-977bd940-1305-4503-ab12-e17e57724745.png)

# 3. Debug UART Connection

Use either Type-C debugging or USB-to-UART debugging, not both.

## 3.1 USB-to-UART Driver Installation

USB-to-UART module driver and driver installation video (Windows environment).

Dropbox: `EVB3506/Linux/4Softwareinformation/Tools/USB-CH340EDrive`

## 3.2 Type-C Debug Connection

Use a Type-A to Type-C **data cable**, connect one end to the host PC and the other directly to the EVB Type-C (`J24`) port, as shown below:

![Image](https://cdn.nlark.com/yuque/0/2025/png/46744582/1744885472304-4ab6e4b8-b4f8-4c6e-a4da-dc6c9a9451df.png?x-oss-process=image%2Fcrop%2Cx_0%2Cy_26%2Cw_956%2Ch_516)

After connecting, click Device Manager -> Ports on the host PC to view the detected port number, as shown below:

![Image](https://cdn.nlark.com/yuque/0/2025/png/21432105/1745738074428-17e3b7d2-e520-4363-94d0-128bfdaacf69.png?x-oss-process=image%2Fcrop%2Cx_0%2Cy_0%2Cw_969%2Ch_337)

## 3.3 USB-to-UART Connection

The connection between the debug UART (`J21`) and the USB-to-UART module is shown below:

![Image](https://cdn.nlark.com/yuque/0/2025/png/46744582/1744876676116-5ef2cfb6-d706-40a0-aea1-833fe6224a94.png?x-oss-process=image%2Fcrop%2Cx_0%2Cy_0%2Cw_749%2Ch_623)

After connecting, click Device Manager -> Ports on the host PC to view the detected port number, as shown below:

![Image](https://cdn.nlark.com/yuque/0/2025/png/21432105/1745738237001-297e9ac1-ce63-4c8f-bdc3-6f56b2a0c7cc.png?x-oss-process=image%2Fcrop%2Cx_0%2Cy_0%2Cw_969%2Ch_339)

# 4. Power-On and Precautions

Rated voltage of the board: 12 V.

Current requirement: no less than 1 A.

**Note**：The board accepts a supply voltage range of DC 9 V-26 V.

Connect the power adapter through the `J2 DC-042` jack (2 mm inner diameter, 6 mm outer diameter).

![Image](https://cdn.nlark.com/yuque/0/2025/png/45354319/1744364973531-03586200-8f72-47f1-ab7d-887369bc29e7.png?x-oss-process=image%2Fcrop%2Cx_9%2Cy_12%2Cw_526%2Ch_388)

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

![Image](https://cdn.nlark.com/yuque/0/2025/png/21432105/1745739107992-f145375a-9c90-48ee-a906-b3bca8bf3567.png)

1. Change Serial port to the COM port found in Device Manager.
2. Set Speed (bps) to `1500000`.
3. Click [OK], as shown below:

![Image](https://cdn.nlark.com/yuque/0/2025/png/21432105/1745739161231-fc70db1b-ead6-4b65-862e-b6ea200b3827.png)

The result is shown below:

![Image](https://cdn.nlark.com/yuque/0/2025/png/43298885/1739253548618-27809a7b-3036-47e2-aa45-a207181fb5c0.png)

## 6.2 ADB Debugging

### 6.2.1 Driver Installation

Windows 10/Windows 11 is recommended.

1. Driver Software `DriverAssitant_v5.11.zip`：

Dropbox：`EVB3506/Linux/4.Softwareinformation/Tools/RKdriver`

2. After downloading, first extract `DriverAssitant_v5.13.zip`, enter the extracted directory and double-click to run `DriverInstall.exe`, as shown below:

![Image](https://cdn.nlark.com/yuque/0/2024/png/42921432/1713343738657-647f3ff7-09e7-49fd-91d9-eaef40058eba.png)

3. 弹窗点击【驱动安装】按钮，如下图所示：

![Image](https://cdn.nlark.com/yuque/0/2023/png/21776827/1691648039620-392ba2a2-0124-4e57-a557-e56c1ded6fc9.png)

4. When the dialog reports that installation is complete, click [OK]; the completed driver installation is shown below:

![Image](https://cdn.nlark.com/yuque/0/2023/png/21776827/1691648109622-e058d41d-e040-4b3c-9553-2c452b8f9735.png?x-oss-process=image%2Fcrop%2Cx_19%2Cy_1%2Cw_565%2Ch_227)

### 6.2.2 ADB Test

1. Using a USB Type-A to Type-C data cable, connect the USB OTG port (`J1`, highlighted in the red box below) to a USB port on the PC, as shown below.

![Image](https://cdn.nlark.com/yuque/0/2025/png/45354319/1744631480984-c1ee12b1-211f-4c32-936b-2de05319b8a4.png)

2. Connect the power supply to the board. Once the system has booted, an Android Device will be recognized in Device Manager, as shown below.

![Image](https://cdn.nlark.com/yuque/0/2024/png/42921432/1713149117596-a8e29907-9ed3-4788-909b-4538cb3b089b.png)

ADB logs in with the `root` account by default, as shown below.

buildroot：

![Image](https://cdn.nlark.com/yuque/0/2025/png/43298885/1739253685033-44adf869-de41-4b43-8a77-c7e424c2a2bf.png)

ubuntu：

![Image](https://cdn.nlark.com/yuque/0/2025/png/43298885/1744353136316-06a94142-70de-4697-9b22-b5828e403679.png)

## 6.3 SSH Debugging

The mainboard supports SSH debugging. The system login credentials are:

- **buildroot system：** `root` / `123456`
- **Ubuntu system：** `industio` / `123456`

SSH debugging is shown below:

![Image](https://cdn.nlark.com/yuque/0/2025/png/43298885/1739604159329-d2c9a474-84f8-4436-8eeb-fb8b21fcd677.png)

# 7. Firmware Flashing

## 7.1 Rockchip Flashing Tool

1. Flashing tool: `RKDevTool_Release_v3.32.zip`, as shown below.

Dropbox: `EVB3506/Linux/4. Software information/Tools/RK burning tool`

![Image](https://cdn.nlark.com/yuque/0/2026/png/68504033/1793064767073-ab4a80de-2bbf-4c1a-9f6c-22465d594824.png)

2. Extract `RKDevTool_Release_v3.32.zip`, enter the extracted directory and double-click `RKDevTool.exe`, as shown below.

![Image](https://cdn.nlark.com/yuque/0/2024/png/42921432/1713343800463-6e067172-370b-45e9-b14f-699881f15762.png)

3. The flashing tool window opens on successful launch, as shown below.

![Image](https://cdn.nlark.com/yuque/0/2026/png/68504033/1793066865162-f05dbf56-7575-467c-9879-f8e3d4bf4ed4.png)

## 7.2 Entering Flash Mode

There are three ways to enter flash mode; choose any one of them.

### 7.2.1 Loader Mode

**Note**：Loader mode requires that firmware has already been flashed to the board and that the firmware runs normally.

1. Disconnect the board from the power supply (9–26 V), as shown below.

![Image](https://cdn.nlark.com/yuque/0/2025/png/45354319/1744364973531-03586200-8f72-47f1-ab7d-887369bc29e7.png)

2. Connect one end of a USB Type-A to Type-C data cable to the host and the other end to the development board, as shown below.

![Image](https://cdn.nlark.com/yuque/0/2025/png/45354319/1744631512001-773bec56-51de-4d9d-8c2c-d134a2846ee7.png)

3. Press and hold the **RECOVERY** button on the board, as shown below.

![Image](https://cdn.nlark.com/yuque/0/2025/png/45354319/1744365061779-00a44cfc-d8e7-4f5b-8f48-d85eeeeab38b.png)

4. Connect the board to the power supply. After about two seconds, the flashing tool will report **"Found One LOADER Device"**, as shown below.

![Image](https://cdn.nlark.com/yuque/0/2026/png/68504033/1793067064854-9d8e5fc3-7e27-4176-a8d9-9d66d7a4f23a.png)

### 7.2.2 Command Mode

**Note**：Entering Loader mode requires that firmware has already been flashed to the board and that the firmware runs normally.

1. Connect one end of a USB Type-A to Type-C data cable to the host and the other end to the development board, as shown below.

![Image](https://cdn.nlark.com/yuque/0/2025/png/45354319/1744631512001-773bec56-51de-4d9d-8c2c-d134a2846ee7.png)

2. Connect the board to the power supply (9–26 V), as shown below.

![Image](https://cdn.nlark.com/yuque/0/2025/png/45354319/1744364973531-03586200-8f72-47f1-ab7d-887369bc29e7.png)

3. In the terminal, run `adb devices` to confirm that the device is connected, then run `adb reboot loader` to enter flash mode, as shown below.

![Image](https://cdn.nlark.com/yuque/0/2025/png/46375267/1742549149947-99926865-a73b-4c56-8138-83e6952d3129.png)

### 7.2.3 Maskrom Mode

This is the method of last resort, used mainly when the system cannot boot and Loader mode cannot be entered.

1. Disconnect the board from the power supply.
2. Connect one end of a USB Type-A to Type-C data cable to the host and the other end to the development board, as shown below.

![Image](https://cdn.nlark.com/yuque/0/2025/png/45354319/1744631515481-66bf8ee4-3736-4fa0-9241-0a395431060a.png)

3. Short the test points on the board and keep them shorted, as shown below.

![Image](https://cdn.nlark.com/yuque/0/2025/png/49962465/1744274083296-43798b09-c071-4dff-9633-b57ae7423708.png)

4. Connect the power supply to power up the board. Once the board is recognized, release the shorted test points; the tool will correctly report **"Found One MASKROM Device"**, as shown below.

![Image](https://cdn.nlark.com/yuque/0/2026/png/68504033/1793067206811-e9e3315e-b981-43d3-9cf1-d48508be7d7d.png)

## 7.3 Flashing Procedure

### 7.3.1 Selecting the Firmware

Click **Upgrade Firmware → Firmware** and select the firmware to be flashed, as shown below.

![Image](https://cdn.nlark.com/yuque/0/2026/png/68504033/1793067508464-0eee68ff-74de-4f64-b9c6-99614336735a.png)

Select the firmware — a buildroot full-image firmware is used here as an example, as shown below.

**The corresponding netdisk firmware path is** `SDK Dropbox EVB3506/Linux/4.Softwareinformation/Firmware(Wholepackage)/Buildroot2024`

![Image](https://cdn.nlark.com/yuque/0/2025/png/46375267/1740993844240-0f904957-c28c-49d1-9e07-064efa1fb284.png)

### 7.3.2 Firmware Download

When the firmware is loaded the chip information is displayed; after confirming that the EVB and chip information match, click [Upgrade], as shown below:

![Image](https://cdn.nlark.com/yuque/0/2026/png/68504033/1793067538230-69783abb-f836-43b4-80e4-353f1f9a802a.png)

When the download completes, a success message appears on the right. After the board finishes flashing, wait for the system to boot up and the tool will show at the bottom **"Found One ADB Device"**, indicating that flashing succeeded, as shown below:

![Image](https://cdn.nlark.com/yuque/0/2026/png/68504033/1793067550887-a2d78b42-de13-41f5-8548-8588b9af4362.png)

### 7.3.3 Erase (Optional)

If flashing does not work with the methods above, try erasing the storage and flashing again.

Click [Advanced Function] and then [Erase All], as shown below:

![Image](https://cdn.nlark.com/yuque/0/2026/png/68504033/1793067575767-60ff5e54-beb0-4459-9f04-56c08ca49ec9.png)

**Note**：Erase-and-flash clears data burned by the Rockchip programming tool, such as the SN and MAC address. Do not erase unless necessary!