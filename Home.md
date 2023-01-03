# ESP32-TUX Documentation!
_ESP32-TUX - A Touch UX template to get you started._

## Currently Supported Devices 

| Devices   | WT32-SC01  | WT32-SC01+ | ESP32S3SPI35 | ESP32S335D
|:---------  |:-----------:|:----------:|:--------:|:-----------:
|Manufacturer|Wireless-Tag|Wireless-Tag|Makerfabs|Makerfabs
|MCU   |ESP32|ESP32-S3   |ESP32-S3    | ESP32-S3
|Display Size | 3.5" |3.5"  |3.5"  |3.5" 
|Resolution|480x320|480x320|480x320|480x320
|Display Controller|ST7796|ST7796UI|ILI9488|ILI9488
|Display Interface|SPI|8Bit Parallel|SPI|16Bit Parallel
|Touch Controller|FT5x06|FT5x06|FT5x06|FT5x06
|Flash Size |4MB|8MB|16MB|16MB
|PSRAM Size |4MB|2MB|2MB|2MB
|Wi-Fi|Yes|Yes|Yes|Yes
|Bluetooth|BT/BLE 4.x|BLE 5.x|BLE 5.x|BLE 5.x
|SD CARD |No|Yes|Yes|Yes
|OTG |No|Yes|Yes|Yes
|Datasheet|[PDF](datasheet/WT32-SC01_ESP32.pdf)|[PDF](datasheet/WT32-SC01_Plus_ESP32-S3.pdf)|[PDF](datasheet/Makerfabs-ESP32S3SPI35.PDF)|[PDF](datasheet/Makerfabs-ESP32S335D.pdf)
|Purchase Link|[BUY](https://bit.ly/wt32-sc01)|[BUY](https://bit.ly/wt32-sc01-plus)|[BUY](https://bit.ly/ESP32S3SPI35)|[BUY](https://bit.ly/ESP32S335D)
> Flash & PSRAM specifications are as per what I received.
This project uses `ESP-IDF 5.0` which is the official Espressif SDK.
## How to install ESP-IDF
There are different ways to install ESP-IDF explained [here](https://docs.espressif.com/projects/esp-idf/en/release-v5.0/esp32/get-started/index.html#installation) for Windows, Linux and Mac
1. Through VS Code IDF extension
2. Install ESP-IDF manually and then once VS Code IDF extension is installed, it will automatically configure the paths from the extension configuration page.
3. Clone the `IDF 5.0 release` branch version of the [IDF Github repo](https://github.com/espressif/esp-idf) - only for experts.

Drivers for devices are also installed automatically by the IDF installer.  
On Windows, make sure to install `Windows Terminal` from the Store for convenience.  

IDF installer will automatically create a shortcut in the Start menu.   
![image](https://user-images.githubusercontent.com/53081362/210379089-e8cb1226-57fe-47b0-93bc-eabf95acfdd6.png)

If `Windows Terminal` is installed, then an entry for IDF will be there as well.  
![image](https://user-images.githubusercontent.com/53081362/210389999-506064ec-ede5-482b-839a-c903e9fac343.png)





## Getting Started
**Open `IDF Terminal`**
- If IDF was installed through IDF VS Code Extension: Click on the bottom bar in VS Code to open IDF Terminal.
- If IDF was installed manually: Open IDF Terminal from shortcut menu.   
_The above method is required to make sure the environment variables required for ESP-IDF are setup for compile, flashing etc_

## Device Configuration
Device Configuration using `idf.py menuconfig`
![image](https://user-images.githubusercontent.com/6856673/209997757-21437d0e-c3b9-4fec-b349-2ec07e31e809.png)

### WT32-SC01 [ESP32]
```bash
# Configure device settings
idf.py menuconfig


# Navigate to `ESP32-TUX Configuration > Device Config > Select the device`
# Select Wireless-Tag WT32-SC01 from the device list
# Change `partitons/partition-8MB.csv` to `partitons/partition-4MB.csv` if your device came with 4MB Flash.
```


Device selection needs to be done from `menuconfig` and it will create `sdkconfig` file which will merge the content of device specific defaults in the root folder + the ones IDF has with additional configuration related to ESP32-TUX application.

```bash
# Build the firmware
idf.py build
```

```bash
# Flash the firmware and monitor serial output
idf.py -p <YOUR-SERIAL-PORT> flash monitor
```



### WT32-SC01 Plus [ESP32-S3]
_work in progress_

### ESP32S3SPI35 [ESP32-S3]
_work in progress_

### ESP32S335D [ESP32-S3]
_work in progress_





_Thanks to [Zachary Vorhies](https://github.com/zackees) for his doc contributions_