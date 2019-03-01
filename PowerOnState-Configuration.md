## Predefined PowerOnState functionality

[`PowerOnState`](PowerOnState-Configuration)	|	Control relay state after powering on or reboot. [More information](PowerOnState-Configuration) <BR> `0` / `off` = keep relay(s) OFF after power on <BR> `1` / `on` = turn relay(s) ON after power on <BR> `2` / `toggle` = toggle relay(s) on from last saved <BR> `3` = turn relay(s) on as last saved *(default)* <BR> `4` = turn relay(s) on and disable further relay control <BR> `5` = after a pulsetime period turn relay(s) on (acts as inverted PulseTime mode) <BR>

`PowerOnState     | Show current relay power on state`  
`PowerOnState     | 0 | off      | Keep relay(s) off after power on`  
`PowerOnState     | 1 | on       | Turn relay(s) on after power on`  
`PowerOnState     | 2 | toggle   | Toggle relay(s) on from last saved`  
`PowerOnState     | 3            | (default) Turn relay(s) on as last saved`  
`PowerOnState     | 4            | Turn relay(s) on and disable further relay control`  
`PowerOnState     | 5            | After a pulsetime period, Turn relay(s) on and disable further relay control`

by DEFAULT the relay(s) will power on with the last saved state on a reboot/restart.

## Side effects with using MQTT messages

If MQTT is defined and PowerRetain is used the last state will be stored permanently in MQTT database.

`PowerRetain  |              | Show current MQTT power retain state`  
`PowerRetain  | 0 | off      | (default) Disable MQTT power retain on status update`  
`PowerRetain  | 1 | on       | Enable MQTT power retain on status update`

Stored retain message in your MQTT broker will always ***override the PowerOnState*** and is usually the cause for "ghost switching".

### Clearing retained messages
You can use [Tasmota Device Manager](https://github.com/jziolkowski/tdm) (TDM) to clear all retained messages for a device with a single click.

![Tasmota Device Manager](https://i.postimg.cc/C1kPFMFP/tdmdemo.png)

or do it manually.

To check, if there is a retain value set for the power switch monitor topic `cmnd/+/power` in a MQTT client (recomended [MQTT.fx](https://mqttfx.jensd.de/) for Windows or [Eclipse Mosquitto](https://mosquitto.org/) in linux).

>Using mosquitto:
>
>`mosquitto_sub -p 1883 -u <username> -P <password> -t cmnd/+/power`

If there are retained messages there should be an output similar to: (the "r1" shows that this message was retained)

`Client mosqsub/3795-raspberryp received PUBLISH (d0, q0, r1, m0, 'cmnd/sonoff/power', ... (1 bytes))`  
`on`  
`Client mosqsub/3795-raspberryp received PUBLISH (d0, q0, r1, m0, 'cmnd/sonoff/power', ... (1 bytes))`  
`off`  
`Client mosqsub/3795-raspberryp received PUBLISH (d0, q0, r1, m0, 'cmnd/sonoff/power', ... (1 bytes))`  
`on`

`cmnd/+/power` could also show something different depending what you have defined as IN folder for commands. If you have more relays "power" needs to be replaced by power1, power2 and so on respectively, or use "cmnd/#". Be aware that MQTT does **NOT SUPPORT** wildcards such as "cmnd/+/Power?"

`#define SUB_PREFIX             "cmnd" `

Now you can see, if there are messages stored that Power ON/OFF and need to be deleted. To delete send empty message to topic `cmnd/%topic%/power`.

>Using mosquitto:
>
>`mosquitto_pub -p 1883 -u <username> -P <password> -d -n -r -t cmnd/sonoff/power`
>
>The -n sends an empty key and the -r sets the retain flag to store this change permanently

