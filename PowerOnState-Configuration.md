## Predefined PowerOnState functionality

| | |
|-|-|
|[`PowerOnState`](Commands#poweronstate) | Show current relay power on state.<BR> `0` / `off` = keep relay(s) OFF after power on <BR> `1` / `on` = turn relay(s) ON after power on <BR> `2` / `toggle` = toggle relay(s) from last saved state <BR> `3` = switch relay(s) to their last saved state *(default)* <BR> `4` = turn relay(s) on and disable further relay control <BR> `5` = after a `PulseTime` period turn relay(s) on (acts as inverted [`PulseTime`](Commands#pulsetime) mode)|

By DEFAULT the relay(s) will power on with the last saved state on a reboot/restart.

## Side effects with using MQTT messages

If MQTT is defined and [`PowerRetain`](Commands#powerretain) is used the last state will be stored permanently in MQTT database.

| | |
|-|-|
[`PowerRetain`](Commands#powerretain)	| Show current MQTT power retain state.<BR> `0` / `off` = disable MQTT power retain on status update *(default)* <BR> `1` / `on` = enable MQTT power retain on status update

Stored retain message in your MQTT broker will always ***override the `PowerOnState`*** and is usually the cause for "ghost switching". Learn more in [MQTT retained messages explained](http://www.steves-internet-guide.com/mqtt-retained-messages-example/).

### Clearing retained messages
To check, if there is a retain value set for the power switch monitor topic `cmnd/+/power` in a MQTT client (recommended [MQTT.fx](https://mqttfx.jensd.de/) for Windows or [Eclipse Mosquitto](https://mosquitto.org/) in linux).

You can use [Tasmota Device Manager](https://github.com/jziolkowski/tdm) to clear all retained messages for selected device with a single click.

![Tasmota Device Manager](https://user-images.githubusercontent.com/5904370/54465515-cd27d500-477b-11e9-92b8-bfda02325686.png)

or use the following tutorials/forum threads:
* [Clearing retained messages with mosquitto](https://community.openhab.org/t/clearing-mqtt-retained-messages/58221)
* [Remove retained messages in Home Assistant](https://community.home-assistant.io/t/mqtt-how-to-remove-retained-messages/79029)
* [Remove retained messages in hass.io MQTT addon](https://community.home-assistant.io/t/clear-hass-io-mosquitto-broker-add-on-retain-messages/57250/3)