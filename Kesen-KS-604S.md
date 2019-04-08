This Tuya Wi-Fi module ESP8266 based device has a really attractive form factor and functionality (in-wall, single gang, dual outlet, USB port, each individually controllable).

<img src="https://raw.githubusercontent.com/DavinKD/SmartThings/master/DeviceImages/ks-604s.jpg" width="250" align="right" />

[@DavinKD](https://github.com/DavinKD) was able to flash this device OTA using [Tuya-Convert](https://github.com/ct-Open-Source/tuya-convert/wiki/Compatible-devices). This device **must be flashed using this OTA method**. Flashing this device by attaching leads to the serial interface requires disassembling and unsoldering the internal AC components to get access to the needed contacts. This makes flashing the device by this method highly undesirable.

## Shopping

* [Ali Express](https://www.aliexpress.com/item/Smart-WiFi-USB-Charger-Wall-Outlet-High-Speed-Voice-Control-Dual-Outlets-Individually-Surge-Protection-Remote/32976742669.html)
* [Amazon](https://www.amazon.com/dp/B07JZ124FK)
* [Alibaba](https://www.alibaba.com/product-detail/New-Design-2-way-Double-Power_60817067611.html?spm=a2700.7724857.normalList.54.4dfd645aBY3qAH) (10 minimum)

## Configuration

It appears that there are different versions of the KS-604S. The device that @DavinKD flashed (likely purchased from Amazon in early to mid March 2019) has a different GPIO configuration than devices purchased from Alibaba in late March.

### [@DavinKD](https://github.com/DavinKD) Device

{"NAME":"KS-604S","GPIO":[255,255,31,255,255,18,255,255,22,21,255,255,17],"FLAG":1,"BASE":18}

| GPIO | Function | Configuration |
|:---|:---|:---|
|  2 | Device Status (Green) | LED1i
|  5 | Top Button | Button1
| 12 | Bottom Receptacle | Relay2
| 13 | Top Receptacle | Relay1
| 16 | Bottom Button | Button2


### Alibaba Device
<img src="https://user-images.githubusercontent.com/34340210/55679367-8ccdf980-58d8-11e9-8da7-b2fb6ae637cd.jpg" width="500" />

{"NAME":"KS-604S","GPIO":[56,255,255,17,32,18,255,255,22,21,33,23,255],"FLAG":0,"BASE":18}

| GPIO | Function | Configuration |
|:---|:---|:---|
|  0 | Device Status (Green) | LED1i
|  3 | Top Button | Button1
|  4 | Top LED (Orange) | Relay4i
|  5 | Bottom Button | Button2
| 12 | Bottom Receptacle | Relay2
| 13 | Top Receptacle | Relay1
| 14 | Bottom LED (Orange) | Relay5i
| 15 | USB Port | Relay3

In order to have the power indicators follow the state of the relays, the two orange LED GPIO must be configured as virtual relays. A rule is used to change the state of the LED "relay" when the real relay is toggled. Also, to avoid excessive flash writes caused by the addition of the virtual relays, disable state saves using [`SetOption0`](Commands#setoption0). In this case, Tasmota will not be able to restore the last known state so [`PowerOnState`](Commands#poweronstate) 3 is not an option. Select the desired power on state for the devices relays. Also, on this device, the status LED default is to turn the LED on whenever either relay is powered on. To avoid having the status LED indicate power status, set [`LEDState`](Commands#ledstate) to only display boot and connectivity status.

The following Console statements define the necessary settings and rules for configuring the indicator behavior as described above.
```
Backlog SerialLog 0; SetOption0 0; PowerOnState 0; LEDState 0
Rule1 ON System#Boot DO Backlog Power3 On; Power4 Off; Power5 Off ENDON ON Power1#State DO Power4 %value% ENDON ON Power2#State DO Power5 %value% ENDON`
Rule1 1
```
