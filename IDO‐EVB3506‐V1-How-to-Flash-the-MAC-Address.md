# 1. Install the Flashing Tool

Obtain the tool from the following path:

Drobox path: `EVB3506/Linux/4. Software information/Tools/RK Serial Number Writing Tool`

After extracting `RKDevInfoWriteTool` on the PC, enter the extracted directory and double-click `RKDevInfoWriteTool.exe`. Follow the prompts to install it.

After installation, open the flashing tool:

![Image](https://github.com/industio/evb3506/blob/main/img/IDO-EVB3506-V1%20How%20to%20Flash%20the%20MAC%20Address/image02.png)

# 2. Configure the Flashing Tool

Click the **Settings** button:

![Image](https://github.com/industio/evb3506/blob/main/img/IDO-EVB3506-V1%20How%20to%20Flash%20the%20MAC%20Address/image03.png)

In the pop-up window, select the **LAN MAC** tab:

![Image](https://github.com/industio/evb3506/blob/main/img/IDO-EVB3506-V1%20How%20to%20Flash%20the%20MAC%20Address/image10.png)

Check **Multi LAN MAC** -> click the **MAC0** button, check **Enable**, and choose the **Auto** mode:

![Image](https://github.com/industio/evb3506/blob/main/img/IDO-EVB3506-V1%20How%20to%20Flash%20the%20MAC%20Address/image04.png)

Then fill in the starting MAC address, prefix, and count:

![Image](https://github.com/industio/evb3506/blob/main/img/IDO-EVB3506-V1%20How%20to%20Flash%20the%20MAC%20Address/image05.png)

Click the **MAC1** button, check **Enable**, and choose the **Auto** mode:

![Image](https://github.com/industio/evb3506/blob/main/img/IDO-EVB3506-V1%20How%20to%20Flash%20the%20MAC%20Address/image06.png)

Then fill in the starting MAC address, prefix, and count:

![Image](https://github.com/industio/evb3506/blob/main/img/IDO-EVB3506-V1%20How%20to%20Flash%20the%20MAC%20Address/image07.png)

Finally, click **Save**.

**Note:** The MAC address configured for MAC0 will be flashed to the `eth1` network interface in the system; the MAC address configured for MAC1 will be flashed to the `eth0` network interface in the system.

# 3. Start Flashing

Put the mainboard into Loader mode, then click the **Write** button to flash the MAC address:

![Image](https://github.com/industio/evb3506/blob/main/img/IDO-EVB3506-V1%20How%20to%20Flash%20the%20MAC%20Address/image08.png)

![Image](https://github.com/industio/evb3506/blob/main/img/IDO-EVB3506-V1%20How%20to%20Flash%20the%20MAC%20Address/image09.png)
