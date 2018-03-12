# Configure Tasmota for WEMOS

## Generic Module
In the Configuration -> Configure Module page, select **Module Type: "18 Generic"**. After Saving the settings, the WEMOS reboots with the Generic configuration.

<add_screenshot_config_module_page>

## SHT30 Shield High Precision Humidity & Temperature (I2C)

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/wemos_sht30_shield_v1.0.0.jpg" align="right" width=250>

<div class="img-with-text">
    <img src="yourimage.jpg" alt="sometext" />
    <p>Some text</p>
</div>
Following the [specs](https://wiki.wemos.cc/products:d1_mini_shields:sht30_shield) from Wemos, the SDA pin on the SHT30 shield is connected to D1 and the SCL pin to D2. Therefore the following configuration in Tasmota is required.

In the Configuration -> Configure Module page, select the following:
* **D2 GPIO4** : **06 I2C SDA**
* **D1 GPIO5** : **05 I2C SCL**

<add_screenshot_config_module_page_for_sht30>

After reboot, temperature and humidity are shown.

<add_screenshot_main_page>

## DHT11 Shield Humidity & Temperature
In the Configuration -> Configure Module page, select the following:
* **D4 GPIO2** : **01 DHT11**

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/wemos_dht11_config_marked.jpg"/>

After reboot, temperature and humidity are shown.

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/wemos_dht11_main_marked.jpg"/>