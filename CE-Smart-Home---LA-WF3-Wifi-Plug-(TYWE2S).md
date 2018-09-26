***

### CE Smart Home - LA-WF3 Wifi Plug (TYWE2S)
Simple and compact Wifi Plug, based in ESP8266, internal module Tuya TYWE2S


***

_esptool log:_
_Wifi module is an: TYWE2S:_
_Detecting chip type... ESP8266_
_Chip is ESP8285_
_Features: WiFi, Embedded._

Model purchased:
https://www.costco.ca/Wi-Fi-Smart-Plug%2C-2-pack.product.100417575.html 24.99 CAD$

### Product 

![](https://raw.githubusercontent.com/willngton/Smarth_Plug_LA_WF3/master/LA_WF3_01.png)
![](https://raw.githubusercontent.com/willngton/Smarth_Plug_LA_WF3/master/LA_WF3_02.png)
![](https://raw.githubusercontent.com/willngton/Smarth_Plug_LA_WF3/master/LA_WF3_03.png)

### Flashing and Configuration Pictures
GPIO0 Needs to be grounded in order to get into flashing mode.
Setup
Module Type: Generic
* GPIO12: relay
* GPIO13: button
* GPIO04: LED1 of 2-colour LED (I used "LED1i" in Tasmota)
* GPIO05: LED2 of 2-colour LED

![ESP PCB](https://raw.githubusercontent.com/willngton/Smarth_Plug_LA_WF3/master/LA_WF3_08.png)
![ESP PCB Photo](https://raw.githubusercontent.com/willngton/Smarth_Plug_LA_WF3/master/LA_WF3_05.png)

![](https://raw.githubusercontent.com/willngton/Smarth_Plug_LA_WF3/master/LA_WF3_04.png)

###  erase_flash + flash tasmota_minimal + tasmota_full

### Configure as Generic and setup pins as bellow.
![](https://raw.githubusercontent.com/willngton/Smarth_Plug_LA_WF3/master/LA_WF3_06.png)

