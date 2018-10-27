## Tuya Dimmer

The Tuya Dimmer is usually a 1 gang dimmer that dims mains voltage to various lighting types; incandescent, CFL, and LED.  Consult the specific device for what type of bulbs and capacity it supports as well as the bulbs themselves to verify they support dimming.

As of version 6.2.1.16 Tuya Dimmer support was added as a device type.  There are several Tuya Dimmer variants by various manufacturer.  

### Oittm, Moes, etc US variants

Video Flashing and Setup Guide - https://www.youtube.com/watch?v=fyxxk2NrKG8

Product Links:

Oittm - https://www.amazon.com/gp/product/B07D127YL5

Moes - https://www.amazon.com/gp/product/B07DRG19S6


#### Flashing and GPIO Pins

The Tuya module uses is a standard TYWE3S.  Once the switch is carefully popped open you will need to remove the ribbon cables for flashing and ease of soldering.  An easy soldering method is to take several dupont style jumper wires, cut one end off, and apply a bit of solder to each stripped end.  This will keep the wire flexible and prevent any circuit board pads from ripping off like seen in pictures using male jumper pins.  Apply a bit of solder to each pad necessary to flash (do not get them backwards, double check your pin outs).  Once the wire and pad have solder simple put the two together and apply a bit of heat and they will pull together.  

![tywe3s_3](https://user-images.githubusercontent.com/3240875/43324698-669affd6-917a-11e8-8e06-c800741bfb68.png)
![chip_wires](https://user-images.githubusercontent.com/3240875/43324672-578ffcbc-917a-11e8-800c-f1d008ca3cf4.JPG)

Attach the GPIO0 wire to ground during initial boot to flash.  A 3 pin header bridged together works great with GPIO0, GND and the GND from the USB flasher attached. (TX pin to RX pin and RX pin to TX pin on USB flash adapter). Verify that you are using 3.3volts to flash, NOT 5V!

### Multiple manufacturers Touch (EU and US)

Product Links:
https://www.aliexpress.com/item/WiFi-LED-Dimmer-Switch-220V-110V-Dimming-Panel-Switch-Connected-To-Alexa-Google-Home-Voice-Control/32859257784.html?spm=2114.search0104.3.8.1ea29752CFoMfr&ws_ab_test=searchweb0_0,searchweb201602_2_10320_10065_10068_318_10547_319_317_10548_10696_10084_10083_10618_452_10304_10307_10820_532_10821_10302_204_10843_328_10059_10884_323_10887_100031_10319_320_321_322_10103,searchweb201603_55,ppcSwitch_0&algo_expid=872fbeb4-7c97-4a73-8f08-0e8abed78290-1&algo_pvid=872fbeb4-7c97-4a73-8f08-0e8abed78290

https://www.amazon.de/Lichtschalter-Fernbedienung-Timing-Funktion-%C3%9Cberlastschutz-Neutralleitung/dp/B07BKY1N9S/ref=sr_1_3?ie=UTF8&qid=1540645857&sr=8-3&keywords=wlan+dimmer

#### Flashing and GPIO Pins
![Tuya-Touch](https://user-images.githubusercontent.com/1183624/42902025-7b57aa9a-8acd-11e8-8fed-bda9bff28e70.png)

The procedure is similar to above, additionally NRST must be connected to GND during flashing.

#### Additional configuration
`SetOption34 2`

_optional/recommended_
`LedState 0` (To only use the green LED for wifi/mqtt connectivity.)