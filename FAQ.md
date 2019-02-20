## Device not in the Module Type list on the Device Configuration page of Tasmota WebUI

If you got a device which is not listed in the module type list, use the Generic Module Type and set up your GPIOs.
Note: Device will restart after setting a device type. Refresh the Page after restart to see the new editabe GPIOs
   

## What is the CFG_HOLDER or Why is my changed config not loaded?
The CFG_HOLDER is explained [here](https://github.com/arendst/Sonoff-Tasmota/wiki/Troubleshooting#cfg_holder-explained)

## Alexa says "Device does not respond" after Update to FW > 5.12.0
Use this [Workaround](https://github.com/arendst/Sonoff-Tasmota/issues/1639#issuecomment-360218536) or go back to [ExpressIf library 2.3.0](https://github.com/arendst/Sonoff-Tasmota/wiki/Troubleshooting#wifi-issues-fw--512x-expressif-versions)
   
## How do I invert the output of the green LED on the Sonoff basic so the LED is on when the relay is off?
LedState default value is 1 (on) - Show power state on led.  The LED can be disabled completely with LedState 0 (off).  However, there is no option to invert the output of the green LED on the Sonoff basic according to the Sonoff-Tasmota wiki  
link.  https://github.com/arendst/Sonoff-Tasmota/wiki/Commands#main

## Tasmota is sending a lengthy status update (STATUS0 - STATUS11) every 5 seconds. What's going on?
Turn off TasmoAdmin! It is polling your device with `STATUS 0` command every 5 seconds which causes the status updates.

## My device randomly switches on and off. Do I have ghosts in my house?
Most of the issues with random, or "ghost", switching are related to MQTT retain settings. In short, your MQTT broker is retaining a message with the POWER status of the device which gets applied on reboots. [Solution](PowerOnState-Configuration#side-effects-with-using-mqtt-messages) 

[This video by TheHookUp](https://www.youtube.com/watch?v=31IyfM1gygo&t=15s) explains what it is and how to prevent it in only 10 minutes. 

## I need help
Check the [Troubleshooting](https://github.com/arendst/Sonoff-Tasmota/wiki/Troubleshooting) Section.