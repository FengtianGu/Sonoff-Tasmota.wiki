The Sonoff iFan02 is supported in Tasmota from version 6.0.0b

* Itead Product Page: http://sonoff.itead.cc/en/products/appliances/sonoff-ifan02
* Itead Shop: https://www.itead.cc/sonoff-ifan02-wifi-smart-ceiling-fan-with-light.html
* Itead iFan02 Schematics: https://github.com/arendst/arendst.github.io/blob/master/media/ifan02/iFan02Schematics.pdf

## Serial Connection

Please see the [Hardware Preparation](https://github.com/arendst/Sonoff-Tasmota/wiki/Hardware-Preparation) page for general instructions.

Flashing using only a USB to serial converter will not work as the unit draws too much current as can be observed by a flashing blue led on the PCA and a lot of serial gibberish. As AC is not connected to Gnd I used the available power supply of the unit and connecting the USB to serial converter to J3 pins Gnd, Tx and Rx.

The button is not connected to GPIO00 so flashing the unit requires some extra work. I managed to flash the iFan02 by soldering a wire to TP16 (GPIO00) on the bottom of the PCA. While connecting this wire to Gnd and also keeping the button pressed when applying power to the unit it will be in firmware upgrade mode.

## More information

See issue [#2839](https://github.com/arendst/Sonoff-Tasmota/issues/2839) for user information

Under the shield:
In case the TP16 lead lifts off like mine did on the first attempt to flash. 

<blockquote class="imgur-embed-pub" lang="en" data-id="a/HlHHjhb"><a href="//imgur.com/HlHHjhb"></a></blockquote><script async src="//s.imgur.com/min/embed.js" charset="utf-8"></script>