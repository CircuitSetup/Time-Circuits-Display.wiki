**As of 10/1/21, the ESP32 comes programmed with the control board**

For the TCD to operate, you must compile the software, and program the ESP32 dev module. You can use you own or the one that comes in the kit. If you're familiar with the Arduino IDE or PlatformIO, this process is fairly simple.

**First, download the repository. This can be done by [downloading the Zip file, and extracting](https://github.com/CircuitSetup/Time-Circuits-Display/archive/refs/heads/master.zip) or [opening in Github Desktop](x-github-client://openRepo/https://github.com/CircuitSetup/Time-Circuits-Display)**

## If using the Arduino IDE:
1. Navigate to the /Software/src folder
1. Open timecircuits.ino 
1. You will be asked to create a folder - click yes, then _Sketch > Show Sketch Folder_, and copy the other files from _Software/src_ into _Software/src/timecircuits/_
1. If you don't already have the [ESP32 Arduino framework](https://github.com/espressif/arduino-esp32) installed:
   1. Go to _File > Preferences_ 
   1. Add the URL _https://dl.espressif.com/dl/package_esp32_dev_index.json_ to _Additional Boards Manager URLs_
   1. Go to _Tools > Board > Boards Manager_, then search for _ESP32_, and install the latest version by Espressif Systems
1. Go to _Tools > Manage Libraries_
1. Search and install the following libraries:
   1. [OneButton](https://github.com/mathertel/OneButton)
   1. [ESP8266Audio](https://github.com/earlephilhower/ESP8266Audio)
   1. [RTClib (Adafruit)](https://github.com/adafruit/RTClib)
   1. [WifiManager (tzapu, tablatronix - not the alpha version, at least v0.16)](https://github.com/tzapu/WiFiManager)
   1. [Keypad (Mark Stanley, Alexander Brevig)](https://github.com/Chris--A/Keypad)
   1. [Keypad_I2C from this repository](https://github.com/joeyoung/arduino_keypads/tree/master/Keypad_I2C) - you will need to download Keypad_I2C.cpp & .h and put them in a folder under _C:\Users\-user-\Documents\Arduino\libraries\Keypad_I2C\_

#### Compiling and uploading
1. Make sure _ESP32 Dev Module_ is selected under _Tools > Board_
2. Connect the ESP32 to your computer via USB cable, and make sure the correct COM port is selected under _Tools > Port_
3. Click the upload arrow in the upper left to compile and upload the software

**To program the ESP32 that comes with the kit, you must hold down the IO0 (right button) on the module while "____....____" is displayed in the upload window.**

#### Uploading the sounds
For this you will need the ESP32 Sketch Data upload tool. [There is a great tutorial on how to install this here.](https://randomnerdtutorials.com/install-esp32-filesystem-uploader-arduino-ide/)

Once you have it installed, go to _Tools > ESP32 Sketch Data Upload_, and the sounds in the Data folder of the repository will be uploaded to the ESP32

## If using PlatformIO/Visual Studio:
1. Install [Visual Studio Code](https://code.visualstudio.com/) if you haven't already.
1. Install the [PlatformIO IDE extension](https://marketplace.visualstudio.com/items?itemName=platformio.platformio-ide)
1. Make sure you have the Espressif 32 platform installed - Go to _PIO Home (House icon in the lower left blue toolbar) > Platforms_, and search for _Espressif 32_ - install it if necessary
1. Open platformio.ini under /Software/src - this should open the project in PlatformIO
1. Make sure your ESP32 Dev Module is connected to your computer via USB
1. Change _upload_port =_ to the COM port of the ESP32, if needed
1. Compile and upload the software by clicking the right arrow in the bottom PlatformIO menu, or _General > Upload_ from the left PlatformIO menu

**To program the ESP32 that comes with the kit, you must hold down the IO0 (right button) on the module while "____....____" is displayed in the upload window.**

If you get any compile errors, make sure that the proper library dependencies are loaded by referencing what is listed in the platformio.ini and going to _PIO Home > Libraries_

#### Uploading the sounds
1. Click on the PlatformIO icon in the left menu
1. Under _Platform_, click on _Upload Filesystem Image_
1. The sound files will upload to the ESP32

## Upgrading from v1.0
1. Download the latest .bin file available in the repository
1. Open the web config portal by entering the IP address of the TCD in a web browser. If the TCD is not connected to WiFi, [see the instructions here](https://github.com/CircuitSetup/Time-Circuits-Display/wiki/WiFi-Connection-&-TCD-Settings#connecting-to-your-wifi-network).
1. Go to "Update"
1. Select the .bin file downloaded in the first step
1. Click "Update" to load the new firmware

### Loading new sound files
1. Copy all the files in the "data" folder to the root folder of a fresh FAT32 formatted SD card, 
1. Insert this card into the device
1. Install them through the keypad menu or the web settings interface
    1. For the keypad menu - hold down the enter button, then press it until you reach "INSTALL AUDIO FILES"
    1. For the web config portal - it will show an "Audio file installation" option at the bottom of the "Setup" page Write "COPY" into the empty text field, and click on "Save". 
    1. Note that the exact and complete contents of the data folder must be found on the SD card during boot for these menu items to appear
1. The device will then copy all the default audio files from the SD to its internal flash file system. The SD can (and should) be removed afterwards.