# Configure Tasmota for WEMOS

## Generic Module
In the Configuration -> Configure Module page, select **Module Type: "18 Generic"**. After Saving the settings, the WEMOS reboots with the Generic configuration.

<add_screenshot_config_module_page>

## SHT30 High Precision Humidity & Temperature (I2C)
In the Configuration -> Configure Module page, select the following:
* **D2 GPIO4** : **06 I2C SDA**
* **D1 GPIO5** : **05 I2C SCL**

<add_screenshot_config_module_page_for_sht30>

After reboot, temperature and humidity are shown.

<add_screenshot_main_page>

## DHT11 Shield Humidity & Temperature
In the Configuration -> Configure Module page, select the following:
* **D4 GPIO2** : **01 DHT11**

<p align="center"> 
<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/wemos_dht11_config.png"/>
</p>

After reboot, temperature and humidity are shown.

<p align="center"> 
<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/wemos_dht11_main.png"/>
</p>
