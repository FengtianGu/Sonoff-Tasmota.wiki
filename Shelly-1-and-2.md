<img src="https://github.com/arendst/arendst.github.io/blob/master/media/shelly/shelly2_small_250a.png" width="250" align="right" />

The Shelly 1 and 2 are fully supported in Tasmota from version 6.2.1.7

* Allterco Shelly 1 Product Page: https://shelly.cloud/shelly1-open-source/
* Allterco Shelly 1 Shop: https://shelly.cloud/product/shelly-1-open-source/
* Allterco Shelly 2 Product Page: https://shelly.cloud/shelly2/
* Allterco Shelly 2 Shop: https://shelly.cloud/product/shelly-2/
* Initial issue: https://github.com/arendst/Sonoff-Tasmota/issues/2789

## ⚠️️Special Shelly Attention   ⚠️️

**Do not connect AC power and the serial connection at the same time** 
The Gnd connection of the Shelly has a 50% chance of being connected to the live AC wire. Connecting serial with your PC will fry your PC.

**Do not connect any additional sensors to serial pins.**
It can at least destroy your Shelly!

**Check the correct jumper position before connecting AC power to Shelly 1.**
If the jumper is set to 12V you will destroy your Shelly!

# Shelly 1
## Serial Connection

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/shelly/shelly1_pinout-800x433.jpg" height="250" />


# Shelly 2
## Serial Connection

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/shelly/shelly2_serial_connection.jpg" height="250" />


<img src="https://github.com/arendst/arendst.github.io/blob/master/media/shelly/shelly2_serial_connection2.jpg" height="250" />

## Use rules to control shutter endpoints

As the Shelly 2 contains energy monitoring you can use rules to power off the shutter when too much current is drawn at the end point. The below rule will power off both directions when the current becomes more than 500mA.

```
rule on energy#current>0.500 do backlog power1 0; power2 0 endon
rule 1
rule 5
```