Welcome to the OctoPrint-SmartScale wiki!

BOM for the SmartScale:
* 1 ESP8266 Wemos D1 Mini
* 1 BME280 (4 Pin Version)
* 2 Loadcells 5kg
* 1 Hx711 Modul
* 1 Ssd1306

Optional: 
* 3,3v Relais and 5w Reptile Heatingpad (14x14cm)

Wire everything up like shown in the following diagram:
![](https://user-images.githubusercontent.com/59363807/74954776-eca39500-5403-11ea-8fd2-4c057d919443.JPG)

Skip the Relais and Heater if you don't have one.

Flash the Wemos via USB:
Disconnect all unneeded USB-Devices and plugin the Wemos.
Download the latest Zipfile provided on this [Repository](https://github.com/Jebril76/SmartScale_USB/releases).
Extract the firmware.bin.
Download the lastest Zipfile provided on this [Repository](https://github.com/letscontrolit/ESPEasy/releases).
Extract esptool.exe and flashESP8266.exe to the directory with the Binfile and start FlashESP8266.exe.

Start Flashesp8266.com, select the firmware.bin file and the COM-Port that your Wemos is connected to.
(If unsure check this [Video](https://www.youtube.com/watch?v=VGW2dCGNBD0)).
Press Flash and wait till finished.


