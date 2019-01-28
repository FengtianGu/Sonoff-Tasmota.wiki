<img src="https://github.com/arendst/arendst.github.io/blob/master/media/pzem/pzem-done.jpg" width="250" align="right" />
The PZEM-004T together with a Sonoff Basic provide a good clamp on energy monitor.

## Parts needed
- Sonoff Basic
- PZEM-004T
- Resistor 1k
- [Enclosure](https://www.itead.cc/smart-home/sonoff-ip66.html)
- Power cable

## Preparation
Install Tasmota on the Sonoff Basic and confirm it is functional before connecting the PZEM-004T to its serial interface.

## Hardware connections
As the PZEM-004T expects 5V serial data and the Sonoff Basic only provides up to 3V3 the expected optocoupler input power of the PZEM-004T has to be reduced. This can be accomplished by soldering a 1k resistor between the joints shown below.

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/pzem/pzem-fix.jpg" height="400" />

Connect the serial interface of the Sonoff Basic with the serial interface of the PZEM-004T. See pictures regarding used colors and connections.

- 3V3/5V Red
- Rx Yellow
- Tx Green
- Gnd Grey

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/pzem/pzem-basic.png" height="400" />


As the PZEM004T is functioning better on 5V, it can be obtained from the Voltage regulator as shown in this image.
<img src="https://camo.githubusercontent.com/f014130fdde36f97f37a5af20fc223621b192e1b/687474703a2f2f74696e6b65726d616e2e6361742f77702d636f6e74656e742f75706c6f6164732f323031362f30362f70696e6f75745f6261636b2e6a7067" height="400" />

Cut the power cable in two and connect the input wires to both Sonoff Basic and PZEM-004T. Route one of the power output wires through the PZEM-004T core and connect the output wires to the Sonoff Basic output.

As most parts are connected to high voltage AC it is recommended to fit the hardware in a solid enclosure.

## Software configuration
Configure the GPIO's for hardware serial connection as shown below.

**IMPORTANT: If using the connections as following, the communication works in all cores due to Tasmota using hardware serial. If the user wants to use another GPIOs for communication, Tasmota will emulate a serial interface using software serial. This feature does not work using core 2.3.0 due to insufficient RAM. To use the software serial feature, please compile using core 2.4.2 or greater.**

<img src="https://user-images.githubusercontent.com/10942270/50730409-5653d780-114d-11e9-9ce0-05074c4d08b7.png" height="400" />

# Connected Power Meter using PZEM-004T, Wemos D1 Mini and a 1602 I2C display

## Parts needed
- Wemos D1 Mini
- PZEM-004T
- Resistor 1k
- [Enclosure](https://www.itead.cc/smart-home/sonoff-ip66.html)
- Power cable
- Little PSU (search for "700ma 3.5w 5v" on usual stores...)
- I2C 1602 LCD Display (I had issues with green one, i2c address 0x3F, while no problems with blue ones, address 0x27)
- Mammuth Clamps

## Preparation
Install Tasmota on the Wemos D1 Mini and confirm it is functional before connecting the PZEM-004T to its serial interface. You need to compile your own firmware, as none of the actual pre-made binaries have support for both display and PZEM sensor module.

To compile (I used Core 2.3.0), edit these files:
- sonoff_post.h: look for line (about 230 or so) starting with "**#ifdef USE_DISPLAYS**" and comment out the "**#undef USE_ENERGY_SENSOR**" that follows near there, so it should be like:
```
//#undef USE_ENERGY_SENSOR
```
- user_config_override.h: before last **#endif**, add this line
```
#define USE_DISPLAYS
```
- my_user_config.h: uncomment line with "**//#define USE_CONFIG_OVERRIDE**" so it's like:
```
#define USE_CONFIG_OVERRIDE
```

## Tasmota config parameter

Set module as GENERIC (18), then GPIOs as in image:

<img src="https://user-images.githubusercontent.com/21192010/51801083-671dd780-2239-11e9-885d-ac338d739441.png" height="400" />

- use the "**I2CScan**" command to detect your device address, then set it with: "**DeviceAddress XXX**" (where XXX is the decimal converted address found)
- set "**TelePeriod 10**" to have the display refresh every 10 seconds (you can't go under this value...)
- set "**DisplayModel 1**", and "**DisplayMode 0**"
- finally, add a Rule to display values (I choose these ones):
```
rule1 on tele-ENERGY#Power do DisplayText [z] [x1y0]%value%W endon on tele-ENERGY#Today do DisplayText [x8y0]%value%Wh endon on tele-ENERGY#Voltage do DisplayText [x1y1]%value%V endon on tele-ENERGY#Current do DisplayText [x8y1]%value%A endon
```
- remember to enable the rule, with "**rule1 1**"

## Images and Wiring diagram

**DANGER - MAINS VOLTAGE**. Be sure to crimp connectors and use heat-shrinking tube wherever possible/needed, and tightly secure any screw.

<img src="https://user-images.githubusercontent.com/21192010/51847810-bb4db800-231c-11e9-9d25-b93591115351.png" height="400" />

How it looks, from web gui:

<img src="https://user-images.githubusercontent.com/21192010/51801658-2924b180-2241-11e9-8bc0-b456ac3c234f.png" height="400" />

How it looks, from closed box (set contrast using the little trimmer/pot on back of display, and i cut a bit of corners from display to have it flush with border, and used 2 exagonal plastic standoffs with nuts and bolts to secure it to trasparent top):

<img src="https://user-images.githubusercontent.com/21192010/51847823-c3a5f300-231c-11e9-8755-a7787327e5c5.png" height="400" />

Mains IN, mains OUT, all sealed:

<img src="https://user-images.githubusercontent.com/21192010/51847837-c99bd400-231c-11e9-9b7b-2d68bd177b21.png" height="400" />

Wiring Diagram, check other images in this page for more info about the 1K resistor needed to reduce voltage from 5V to 3V3 for the serial connection.

<img src="https://user-images.githubusercontent.com/21192010/51847858-d4eeff80-231c-11e9-9c13-41172a6924ee.png" height="400" />
