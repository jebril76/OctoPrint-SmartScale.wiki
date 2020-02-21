Welcome to the OctoPrint-SmartScale wiki!

# Everything provided here is to be used at your own risk! 
# Consider this as Work in Progress!

# BOM:
* 1 ESP8266 Wemos D1 Mini
* 1 BME280 (4 Pin Version)
* 2 Loadcells 5kg
* 1 Hx711 Modul
* 1 Ssd1306
* 4 M5x20 Screws (Countersunk)
* 6 M4x20 Screws (Dome)
* 2 M4 Nuts
* 4 608 Bearings
* 4 M8 Locknuts
* 1 15cm M8 threaded Rod
* 1 USB-Cable

Optional: 
* 3,3v Relais and  [Reptile Heaterpad 5w 14x14cm](https://i.ebayimg.com/images/g/JzkAAOSwo61cuMUy/s-l400.jpg)
* [USB Panel Monut Adapter](https://www.google.com/url?sa=i&url=https%3A%2F%2Fwww.amazon.de%2FWasserdichte-Steckdose-Au%25C3%259Fenbereich-USB-Buchse-Connector%2Fdp%2FB07ZP3S351&psig=AOvVaw155yZKUM316vD9hJzAb700&ust=1582365769473000&source=images&cd=vfe&ved=0CAIQjRxqFwoTCOCNnN6y4ucCFQAAAAAdAAAAABAD)
# Printing:
* Head to [Thingiverse]() and download the Zipfile.
* Print 2 Arms, 1 Base, 1 Container Electronics with cover, 1 Container Silica with cover.
* Print one Displayholder of your choice.
* Print one Filamentoutlet of your choice (If not included in your Displayholder).
* Build Scale like shown on the Pictures.

# Wiring:
Wire everything up like shown in the following diagram:
![](https://user-images.githubusercontent.com/59363807/74954776-eca39500-5403-11ea-8fd2-4c057d919443.JPG)

Skip the Relais and Heater if you don't have one.

# Flash:
* Disconnect all unneeded USB-Devices and plugin the Wemos to your pc.
* Download the latest asset (zip) provided on this [Repository](https://github.com/Jebril76/SmartScale_USB/releases).
* Extract the firmware.bin.
* Download the lastest asset (zip) provided on this [Repository](https://github.com/letscontrolit/ESPEasy/releases).
* Extract esptool.exe and flashESP8266.exe to the directory with the binfile and start FlashESP8266.exe.
* Select the firmware.bin file and the COM-Port that your Wemos is connected to. (If unsure check this [Video](https://www.youtube.com/watch?v=VGW2dCGNBD0)).
* Press Flash and wait till finished.

# Octoprint Plugin:
* Start Octoprint and open the Pluginmanager. 
* Click "mode" and paste this Link into the URL field. 
* Click "Install".
* Click "Restart Octoprint now".

# Setting up Plugin:
* Measure the weight of your Coil with a regular Kitchenscale. (It should be around 180gr.)
* Head to SmartScale's Settings and save the correct Altitude, and Coilweight.
* Reopen the Settings and head to Calibration. 
* Follow the Instructions given there.


Hope you had fun building this and enjoy using it.

I will not ask you for a donation for my work. Instead i ask you to support Gina Häußge aka Foosel. Without here there would be no Octoprint. Thanks for your endless effort!