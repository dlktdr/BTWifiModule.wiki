Welcome to the BTWifiModule wiki! Below is how to flash the code

# How to Flash

## Download the firmware
Choose Actions

![ClickActions](https://user-images.githubusercontent.com/281145/174525031-1d476a13-5fc1-4473-b15f-cc3688a7707d.png)

Choose the Commit to Test - Can pick most recent if unsure - **Make sure there is a Green Check box** meaning it compiled successfully or there will be no artifacts to download

![SelectCommit](https://user-images.githubusercontent.com/281145/174525077-0a64b6ce-871a-447e-b5fb-49a943566142.png)

Choose to Download the Artifacts - This is the binaries for all supported boards
![downloadartifacts](https://user-images.githubusercontent.com/281145/174525084-8c7bd6b3-6191-4963-9787-2cb33d941209.png)

## Flashing Method 1 - Use ESPHome-Flasher

You can download it here https://github.com/esphome/esphome-flasher/releases grab the most recent release.

Pretty straight forward in this app, pick your port. Select the firmware.bin file and click go.

## Flashing Method 2 - ESP Flash Tool
Download ESP Flash Tool https://www.espressif.com/sites/default/files/tools/flash_download_tool_3.9.2.zip

Open in develop mode,
**Choose the Correct ChipType here**
* Pico and Wroom Boards - Choose **ESP32**
* C3Mini Boards - Choose **ESP32C3**

![image](https://user-images.githubusercontent.com/281145/174526548-1bb3170d-4e0a-4904-9fbf-1c3d7cfcc2ee.png)

Setup like the following photo,
* **Pick the correct subfolder from Artifacts .zip file for your board.** Shown here with the C3Mini
* Change the COM port to the correct one for your board.
* If you get programming errors try a lower baud rate e.g. 460800
* If it won't start try holding the boot button. Press the EN/Reset button once. Then release the boot and try again. This should put it into bootloader mode

![espflashdownloadtool](https://user-images.githubusercontent.com/281145/174525237-e97584cd-a2dc-4b25-aa93-3d176ea0a46a.png)

Choose Start.

## Testing
You can open the COM port in a terminal of your choice you should see some debugging output.

Port settings are,
* Baud 115200
* DataBits 8
* Parity None
* StopBits 1
* FlowControl None

![image](https://user-images.githubusercontent.com/281145/174525732-f0716087-a2da-4514-8960-66c9c310c49e.png)

