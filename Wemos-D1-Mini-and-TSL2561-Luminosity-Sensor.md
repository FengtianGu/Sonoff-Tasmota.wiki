## TSL2561 Luminosity Sensor (I2C)

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/tsl2561-adafruit-lux-sensor.jpg" align=right width=225>
<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/tsl2561-lux-sensor-front.jpeg" align=right width=225>
<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/tsl2561-lux-sensor-back.jpg" align=right width=225>

The TSL2561 luminosity sensor is an advanced digital light sensor, ideal for use in a wide range of light situations. See [TSL2561 luminosity sensor](https://learn.adafruit.com/tsl2561/overview) for more information.

_Note: For using the TSL2561 with Tasmota you have to use version [sonoff-sensors.bin](http://thehackbox.org/tasmota/sonoff-sensors.bin). _



### Connecting the TSL2561 to a Wemos Mini D1

| Wemos   | TSL2561 |
|---|---|
|GND   |GND   |
|3.3V   |VCC   |
|D2 (gpio04)   |SDA   |
|D1 (gpio05)   |SCL   |

### Tasmota Configuration
In the Configuration -> Configure Module page, select the following:
1. **Module Type : 18 Generic**
2. **D2 GPIO04 : 06 I2C SDA**
3. **D1 GPIO05 : 05 I2C SCL**

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/wemos_tsl2561_config_marked.jpg" width=300>

### Tasmota Main
After reboot of the device the displays the TSL2561 Illuminance.

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/wemos_tsl2561_main_marked.jpg" width=300>