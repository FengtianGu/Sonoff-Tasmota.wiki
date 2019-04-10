# minitiger Touch Light Switch

**WORK IN PROGRESS!!!**

This is a cheap Sonoff T1 clone. Available with 1/2/3 channels.

# Device Features
* ESP8285 micro
* Blue status LED (micro controlled)
* Separate touch IC controlled switch status indicators (blue and red)

#Aliexpress
[Click](https://www.aliexpress.com/item/EU-UK-1-2-3-Gang-eWelink-Touch-Light-Smart-Switch-WiFi-Wall-Switch-With-Alexa/32916836771.html?spm=a2g0s.9042311.0.0.27424c4dtwJjoV)

# Images
![Front](https://i.ibb.co/fGxR0CJ/IMG-20190410-153939.jpg)
![Back](https://i.ibb.co/6wmcNyx/IMG-20190410-153953.jpg)
![Identification Number](https://i.ibb.co/FsVTDz5/IMG-20190410-173922.jpg)
![Soldering layout](https://i.ibb.co/ZLt9WG1/IMG-20190410-173942.jpg)

# Flashing
This board can be flashed with vanilla sonoff-tasmota. I used esptool on linux to upload the firmware.

## Programming mode:

Short GPIO0 to GND, as with all boards.

If you have successfully put the micro into programming mode the LED does not light up!

# Reference
https://github.com/EphemeralPersistence/Sonoff-Tasmota/wiki