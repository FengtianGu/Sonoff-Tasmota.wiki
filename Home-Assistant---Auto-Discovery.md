(This information is related to Sonoff-Tasmota version 3.9.11 and up)

[Home Assistant](https://home-assistant.io/) (HA) is an open-source home automation platform running on Python 3.

## Hass configuration - General
Configure HA by editing the file ``configuration.yaml`` to be found in folder ``.homeassistant`` at first installation.

After every change to the configuration file you'll need to restart HA to make it aware of the changes. On my Debian Linux system I perform the command ``systemctl restart home-assistant``.

In the examples shown the Sonoff-Tasmota parameters are set:
- ``MQTT_STATUS_OFF`` in ``user_config.h`` = ``OFF``
- ``MQTT_STATUS_ON`` in ``user_config.h`` = ``ON``
- ``SUB_PREFIX`` in ``user_config.h`` = ``cmnd``
- ``PUB_PREFIX`` in ``user_config.h`` = ``stat``
- ``PUB_PREFIX2`` in ``user_config.h`` = ``tele``
- ``Mqtt`` = 1
- ``MqttHost`` = ``domus1``
- ``MqttPort`` = 1883
- ``Topic`` = ``sonoff``
- ``PowerRetain`` = 0
- ``TelePeriod`` = 300

* Note: If the power state needs to be persistent across Home Assistant reboots set the PowerRetain to 1.

## Hass configuration - MQTT broker

As Sonoff-Tasmota is [MQTT](https://www.home-assistant.io/components/mqtt/) based you will need to configure Home Assistant to connect to an MQTT broker. 

Home Assistant comes with an [embedded MQTT broker](https://www.home-assistant.io/docs/mqtt/broker#embedded-broker) which is easy to set up but you may want to opt for a [separate MQTT broker](https://www.home-assistant.io/docs/mqtt/broker#run-your-own) instead for better stability. A popular choice for this is the open-source [Eclipse Mosquitto](https://mosquitto.org/).

### Configure the embedded broker
```yaml
# Example configuration.yaml entry
mqtt:
  password: hello
```

Default username is `homeassistant` while port defaults to `1883`.

### Configure an external broker
In the following configuration example an external MQTT server is used with the hostname ``domus1``:
```yaml
mqtt:
  broker: domus1
  port: 1883
  client_id: home-assistant-1
  keepalive: 60
  username: HAUSERNAME1
  password: HAPASSWORD1
  protocol: 3.1
  birth_message:
    topic: "tele/hass1/LWT"
    payload: "Online"
    qos: 1
    retain: false
  will_message:
    topic: "tele/hass1/LWT"
    payload: "Offline"
    qos: 1
    retain: false
```

The `retain` option plays an important role in persisting states over restarts and other disruptions. If you experience that states are out of sync you probably want to review your configuration.

An in depth explanation about MQTT `retain` is available [in this video](https://youtube.com/watch?v=31IyfM1gygo).

## Add devices to Home Assistant - Automatic discovery
MQTT device discovery
To ease Home Assistant (and Domoticz #1731 and newer) configuration a feature called MQTT device discovery is made available for Tasmota switches and lights.

Automatic discovery is currently supported - and recommended - for:
- Relay - Announced as Home Assistant `switch`
- Light (LED dimmer) - Announced as Home Assistant `light`
- Sensors - Announced as Home Assistant `sensor`
- Button - Announced as Home Assistant `binary sensor`
- Switch - Announced as Home Assistant `binary sensor`

**Note: To show a relay as a Home Assistant "light" instead of as a "switch" either:**
 - In Tasmota console type the following command: `SetOption30 1`
 - Use Hass component https://www.home-assistant.io/components/light.switch/

By executing command `SetOption19 On` this feature is enabled and a retained MQTT message starting with topic "homeassistant..", as defined in user_config.h HOME_ASSISTANT_DISCOVERY_PREFIX, is sent containing parameters used by Home Assistant to automatically configure a device.
This means no user interaction is needed to add the device to Home Assistant.

To disable this feature and get rid of the retained message execute command SetOption19 Off and the homeassistant topic is removed from the MQTT server.
This will also remove the device from Home Assistant.

### Tip: Sync auto discovered devices including power state (Version with POWER State Usage)

When Home Assistant is restarted this automation will cause all devices to post the power status of relays 1-5 in case a device state was changed during a reboot.  

```yaml
- alias: "Sonoff state on HA start-up"
  trigger:
    platform: homeassistant
    event: start
  action:
    - service: mqtt.publish
      data:
        topic: "cmnd/sonoffs/backlog"
        payload: "power1 ;power2 ;power3 ;power4 ;power5"
```


### Tip: Sync auto discovered devices including power state (Version with RESULT State Usage)

When you use a partially dynamic configured environment without a persistent broker you have the risk that the device state is of sync when Home Assistant is restarted. Use this automation to get all your (auto discovered) devices in sync, including power state, when Home Assistant is started. 

```yaml
- alias: "Power state on HA start-up"
  trigger:
    platform: homeassistant
    event: start
  action:
    - service: mqtt.publish
      data:
        topic: "cmnd/sonoffs/SetOption19"
        payload: "1"
    - service: mqtt.publish
      data:
        topic: "cmnd/sonoffs/state"
        payload: "" 
```