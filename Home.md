## Sonoff-Tasmota
<img src="https://github.com/arendst/arendst.github.io/blob/master/media/sonoffbasic.jpg" width="250" align="right" />

Alternative firmware for _ESP8266 based devices_ like [iTead](https://www.itead.cc/) _**Sonoff**_ with **web**, **timers**, 'Over The Air' (**OTA**) firmware updates and **sensors support**, allowing control under **Serial**, **HTTP**, **MQTT** and **KNX**, so as to be used on **Smart Home Systems**. Written for Arduino IDE and PlatformIO.
## New Devices for Tasmota
The following device list sorted by date of appearance should inform about new Tasmota compatible devices in the market. After some time of recognition (i.e. 3 month) lines can be deleted during next edit.
- 2019-02-13 [Templates](https://github.com/arendst/Sonoff-Tasmota/wiki/Templates) added - now **YOU** can add your devices in Sonoff-Tasmota
- 2019-02-08 [Shelly 2.5 - a reengineered Shelly 2](https://shelly.cloud/shelly-25-wifi-smart-relay-roller-shutter-home-automation/)
- 2019-02-05 [Canwing CW-001](https://github.com/arendst/Sonoff-Tasmota/wiki/Canwing-CW001-WiFi-Smart-Switch)
## Supported Devices
The following devices are officially supported as a Module with Serial, Web and MQTT control:
- [iTead Sonoff Basic (R2)](http://sonoff.itead.cc/en/products/sonoff/sonoff-basic)<img src="https://github.com/arendst/arendst.github.io/blob/master/media/sonoff_th.jpg" width="250" align="right" /> 
- [iTead Sonoff RF](http://sonoff.itead.cc/en/products/sonoff/sonoff-rf)
- [iTead Sonoff SV](https://www.itead.cc/sonoff-sv.html)
- [iTead Sonoff TH10/TH16 with temperature sensor](http://sonoff.itead.cc/en/products/sonoff/sonoff-th)
- [iTead Sonoff Dual (R2)](http://sonoff.itead.cc/en/products/sonoff/sonoff-dual)
- [iTead Sonoff Pow with Energy Monitoring](http://sonoff.itead.cc/en/products/sonoff/sonoff-pow)
- [iTead Sonoff Pow R2 with Energy Monitoring](http://sonoff.itead.cc/en/products/sonoff/sonoff-pow-r2)
- [iTead Sonoff 4CH (R2)](http://sonoff.itead.cc/en/products/sonoff/sonoff-4ch)
- [iTead Sonoff 4CH Pro (R2)](http://sonoff.itead.cc/en/products/sonoff/sonoff-4ch-pro)
- [iTead S20 Smart Socket](http://sonoff.itead.cc/en/products/residential/s20-socket)
- [Sonoff S22 Smart Socket](https://github.com/arendst/Sonoff-Tasmota/issues/627)
- [iTead Sonoff S26 Smart Socket](http://sonoff.itead.cc/en/products/residential/sonoff-s26-smart-plug)
- [iTead Sonoff S31 Smart Socket with Energy Monitoring](http://sonoff.itead.cc/en/products/residential/sonoff-s31)
- [iTead Slampher](http://sonoff.itead.cc/en/products/residential/slampher-rf)
- [iTead Sonoff Touch](http://sonoff.itead.cc/en/products/residential/sonoff-touch)
- [iTead Sonoff T1](http://sonoff.itead.cc/en/products/residential/sonoff-t1)
- [iTead Sonoff SC](http://sonoff.itead.cc/en/products/residential/sonoff-sc)<img src="https://github.com/arendst/arendst.github.io/blob/master/media/s31a.jpg" width="250" align="right" /> 
- [iTead Sonoff Led](http://sonoff.itead.cc/en/products/appliances/sonoff-led)
- [iTead Sonoff BN-SZ01 Ceiling Led](http://sonoff.itead.cc/en/products/appliances/bn-sz01)
- [iTead Sonoff B1 (R2)](http://sonoff.itead.cc/en/products/residential/sonoff-b1)
- [iTead Sonoff iFan02](http://sonoff.itead.cc/en/products/appliances/sonoff-ifan02)
- [iTead Sonoff RF Bridge 433](http://sonoff.itead.cc/en/products/appliances/sonoff-rf-bridge-433)
- [iTead Sonoff Dev](https://www.itead.cc/sonoff-dev.html)
- [iTead Sonoff PSA Smart Switch Module](https://www.itead.cc/wiki/PSA_Smart_Switch_Module)
- [iTead 1 Channel Switch 5V / 12V](https://www.itead.cc/smart-home/inching-self-locking-wifi-wireless-switch.html)
- [iTead Motor Clockwise/Anticlockwise](https://www.itead.cc/smart-home/motor-reversing-wifi-wireless-switch.html)
- [Electrodragon IoT Relay Board](http://www.electrodragon.com/product/wifi-iot-relay-board-based-esp8266/)
- [AiLight](http://tinkerman.cat/ailight-hackable-rgbw-light-bulb/) or any [my9291 compatible RGBW LED bulb](http://www.my-semi.com.tw/content/products/product_mean.aspx?id=6)
- [H801 PWM LED controller](H801) 
- [MagicHome PWM LED controller (aka Flux-Light LED module)](MagicHome-LED-strip-controller)
- [AriLux AL-LC01, AL-LC06 and AL-LC11 PWM LED controller](https://www.banggood.com/ARILUX-AL-LC01-Super-Mini-LED-WIFI-Smart-RGB-Controller-For-RGB-LED-Strip-Light-DC-9-12V-p-1058603.html)
- [Supla device - Espablo-inCan mod. for electrical Installation box](https://forum.supla.org/viewtopic.php?f=33&t=2188)
- [BlitzWolf BW-SHP2 Smart Socket with Energy Monitoring](https://www.banggood.com/BlitzWolf-BW-SHP2-Smart-WIFI-Socket-EU-Plug-220V-16A-Work-with-Amazon-Alexa-Google-Assistant-p-1292899.html) - [Wiki](BlitzWolf-SHP2)
- [BlitzWolf BW-SHP4 Smart Socket with Energy Monitoring (UK version)](https://www.amazon.co.uk/gp/product/B07GJ26TCQ) - [Wiki](https://github.com/arendst/Sonoff-Tasmota/wiki/BlitzWolf-BW-SHP4-(UK-Version))
- [BlitzWolf BW-SHP6 Smart Socket with Energy Monitoring](https://www.banggood.com/BlitzWolf-BW-SHP6-EU-Plug-Metering-Version-WIFI-Smart-Socket-220V-240V-10A-Work-with-Amazon-Alexa-p-1356981.html) - [Wiki](BlitzWolf-SHP6)<img src="https://shelly.cloud/wp-content/uploads/2018/11/shelly1_thumb.png" width="250" align="right" />
- [Luani HVIO board](https://luani.de/projekte/esp8266-hvio/)
- [Wemos D1 mini](https://wiki.wemos.cc/products:d1:d1_mini)
- [HuaFan Smart Socket](HuaFan-Smart-Socket)
- [Allterco Shelly 1](https://shelly.cloud/shelly1-open-source/)
- [Allterco Shelly 2.5](https://shelly.cloud/shelly-25-wifi-smart-relay-roller-shutter-home-automation/)
- [OBI Wifi Stecker Schuko](https://www.obi.de/hausfunksteuerung/wifi-stecker-schuko/p/2291706) -[Wiki](OBI-Wifi-Socket)
- [OBI Wifi Stecker Schuko weiß (Rev.2)](https://www.obi.de/hausfunksteuerung/wifi-stecker-schuko-weiss/p/4077806) - [Wiki](OBI-Socket-2)
- [MI LED Desk Lamp](https://www.mi.com/global/smartlamp/)
- [SK03 Outdoor Smart Plug](https://oittm.en.alibaba.com/product/60754111905-806706938/Amazon_Alexa_and_Google_Home_Voice_Control_Smart_Electrical_Outlet_Wifi_Outdoor_Waterproof_Socket.html?spm=a2700.icbuShop.84.6.3b9429afYNJbj1) - [Wiki](SK03-Outdoor-Smart-Plug)
- [Gosund SP1](https://www.amazon.de/gp/product/B0777BWS1P) - [Wiki](Gosund-SP1)
- [Digoo DG-SP202](https://www.mydigoo.com/DIGOO-DG-SP202-3720W-Dual-Outlet-Smart-Socket-p-148.html)
- [YTF IR Bridge](https://www.amazon.com/gp/product/B07H46LJZK)

for more devices check [Other devices](Other-Devices) and [Templates](Templates)

## Features
<img src="https://github.com/arendst/arendst.github.io/blob/master/media/sonoff4chpror2.jpg" width="250" align="right" />
The following features are available:

- Multiple devices can be addressed by MQTT `GroupTopic`
- Firmware upload by OTA or via web page upload
- Expanded Status messages
- UDP syslog messages can be filtered on program name starting with `ESP-`
- The button can send a different MQTT message defined with `ButtonTopic`
- Initial Wifi setup by user_config.h, Serial, Smartconfig, Wifi manager or WPS config
- A web server provides control of Sonoff and contains a firmware upload facility
- Support for DHTxx, AM2301 or DS18B20 temperature sensors as used in Sonoff TH10/TH16
- Support for I2C sensors BH1750, BME280, BMP280, HTU21, SI70xx, LM75AD and SHT1x
- Telemetry data can be sent using optional different prefix from status messages
- Native Domoticz MQTT support
- Easy integration in home automation solutions like openHAB, HomeAssistant, ...
- Wemo and Hue emulation for Amazon Echo (Alexa) support
- KNX IP Protocol support for communication to KNX Networks and also device to device

## Community
See [Community Forum](https://groups.google.com/d/forum/sonoffusers) and [Discord Chat](https://discord.gg/Ks2Kzd4) for additional user experience