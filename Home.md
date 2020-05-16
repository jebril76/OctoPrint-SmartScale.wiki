Welcome to the OctoPrint-SmartScale wiki!

# Everything provided here is to be used at your own risk! 
# Consider this as Work in Progress!

Youtube:
* [Get a first impression on Youtube here.](https://www.youtube.com/watch?v=lZznkP-F4qI)
* [Using the Scale with Octoprint](https://www.youtube.com/watch?v=36KKreMlCSU)
* [Video about the Octoprint Plugin](https://www.youtube.com/watch?v=9OWzhXeI2hA)
# BOM:
* 1 [Ikea 10.6l Drybox with Lid](https://user-images.githubusercontent.com/59363807/75049011-c0eae280-54c9-11ea-97be-e3f3b05aad90.JPG) 8€
* 1 [ESP8266 Wemos D1 Mini](https://user-images.githubusercontent.com/59363807/75026882-faa5f400-549d-11ea-9fa3-9ce022a568ee.jpg) 3€
* 1 [BME280 (5v - 4 Pin Version)](https://user-images.githubusercontent.com/59363807/75026886-fd084e00-549d-11ea-9481-0ccaa447f0a2.jpg) 3€
* 2 [Loadcells 5kg](https://user-images.githubusercontent.com/59363807/75026895-02659880-549e-11ea-84d5-6e0ca5cc7c51.jpg) 3€
* 1 [Hx711 Modul](https://user-images.githubusercontent.com/59363807/75026908-05608900-549e-11ea-89ba-dc2e16364a8a.jpg) 1€
* 1 [Ssd1306](https://user-images.githubusercontent.com/59363807/75026924-098ca680-549e-11ea-9db5-0d40f8165da6.jpg) 2,5€
* 4 [M5x20 Screws (Countersunk)](https://user-images.githubusercontent.com/59363807/75023904-ddbaf200-5498-11ea-91f4-ff9a1d5bb2b1.jpg)
* 6 [M4x20 Screws (Dome)](https://user-images.githubusercontent.com/59363807/75023904-ddbaf200-5498-11ea-91f4-ff9a1d5bb2b1.jpg)
* 2 [M4 Nuts](https://user-images.githubusercontent.com/59363807/75023904-ddbaf200-5498-11ea-91f4-ff9a1d5bb2b1.jpg)
* 4 [608 Bearings](https://user-images.githubusercontent.com/59363807/75023673-7dc44b80-5498-11ea-81a8-70493aba246b.jpg)
* 4 [M8 Locknuts](https://user-images.githubusercontent.com/59363807/75023673-7dc44b80-5498-11ea-81a8-70493aba246b.jpg)
* 1 [15cm M8 threaded Rod](https://user-images.githubusercontent.com/59363807/75023673-7dc44b80-5498-11ea-81a8-70493aba246b.jpg)
* 1 shielded USB-Cable (avoid unneeded length)

Optional: 
* [old inner tubing for a bike to insulate openings in the Box](https://user-images.githubusercontent.com/59363807/76076043-5bedbd00-5f9e-11ea-8d54-a060f9f4063b.jpg)
* Bowden Tube
* M6 Bowden Cuppler
* [3,3v high Relais](https://user-images.githubusercontent.com/59363807/75030480-80c53900-54a4-11ea-8a76-cb4bdc2f41ad.jpg) and  [Reptile Heaterpad 5w 14x14cm](https://user-images.githubusercontent.com/59363807/75027184-6be5a700-549e-11ea-8789-f1606a308b66.jpg) 2,5€ and 4€
* [USB Panel Mount Adapter](https://user-images.githubusercontent.com/59363807/75026948-127d7800-549e-11ea-8da2-ed879c446602.jpg) 3€ and shielded Male A to Male A USB-Cable.
* Powered USB-Hub.


# Printing:
* Head to [Thingiverse](https://www.thingiverse.com/thing:4174990) or [OnShape](https://cad.onshape.com/documents/92574ca3f956f4a961c4710c) and download the needed Stl-files.
* Print 2 [Arms](https://user-images.githubusercontent.com/59363807/75023000-56b94a00-5497-11ea-8219-29c98d862342.jpg), 1 [Base](https://user-images.githubusercontent.com/59363807/75022966-4c974b80-5497-11ea-8ce2-50ddeb61f763.jpg), 1 [Container Electronics](https://user-images.githubusercontent.com/59363807/75023873-d4318a00-5498-11ea-8778-9ec6426a7325.jpg) with [cover](https://user-images.githubusercontent.com/59363807/75023000-56b94a00-5497-11ea-8219-29c98d862342.jpg), 1 [Container Silica](https://user-images.githubusercontent.com/59363807/75023851-cda31280-5498-11ea-8b81-a4184d0fafac.jpg) with [cover](https://user-images.githubusercontent.com/59363807/75023000-56b94a00-5497-11ea-8219-29c98d862342.jpg).
* Print [Coil] of your choice (https://user-images.githubusercontent.com/59363807/75023651-74d37a00-5498-11ea-8660-f2d1ad904d0b.jpg).
* Print one Displayholder of your choice.
* Print one Filamentoutlet of your choice (If not included in your Displayholder).

# Assembly:
[Follow this Guide.](https://github.com/jebril76/OctoPrint-SmartScale/wiki/Assembly)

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
* Click "more" and paste the following link into the URL field:

[https://github.com/jebril76/OctoPrint-SmartScale/archive/master.zip](https://github.com/jebril76/OctoPrint-SmartScale/archive/master.zip)
* Click "Install".
* Click "Restart Octoprint now".

# Setting up Plugin:
* Measure the weight of your Coil with a regular Kitchenscale. (It should be around 180gr.)
* Head to SmartScale's Settings and save the correct Altitude, and Coilweight.
* Reopen the Settings and head to Calibration. 
* Follow the Instructions given there.
* Enter the specs of your Filament in the SmartScale-Tab and klick "Add Filament".


Hope you have fun building this and enjoy using it.

Inspired by [Gina Häußge](https://github.com/foosel), [dieki](https://github.com/dieki-n), [Walter Moorhouse](https://github.com/waltmoorhouse), threxi, [Outsourced Guru](https://github.com/OutsourcedGuru), [jneilliii](https://github.com/jneilliii), [FormerLurker](https://github.com/FormerLurker), [BSass](https://github.com/BSass) and many many more.

I will not ask you for a donation for my work. Instead i ask you to support Gina Häußge aka Foosel. Without her there would be no Octoprint. Thanks for your endless effort!