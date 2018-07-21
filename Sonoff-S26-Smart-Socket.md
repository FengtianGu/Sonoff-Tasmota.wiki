* Itead Product Page: http://sonoff.itead.cc/en/products/residential/sonoff-s26-smart-plug
* Itead Shop: https://www.itead.cc/sonoff-s26-wifi-smart-plug.html

## Serial Connection

Please see the [Hardware Preparation](https://github.com/arendst/Sonoff-Tasmota/wiki/Hardware-Preparation) page for general instructions.

## LED State

The S26 has a red LED connected to GPIO12 along with the relay so it's not possible to disable the power button LED entirely. Setting `LedState 0` disables the blue LED when the relay is turned on and reserves it for Wi-Fi/MQTT state only.

## Soldering guide
Apply rosin to shaved wires. Solder tin to the flats on the module.(First put solder tip to flat and apply tin). Gently solder the wires.

![](http://hosting.pilsfree.cz/chudy/s26/1.jpg)
![](http://hosting.pilsfree.cz/chudy/s26/2.jpg)
![](http://hosting.pilsfree.cz/chudy/s26/3.jpg)
![](http://hosting.pilsfree.cz/chudy/s26/4.jpg)

## More information

See issue [#2808](https://github.com/arendst/Sonoff-Tasmota/issues/2808) for user information