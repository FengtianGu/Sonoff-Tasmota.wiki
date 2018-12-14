**Important:** This information is related to:
 - Sonoff-Tasmota developement version built 2018-12-13 or later
 - Home Assistant 0.84.2 or later

[Home Assistant](https://home-assistant.io/) (Hass) is an open-source home automation platform running on Python 3.

## Hass configuration - General
This page describes configuring Hass and Tasmota for MQTT device discovery.
If you don't want to use this option, please refer to:
[[Home Assistant - Manual Config|Home Assistant - Manual Config]] For Home Assistant 0.84.2 or later together with Sonoff-Tasmota developement version built 2018-12-13 or later
[[Home Assistant - Manual Config (Legacy)|Home Assistant - Manual Config (Legacy)]] For older versions of Home Assistant or Sonoff-Tasmota

Hass configuration not exposed in the UI is done by editing the file ``configuration.yaml`` which is found in folder ``.homeassistant`` at first installation.

Note: After every change to the configuration file you'll need to restart HA to make it aware of the changes. On a Debian Linux based system, use the command ``sudo systemctl restart home-assistant``.

## Hass configuration - MQTT broker

As Sonoff-Tasmota is [MQTT](https://www.home-assistant.io/components/mqtt/) based you will need to configure Home Assistant to connect to an MQTT broker. 

Home Assistant comes with an [embedded MQTT broker](https://www.home-assistant.io/docs/mqtt/broker#embedded-broker) which is easy to set up but you may want to opt for a [separate MQTT broker](https://www.home-assistant.io/docs/mqtt/broker#run-your-own) instead for better stability. A popular choice for this is the open-source [Eclipse Mosquitto](https://mosquitto.org/).

### Configure an external broker
To connect Hass to an external MQTT server, use Hass web UI:
Configuration -> Integrations -> Set up a new Integration -> MQTT
Make sure to tick the "Enable discovery" option to enable MQTT device discovery.

### Configure the embedded broker

```yaml
# Example configuration.yaml entry
mqtt:
  password: hello
```

Default username is `homeassistant` while port defaults to `1883`.

## Add Tasmota devices to Home Assistant
To ease Home Assistant configuration a feature called MQTT device discovery is made available for Tasmota switches and lights.
With MQTT device discovery, no user interaction or configuration file edit is needed.

Automatic discovery is currently supported for:
- Relay - Announced as Home Assistant `switch`
- Light (LED dimmer) - Announced as Home Assistant `light`
  - To show a relay as a Home Assistant "light" instead of as a "switch" either:
    - In Tasmota console type the following command: `SetOption30 1`
    - Use Hass component https://www.home-assistant.io/components/light.switch/
- Sensor - Announced as Home Assistant `sensor`
- Button - Announced as Home Assistant `binary sensor`
- Switch - Announced as Home Assistant `binary sensor`

For other type of devices, example entries for configuration.yaml is available in [[Home Assistant - Manual Config|Home Assistant - Manual Config]]

On each Tasmota device which should be automatically discovered by Hass, enter `SetOption19 1` in the web console.
 
By executing command `SetOption19 1` this feature is enabled and a retained MQTT message starting with topic "homeassistant..", as defined in user_config.h HOME_ASSISTANT_DISCOVERY_PREFIX, is sent containing parameters used by Home Assistant to automatically configure a device.
This means no user interaction is needed to add the device to Home Assistant.

To disable this feature and get rid of the retained message execute command SetOption19 0 and the homeassistant topic is removed from the MQTT server.
This will also remove the device from Home Assistant.

## Tips
### Tip: Make all Tasmota devices be automatically discovered

If you want all your devices to be found by Home Assistant, add an automation which will enable SetOption19 for all devices.
The automation below will be triggered each time Hass is (re)started and can also be triggered manually through the UI

```yaml
# Example automations.yaml entry
- alias: "Enable MQTT discovery for all devices"
  trigger:
    platform: homeassistant
    event: start
  action:
    - service: mqtt.publish
      data:
        topic: "cmnd/sonoffs/SetOption19"
        payload: "1"
```

### Tip: Sync power state

If the MQTT broker or Hass is restarted, or there is a WiFi outage, Tasmota device state may not be synced with Home Assistant.

The device state will always be synced each TelePeriod (every 5 minutes by default).
Use this automation to get all your (auto discovered) devices in sync, including power state, **immediately** after Home Assistant is (re)started.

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