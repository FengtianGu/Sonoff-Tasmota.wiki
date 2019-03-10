This ESP8266 device has a really attractive form factor and functionality (in-wall, single gang, dual outlet, individually controlled).

* [Ali Express](https://www.alibaba.com/product-detail/New-Design-2-way-Double-Power_60817067611.html?spm=a2700.7724857.normalList.54.4dfd645aBY3qAH) (10 minimum)
* [Amazon](https://www.amazon.com/dp/B07JZ124FK)

[@DavinKD](https://github.com/DavinKD) was able to flash this device OTA using Tuya-Convert.

- GPIO2 = Green LED Inverse
- GPIO5 = Button1
- GPIO12 = Relay2
- GPIO13 = Relay1
- GPIO16 = Button2

This device **must be flashed using [Tuya-Convert](https://github.com/ct-Open-Source/tuya-convert/wiki/Compatible-devices)**. 
Flashing this device by attaching leads to the serial interface requires disassembling and unsoldering the internal components to get access to the needed contacts. This makes flashing the device by this method highly undesirable.
