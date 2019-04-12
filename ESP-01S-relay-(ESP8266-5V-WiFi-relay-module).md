!!! WARNING !!! THERE ARE MANY VISUALLY SIMILAR BOARDS TO THIS RELAY BOARD but different schematics
![ESP-01S relay v1 top](https://www.maxbox.cz/nextcloud/index.php/s/3LJCbSEgQ3L3n5Y)
![](https://www.maxbox.cz/nextcloud/index.php/s/3LJCbSEgQ3L3n5Y)

When I have received it from Aliexpress (US $2.09 including ESP-01S), module was not working (I have found other people had the same issue)
There are two culprits of this:
* "CH_PD" is not set to HI (3.3V) as actually required. Usually this is done with a 10K resistor or directly to 3.3V, I have connected directly to the 3.3V
* The resistor R2 (10k) which is connected between the terminal GPIO0 to ground. This ensures that the GPIO0 is always pulled to ground, which actually places the ESP-01 in program mode (flashing). After soldering out (removing) R2, the module ran smoothly.

Connect DS18B20 to the GPIO2
![](https://www.maxbox.cz/nextcloud/index.php/s/g7sabGebyKoE98k)
