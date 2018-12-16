### Where to buy
As shown in the name the Wifi Socket is only available in the OBI Diy-Warehouse. You can also buy it in the [OBI online-store](https://www.obi.de/hausfunksteuerung/wifi-stecker-schuko/p/2291706) 

### Connection
| ESP | Programmer |
|-----|------------|
| VCC | 3V3        |
| TX  | RX         |
| RX  | TX         |
| GND | GND        |

Connect GPIO0 to GND before connecting power to enable flash mode!

### Additional Information
A low pulse on GPIO12 switches the relay on, a low pulse on GPIO5 switches it off.  
I have solved the 'pulse issue' by setting GPIO12 to always 0 (as LED) and works fine.   
More Infos can be found here: [#1988](https://github.com/arendst/Sonoff-Tasmota/issues/1988).

### Initial Configuration
In the default configuration GPIO0 (which is also used to enable flash-mode) is setup as a Button.  
To enable AP-Mode and setup the correct GPIOs as described below,  
You can short GPIO0 to GND 4 times as if it was a button (see [[Button-usage]])  
Using this method allows you to flash a precompiled binary
   
### Device Images
![1](https://raw.githubusercontent.com/reloxx13/reloxx13.github.io/master/media/tasmota/obi-socket/1.jpg)  
![2](https://raw.githubusercontent.com/reloxx13/reloxx13.github.io/master/media/tasmota/obi-socket/2.jpg)  
![3](https://raw.githubusercontent.com/reloxx13/reloxx13.github.io/master/media/tasmota/obi-socket/3.jpg)  
![4](https://raw.githubusercontent.com/reloxx13/reloxx13.github.io/master/media/tasmota/obi-socket/4.jpg)  
![5](https://raw.githubusercontent.com/reloxx13/reloxx13.github.io/master/media/tasmota/obi-socket/5.jpg)     
(images from https://github.com/martin-ger/ESP8266-WiFi-Socket)  

### GPIO Config

**UPDATE: with Tasmota 6.3.0 you have fully monitoring support (Add support for OBI Power Socket (#1988, #3944))**

![Obi Socket GPIO Config](https://user-images.githubusercontent.com/36734573/36541304-c1b5a57c-17dd-11e8-884b-dcf22e985e6b.png)
