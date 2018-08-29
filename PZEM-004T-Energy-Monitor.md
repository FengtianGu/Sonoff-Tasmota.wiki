When a clamp on energy monitor is needed the PZEM-004T together with a Sonoff Basic can be used.
<img src="https://github.com/arendst/arendst.github.io/blob/master/media/pzem/pzem-done.jpg" width="250" align="right" />

## Parts needed
- Sonoff Basic
- PZEM-004T
- Resistor 1k
- Enclosure
- Power cable

## Preparation
Install Tasmota on the Sonoff Basic and confirm it's functionality before connecting the PZEM-004T to it's serial interface.

## Hardware connections
As the PZEM-004T expects 5V serial data and the Sonoff Basic only provides up to 3V3 the expected optocoupler input power of the PZEM-004T has to reduced. This can be accomplished by soldering a 1k resistor between the joints as shown below.

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/pzem/pzem-fix.jpg" height="250" />

Now connect the serial interface of the Sonoff Basic with the serial interface of the PZEM-004T. See picture regarding used colors and connections.

- 3V3 Red
- Rx Yellow
- Tx Green
- Gnd Grey

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/pzem/pzem-basic.jpg" height="250" />

Cut the power cable in two and connect the input to both Sonoff Basic and PZEM-004T. Route one of the power output lines through the PZEM-004T core and connect it to the Sonoff Basic output.

## Software configuration
Configure the GPIO's for hardware serial connection as shown below.

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/pzem/pzem-tasmota.jpg" height="250" />


