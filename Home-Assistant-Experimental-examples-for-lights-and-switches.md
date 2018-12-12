The examples on this page are aligned with Hass Auto Discovery mode, but require new Tasmota SW (development branch Decmember 12th 208 or newer)

## Add devices to Home assistant
Instead of relying on automatic discovery, devices can be manually added to Home Assistant.  One major advantage to manually device adds is the user maintains control of all aspects of the device configuration and usage.

### Tip: Refresh state on Home Assistant start-up without retain option

An automation can be used to send `status` command.  One example is an automation at Home Assistant startup which you can also easily trigger again via the GUI manually.  

#### Example
Edit `automations.yaml` and add:
```yaml
- alias: "Power state on HA start-up"
  trigger:
    platform: homeassistant
    event: start
  action:
    - service: mqtt.publish
      data:
        topic: "cmnd/sonoffs/state"
        payload: ""
```

This automation posts to the default "sonoffs" group topic.  Each device will send back their status message which contains relay power and light status.

### Switch
Configure the module, and on the Console run:
`SetOption4 1`
`SetOption59 1`

Home Assistant `configuration.yaml`:
Note: Use POWER1, POWER2, etc when you are using a switch with more than one relay (if SetOption26 is on you will also use POWER1 even if only one relay exists)

```yaml
switch:
  - platform: mqtt
    name: "Sonoff power"
    state_topic: "tele/sonoff/STATE"
    value_template: "{{ value_json.POWER }}"
    command_topic: "cmnd/sonoff/POWER"
    availability_topic: "tele/sonoff/LWT"
    qos: 1
    payload_on: "ON"
    payload_off: "OFF"
    payload_available: "Online"
    payload_not_available: "Offline"
    retain: false
```


If you are using your Sonoff to control a light, you may want to use the `light` component. Simply replace `switch` with `light` in the above configuration. All other settings remain the same.

If you are using a localized version (eg. de-DE) be sure to check the correct spelling and cases for the defines:
  * 'D_ONLINE' for 'payload_available' 
  * 'D_OFFLINE' for 'payload_not_available'
  * 'D_ON' for 'payload_on'
  * 'D_OFF' for 'payload_off'

Further documentation on the Home Assistant `switch` and `light` components can be found here:

https://home-assistant.io/components/switch.mqtt/

https://home-assistant.io/components/light.mqtt/

### Dimmer / PWM LED
Configure the module, and on the Console run:
`SetOption4 1`
`SetOption15 1`
`SetOption59 1`

Home Assistant `configuration.yaml`:
```yaml
light:
  - platform: mqtt
    name: "Light 1"
    command_topic: "cmnd/light1/POWER"
    state_topic: "tele/light1/STATE"
    state_value_template: "{{value_json.POWER}}"
    availability_topic: "tele/light1/LWT"
    brightness_command_topic: "cmnd/light1/Dimmer"
    brightness_state_topic: "tele/light1/STATE"
    brightness_scale: 100
    on_command_type: "brightness"
    brightness_value_template: "{{value_json.Dimmer}}"
    payload_on: "ON"
    payload_off: "OFF"
    payload_available: "Online"
    payload_not_available: "Offline"
    qos: 1
    retain: false
```

### RGB Lights
#### Any 3-channel PWM LED dimmer or AiLight
Configure the module, and on the Console run:
`SetOption4 1`
`SetOption15 1`
`SetOption17 1`
`SetOption59 1`

Home Assistant `configuration.yaml`:
```yaml
light:
  - platform: mqtt
    name: "Light 1"
    command_topic: "cmnd/light1/POWER"
    state_topic: "tele/light1/STATE"
    state_value_template: "{{value_json.POWER}}"
    availability_topic: "tele/light1/LWT"
    brightness_command_topic: "cmnd/light1/Dimmer"
    brightness_state_topic: "tele/light1/STATE"
    brightness_scale: 100
    on_command_type: "brightness"
    brightness_value_template: "{{value_json.Dimmer}}"
    rgb_command_topic: "cmnd/light1/Color2"
    rgb_state_topic: "tele/light1/STATE"
    rgb_value_template: "{{value_json.Color.split(',')[0:3]|join(',')}}"
    effect_command_topic: "cmnd/light1/Scheme"
    effect_state_topic: "tele/light1/STATE"
    effect_value_template: "{{value_json.Scheme}}"
    effect_list:
      - 0
      - 1
      - 2
      - 3
      - 4
    payload_on: "ON"
    payload_off: "OFF"
    payload_available: "Online"
    payload_not_available: "Offline"
    qos: 1
    retain: false
```

#### Led WS2812B

Configure any of the pins of the module as "WS2812B", and on the Console run:
`SetOption4 1`
`SetOption15 1`
`SetOption17 1`
`SetOption59 1`

Home Assistant `configuration.yaml`:
```yaml
light:
  - platform: mqtt
    name: "Light 1"
    command_topic: "cmnd/light1/POWER"
    state_topic: "tele/light1/STATE"
    state_value_template: "{{value_json.POWER}}"
    availability_topic: "tele/light1/LWT"
    brightness_command_topic: "cmnd/light1/Dimmer"
    brightness_state_topic: "tele/light1/STATE"
    brightness_scale: 100
    on_command_type: "brightness"
    brightness_value_template: "{{value_json.Dimmer}}"
    rgb_command_topic: "cmnd/light1/Color2"
    rgb_state_topic: "tele/light1/STATE"
    rgb_value_template: "{{value_json.Color.split(',')[0:3]|join(',')}}"
    effect_command_topic: "cmnd/light1/Scheme"
    effect_state_topic: "tele/light1/STATE"
    effect_value_template: "{{value_json.Scheme}}"
    effect_list:
      - 0
      - 1
      - 2
      - 3
      - 4
      - 5
      - 6
      - 7
      - 8
      - 9
      - 10
      - 11
      - 12
    payload_on: "ON"
    payload_off: "OFF"
    payload_available: "Online"
    payload_not_available: "Offline"
    qos: 1
    retain: false
```

### RGBW Lights

#### MagicHome Led Controller 

Configure the module as "34 MagicHome", and on the Console run:
`SetOption4 1`
`SetOption15 1`
`SetOption17 1`
`SetOption59 1`

#### Arilux LC02 

Configure the module as "18 Generic module", and on the Console run:
`SetOption4 1`
`SetOption15 1`
`SetOption17 1`
`SetOption59 1`

More info how to configure the GPIO [Arilux LC02](https://github.com/arendst/Sonoff-Tasmota/wiki/Arilux-LC02)

Home Assistant `configuration.yaml`:
```yaml
light:
  - platform: mqtt
    name: "Light 1"
    command_topic: "cmnd/light1/POWER"
    state_topic: "tele/light1/STATE"
    state_value_template: "{{value_json.POWER}}"
    availability_topic: "tele/light1/LWT"
    brightness_command_topic: "cmnd/light1/Dimmer"
    brightness_state_topic: "tele/light1/STATE"
    brightness_scale: 100
    on_command_type: "brightness"
    brightness_value_template: "{{value_json.Dimmer}}"
    white_value_state_topic: "tele/light1/STATE"
    white_value_command_topic: "cmnd/light1/Channel4"
    white_value_scale: 100
    white_value_template: "{{ value_json.Channel[3] }}"
    rgb_command_topic: "cmnd/light1/Color2"
    rgb_state_topic: "tele/light1/STATE"
    rgb_value_template: "{{value_json.Color.split(',')[0:3]|join(',')}}"
    effect_command_topic: "cmnd/light1/Scheme"
    effect_state_topic: "tele/light1/STATE"
    effect_value_template: "{{value_json.Scheme}}"
    effect_list:
      - 0
      - 1
      - 2
      - 3
      - 4
    payload_on: "ON"
    payload_off: "OFF"
    payload_available: "Online"
    payload_not_available: "Offline"
    qos: 1
    retain: false
```

### RGBWW Lights

#### Sonoff B1, or any 5-channel LED dimmer
Configure the module, and on the Console run:
`SetOption4 1`
`SetOption15 1`
`SetOption17 1`
`SetOption59 1`

You can set the following using the sonoff web interface - Console or by sending it MQTT commands
```
Fade on (optional, but makes the transitions slower)
Speed 5 (optional, but makes the transitions slower)
```

Home Assistant `configuration.yaml`:
```yaml
light:
  - platform: mqtt
    name: "Light 1"
    command_topic: "cmnd/light1/POWER"
    state_topic: "tele/light1/STATE"
    state_value_template: "{{value_json.POWER}}"
    availability_topic: "tele/light1/LWT"
    brightness_command_topic: "cmnd/light1/Dimmer"
    brightness_state_topic: "tele/light1/STATE"
    brightness_scale: 100
    on_command_type: "brightness"
    brightness_value_template: "{{value_json.Dimmer}}"
    color_temp_command_topic: "cmnd/light1/CT"
    color_temp_state_topic: "tele/light1/STATE"
    color_temp_value_template: "{{value_json.CT}}"
    rgb_command_topic: "cmnd/light1/Color2"
    rgb_state_topic: "tele/light1/STATE"
    rgb_value_template: "{{value_json.Color.split(',')[0:3]|join(',')}}"
    effect_command_topic: "cmnd/light1/Scheme"
    effect_state_topic: "tele/light1/STATE"
    effect_value_template: "{{value_json.Scheme}}"
    effect_list:
      - 0
      - 1
      - 2
      - 3
      - 4
    payload_on: "ON"
    payload_off: "OFF"
    payload_available: "Online"
    payload_not_available: "Offline"
    qos: 1
    retain: false
```