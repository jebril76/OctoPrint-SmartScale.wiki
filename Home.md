Welcome to the OctoPrint-SmartScale wiki!

# Everything provided here is to be used at your own risk! 
# Consider this as Work in Progress!

# BOM:
* 1 [ESP8266 Wemos D1 Mini](https://satkit.de/image/cache/catalog/products/wemos-d1-mini-nodemcu-wifi-esp8266-entwicklungsboard-iot-arduino-esp8266-arduino-7480-700x700.jpg) 3€
* 1 [BME280 (5v - 4 Pin Version)](https://cdn.shopify.com/s/files/1/1509/1638/products/gy-bme280-barometrischer-sensor-fur-temperatur-luftfeuchtigkeit-und-luftdruckaz-deliveryaz-delivery-23703958_x700.jpg?v=1573042356) 3€
* 2 [Loadcells 5kg](https://cdn.semaf.at/media/image/product/1982/md/load-cell-5kg.jpg) 3€
* 1 [Hx711 Modul](https://images-na.ssl-images-amazon.com/images/I/71o%2BzzWUG6L._SL1500_.jpg) 1€
* 1 [Ssd1306](https://i.ebayimg.com/images/g/ykEAAOSwrbJc3TVR/s-l1600.jpg) 2,5€
* 4 M5x20 Screws (Countersunk)
* 6 M4x20 Screws (Dome)
* 2 M4 Nuts
* 4 608 Bearings
* 4 M8 Locknuts
* 1 15cm M8 threaded Rod
* 1 USB-Cable

Optional: 
* 3,3v Relais and  [Reptile Heaterpad 5w 14x14cm](https://i.ebayimg.com/images/g/JzkAAOSwo61cuMUy/s-l400.jpg) 4€
* [USB Panel Monut Adapter](https://images-na.ssl-images-amazon.com/images/I/51%2B0qPugNXL._SL1024_.jpg) 3€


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