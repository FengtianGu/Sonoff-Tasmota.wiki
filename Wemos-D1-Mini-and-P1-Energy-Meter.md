# Kaifa MA105C Energy Meter
In this example the Kaifa MA105C meter is used and might work with other meters too.

## Schematics
<img src="https://github.com/arendst/arendst.github.io/blob/master/media/wemos/wemos_kaifa_energy_meter_scematic.png" width="600">

The transistor makes sure that the RxD signal is converted and inverted to 3.3v 

## Tasmota Configuration

In the Configuration -> Configure Module page, select the following:

* Module Type : 18 Generic

## Tasmota commands
From the web console set the serial delimiter to 10 (newline). This makes tasmota publish each string of the telegram separately to mqtt. 

```SerialDelimiter 10```

```SerialSend```

Additional info
* [Kaifa Meters (Dutch)](https://www.liander.nl/sites/default/files/Meters-Handleidingen-elektriciteit-Kaifa-uitgebreid.pdf)
* [DSMR 5.0 - P1 Companion Standard](https://www.netbeheernederland.nl/_upload/Files/Slimme_meter_15_a727fce1f1.pdf)