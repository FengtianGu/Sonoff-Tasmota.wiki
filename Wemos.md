# Configure Tasmota for WEMOS

## Generic Module
In the Configuration -> Configure Module page, select **Module Type: "18 Generic"** (releases before 5.12.0 this was called "Wemos D1 Mini").  After Saving the settings, the WEMOS reboots with the Generic configuration.

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/tasmota_module_config.jpg">

## SHT30 Shield High Precision Humidity & Temperature (I2C)

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/wemos_sht30_shield_v1.0.0.jpg" align="right" width=250>
<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/wemos_sht30_shield_v2.0.0.jpg" align="right" width=250>

Following the [specs](https://wiki.wemos.cc/products:d1_mini_shields:sht30_shield) from Wemos, the SDA pin on the SHT30 shield is connected to D2 and the SCL pin to D1. 

_Note: v1.0.0 is retired, but v2.0.0 has the same pining._

In the Configuration -> Configure Module page, select the following:
* **D2 GPIO4** : **06 I2C SDA**
* **D1 GPIO5** : **05 I2C SCL**

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/wemos_sht30_config_marked.jpg">

After reboot, temperature and humidity are shown.

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/wemos_sht30_main_marked.jpg">

## DHT11 Shield Humidity & Temperature
In the Configuration -> Configure Module page, select the following:
* **D4 GPIO2** : **01 DHT11**

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/wemos_dht11_config_marked.jpg"/>

After reboot, temperature and humidity are shown.

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/wemos_dht11_main_marked.jpg"/>