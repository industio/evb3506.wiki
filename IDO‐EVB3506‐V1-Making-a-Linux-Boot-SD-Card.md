# 1. Download the Creation Tool

The SD boot card is created using **SDDiskTool**. Obtain the tool from the following Drobox path:

Drobox Path at EVB3506/Linux/4. Software information/Tools/SD Disk Tool

# 2. Create the SD Boot Card

Before creation, connect the SD card to the computer.

Extract `SDDiskTool_v1.78.zip` and enter the extracted directory. Double-click to run `SD_Firmware_Tool.exe`:

![Image](https://github.com/industio/evb3506/blob/main/img/IDO-EVB3506-V1%20Making%20a%20Linux%20Boot%20SD%20Card/image02.png)

Check the **SD Boot** option and click the **Firmware** button to select the firmware to be flashed:

![Image](https://github.com/industio/evb3506/blob/main/img/IDO-EVB3506-V1%20Making%20a%20Linux%20Boot%20SD%20Card/image03.png)

After selecting the firmware, click the **Create** button to start flashing the firmware:

![Image](https://github.com/industio/evb3506/blob/main/img/IDO-EVB3506-V1%20Making%20a%20Linux%20Boot%20SD%20Card/image04.png)

Select **Yes**:

![Image](https://github.com/industio/evb3506/blob/main/img/IDO-EVB3506-V1%20Making%20a%20Linux%20Boot%20SD%20Card/image05.png)

After flashing is complete, a **"Creating upgrade disk ok."** dialog box pops up. Click **OK**:

![Image](https://github.com/industio/evb3506/blob/main/img/IDO-EVB3506-V1%20Making%20a%20Linux%20Boot%20SD%20Card/image06.png)

Remove the SD card from the computer and close the `SD_Firmware_Tool` software.

# 3. Boot from the SD Card

Insert the created SD boot card into the SD card slot on the mainboard. After the mainboard is powered on, it can boot from the SD card.