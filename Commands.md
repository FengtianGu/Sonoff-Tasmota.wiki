
The Sonoff-Tasmota firmware provides three powerful man machine interfaces: **MQTT**, **web** and **serial**.

### MQTT

MQTT is the recommended interaction interface. You can find all relevant details regarding MQTT in the [MQTT Essentials](http://www.hivemq.com/mqtt-essentials/) article series. You'll need an MQTT broker in place and should utilize an independent [MQTT client](http://www.hivemq.com/blog/seven-best-mqtt-client-tools) for troubleshooting. Setting up the basic MQTT environment is out of the scope of this article.

Please check the specific [MQTT Features](https://github.com/arendst/Sonoff-Tasmota/wiki/MQTT-Features) wiki page to learn more.

**Example:**

A Sonoff-Tasmota module was configured with the *FullTopic* `tasmota/%topic%/%prefix%/` and the topic setting "sonoff-mylight". We want to switch the light On and Off.

By looking at the commands table below we can learn about the [Power](https://github.com/arendst/Sonoff-Tasmota/wiki/Commands#main) command and the TOGGLE option. "Power1" represents the first relay.

* Status query:
  ```java
  tasmota/sonoff-mylight/cmnd/Power1 ←      //empty message
     ↳ tasmota/sonoff-mylight/stat/RESULT → {"POWER1":"OFF"}
     ↳ tasmota/sonoff-mylight/stat/POWER1 → OFF
  ```
  We can see, that the module's first relay is currently turned off.

* Sending a command:
  ```java
  tasmota/sonoff-mylight/cmnd/Power1 ← "TOGGLE"
     ↳ // Power for relay 1 is toggled
     ↳ tasmota/sonoff-mylight/stat/RESULT → {"POWER1":"ON"}
     ↳ tasmota/sonoff-mylight/stat/POWER1 → ON
  ```
  We've send the toggle command and received the new state confirmation.

**Side Note:** For many commands, an empty payload is a *query*. If you are using *mosquitto_pub*, you can issue an empty payload using the `-n` command line option. If your MQTT client cannot issue an empty payload, you can use the single character "?" instead.

### Web 

Commands can be executed via HTTP requests, for example:

```http
http://sonoff/cm?cmnd=Power%20TOGGLE
http://sonoff/cm?cmnd=Power%20On
http://sonoff/cm?cmnd=Power%20off
http://sonoff/cm?user=admin&password=joker&cmnd=Power%20Toggle

```
If you have set a password for web user interface access, this must be included (in plaintext) in the URL of the HTTP request, like so: 

```
http://sonoff/cm?&user=put_username_here&password=put_password_here&cmnd=Power%20On
```
### Serial

The serial interface is set to 115200 bps except for Sonoff Dual and the Sonoff RF Bridge where it is set to 19200 bps.

## Using backlog
Starting with version 5.3.0 a backlog feature is available allowing to execute several commands in sequence (chaining).
Maximum commands per request:
* Versions < 5.12.0i = 16/request
* Versions >= 5.12.0i = 30/request 

Examples of this command are:
```
Backlog status 1; power 2; delay 20; power 2; status 4
Backlog ssid1 myssid; password1 mypassword
http://sonoff/cm?user=admin&password=joker&cmnd=Backlog%20Power%20Toggle%3BPower1%20off
You have to encode space(%20) and ;(%3B)
```

## Command Overview

- Every command used without a parameter (payload) returns current setting.
- Instead of `0` you can use `off` and instead of `1` you can use `on`
- Replace `<x>` in a command with the appropriate index number. Leave it empty to use the first available.
- In commands with parameters `x..y` you can use any number from and including `x` to `y`

>`Power` will return the status of Relay1

>`Power ON` turns Relay1 on

>`Power1 1` also turns Relay1 on


Command tables  |	.        |	.	  |	.	
:--------------:|:--------------:|:--------------:|:--------------:|	
[Main](#main)	|[MQTT](#mqtt-commands)|[Power monitoring](#power-monitoring-specific)|[RF 433Mhz bridge](#sonoff-rf-bridge-433)	
[Management](#management)|[Timers](#timers)|[RGB(WW/CW) LED light](#pwm-led-light-specific)|[IR remote control](#irremote)	
[Sensor](#sensor)|[Logging](#logging)|[Addressable LED (WS28XX, Neopixel and similar)](#addressable-led-specific)|[MP3 Player](#mp3-player)	
[Wi-Fi](#wi-fi)|[SetOption Overview](#setoption-overview)|[Serial Bridge](#serial-bridge)|[Domoticz](#domoticz)<BR>[KNX](#knx)
### Main

Command			|	Description with options
---:			|	---------------------------------------------------------------------------
<a id="BlinkCount">	BlinkCount	</a>	|	Number of blinks<BR> `0` = blink many times before restoring power state <BR> `1..32000` = set how many blinks before restoring power state
<a id="BlinkTime">	BlinkTime	</a>	|	Time in 0.1 Sec to blink/toggle power for relay <BR> `2..3600` = set BlinkTime with 0.1 seconds increment
<a id="ButtonDebounce">	ButtonDebounce	</a>	|	User control over button debounce timing <BR>`40..1000` = set button debounce time in ms. Default is `40`
<a id="FanSpeed">	FanSpeed	</a>	|	Fan speed control *([iFan02](Sonoff-iFan02) module only)* <BR>`0` = turn fan OFF <BR> `1..3` = set fan speed <BR> `+` = increase fan speed <BR>`-` = decrease fan speed <BR>
<a id="Interlock">	Interlock	</a>	|	Relay interlock mode and group selection. Introduced in [v6.4.1.11](https://github.com/arendst/Sonoff-Tasmota/pull/5014)<BR>`0` = set self-locking mode for all relays *(default)* <BR> `1` = set interlock mode for selected relays
<a id="Interlock">	Interlock	</a>	|	Add up to 8 relays in 1 to 4 interlock groups, each separated by a space. For example<BR> `1,2 3,4` = Group Relay1 and Relay2 in group 1 and Relay3 and Relay4 in group 2 (_note the space between the two group declarations_) <BR> `1,2,3` = group Relay1, Relay2 and Relay3 in a single interlock group <BR>`1 3 2,4` = Relay1 is in group 1, Relay3 in group 2, Relay2 and Relay4 in group 3
<a id="LedPower">	LedPower	</a>	|	LED power state as on or off <BR> `0` = turn LED OFF and LedState OFF <BR> `1` = turn LED ON and LedState OFF<BR>(Use `Backlog LEDPower 0; SetOption31 1` to disable LED even when Wi-Fi or MQTT is not connected)
<a id="LedState">	LedState	</a>	|	Manage LED state<BR> `0` = disable use of LED as much as possible <BR> `1` = show power state on LED (LED on when power on) *(inverted for Sonoff Touch/T1)*<BR> `2` = show MQTT subscriptions as a LED blink<BR> `3` = show power state and MQTT subscriptions as a LED blink<BR> `4` = show MQTT publications as a LED blink<BR> `5` = show power state and MQTT publications as a LED blink<BR> `6` = show all MQTT messages as a LED blink<BR> `7` = show power state and MQTT messages as a LED blink<BR>
<a id="Power">	Power\<x\>	</a>	|	Control Relay\<x\> power state, also resetting its PulseTime\<x\> <BR> `0` / `off` = turn Relay\<x\>'s power OFF <BR> `1` / `on` = turn Relay\<x\>'s power ON <BR> `2` / `toggle` = toggle power of Relay\<x\> <BR> `3` / `blink` = blink power of Relay\<x\> <BR> `4` / `blinkoff` = stop blinking power of Relay\<x\> <BR>
<a id="PowerOnState">	PowerOnState	</a>	|	Control relay state after powering on or reboot. [More information](PowerOnState-Configuration) <BR> `0` / `off` = keep relay(s) OFF after power on <BR> `1` / `on` = turn relay(s) ON after power on <BR> `2` / `toggle` = toggle relay(s) on from last saved <BR> `3` = turn relay(s) on as last saved *(default)* <BR> `4` = turn relay(s) on and disable further relay control <BR> `5` = after a pulsetime period turn relay(s) on (acts as inverted PulseTime mode) <BR>
<a id="PowerRetain">	PowerRetain	</a>	|	MQTT [power retain state](PowerOnState-Configuration#side-effects-with-using-mqtt-messages)<BR> `0` / `off` = disable MQTT power retain on status update *(default)* <BR> `1` / `on` = enable MQTT power retain on status update <BR>
<a id="PulseTime">	PulseTime\<x\>	</a>	|	Set PulseTime of relay\<x\> in 0.1 seconds <BR> `0` / `off` = disable use of PulseTime for Relay\<x\> *(default)* <BR> `1..111` = set PulseTime for Relay\<x\> in 0.1 seconds increments <BR> `112..64900` = set PulseTime for Relay\<x\> with 1 seconds increment starting with 12 seconds (add 100 to desired interval in seconds, e.g. 113 = 13 seconds and 220 = 120 seconds) <BR>
<a id="SwitchDebounce">	SwitchDebounce	</a>	|	User control over switch debounce timing <BR> `40..1000` = set switch debounce time in ms. Default is `40`
<a id="SwitchMode">	SwitchMode\<x\>	</a>	|	[Switch mode](Buttons-and-Switches#switchmode) <BR> `0` = toggle *(default)* <BR> `1` = follow (0 = off, 1 = on) <BR> `2` = inverted follow (0 = on, 1 = off) <BR> `3` = pushbutton (default 1, 0 = toggle) <BR> `4` = inverted pushbutton (default 0, 1 = toggle) <BR> `5` = pushbutton with hold (default 1, 0 = toggle, Hold = hold) <BR> `6` = inverted pushbutton with hold (default 0, 1 = toggle, hold = hold) <BR> `7` = pushbutton toggle (0 = toggle, 1 = toggle)
SetOption			|	[`SetOption11`](#SetOption11) - Swap pushbutton single and double press functionality<BR>[`SetOption13`](#SetOption13) - Allow immediate action on single button press<BR>[`SetOption26`](#SetOption26) - Use indexes even when only one relay is present<BR>[`SetOption31`](#SetOption31) - Disable Wi-Fi LED status blinking<BR>[`SetOption32`](#SetOption32) - Set hold interval before sending hold action

### Management				
Command			|	Description with options
---:			|	-------------------------------------------------------------------------------------------------------------------------
<a id="Backlog">	Backlog	</a>	|	List of commands to be executed in sequence separated by  `;`<BR> See [Using Backlog](#using-backlog) for examples.
<a id="Delay">	Delay	</a>	|	`2..3600` = set delay between two backlog commands with 0.1 second increment
<a id="Emulation">	Emulation	</a>	|	`0` = disable emulation<BR>`1` = enable Belkin WeMo emulation for Alexa<BR>`2` = enable Hue Bridge emulation for Alexa
<a id="Event">	Event	</a>	|	Execute an event to trigger a rule as [documented](Rules)
<a id="FriendlyName">	FriendlyName\<x\>	</a>	|	`1` = Reset friendly name to user_config(_override).h value<BR>`<value>` = set friendly name (32 char limit)
<a id="Gpios">	Gpios	</a>	|	Show list of available sensors and devices by name and index 
<a id="Gpio">	Gpio	</a>	|	Show current GPIO usage for current module
<a id="Gpio">	Gpio\<x\>	</a>	|	`<sensor>` = configure [sensor](https://github.com/arendst/Sonoff-Tasmota/blob/0658ae19599e88432bbb20348f1d49279276acd7/sonoff/sonoff_template.h#L192) to Gpio\<x\>
<a id="I2Cscan">	I2Cscan	</a>	|	Scan I2C bus and show addresses for found devices
<a id="Mem">	Mem\<x\>	</a>	|	Manage up to 5 variables stored on flash (x = `1..5`)<BR>`<value>` = store a string value in a variable<BR>`"` = clear stored value in Mem\<x\>
<a id="Modules">	Modules	</a>	|	Show available modules by name and index
<a id="Module">	Module	</a>	|	Displays active module by name and index<BR>`<x>` = switch to Module\<x\> and restart
<a id="OtaUrl">	OtaUrl	</a>	|	Display current OTA URL<BR> `1` = Reset OtaUrl to user_config(_override).h value<BR> `url` = set address for OTA (100 char limit)
<a id="Pwm">	Pwm	</a>	|	Display current PWM setting for enabled channels<BR>
<a id="Pwm">	Pwm\<x\>	</a>	|	`0..1023` = set PWM\<x\> channel to value
<a id="PwmFrequency">	PwmFrequency	</a>	|	`1` = reset PWM frequency to 880Hz<BR>`100..4000` = set PWM frequency (100Hz to 4kHz)
<a id="PwmRange">	PwmRange	</a>	|	`1` = reset maximum PWM range to 1023<BR>`255..1023` = set maximum PWM range
<a id="Reset">	Reset	</a>	|	`1` = reset sonoff parameters to user_config(_override).h values and restart<BR>`2` = erase flash, reset sonoff parameters to user_config(_override).h values and restart<BR> `3` = erase flash SDK parameters and restart<BR> `4` = reset sonoff parameters to user_config(_override).h values but retain Wi-Fi credentials and restart<BR> `5` = erase all flash and reset parameters to firmware defaults but keep Wi-Fi settings and restart<BR>`6` = erase all flash and reset parameters to firmware defaults but keep Wi-Fi and MQTT settings and restart *(from 6.4.1.18)*<BR>*(Erase of flash can take a few seconds to complete and there is no output during the erase process on the serial or web console)*
<a id="Restart">	Restart	</a>	|	`1` = restart device<BR>`99` = force restart device without configuration save
<a id="Rule">	Rule\<x\>	</a>	|	Create up to 3 [rules](Rules) with a 511 character limit (x = `1..3`) <BR>`0` = disable Rule\<x\><BR>`1` = enable Rule\<x\><BR>`2` = toggle Rule\<x\><BR>`3` = disable one-shot detection<BR>`5` = enable one-shot detection<BR>`6` = toggle one-shot detection<BR>`8` = disable stop-on-error after exception restart<BR>`9` = enable stop-on-error after exception restart<BR>`10` = toggle stop-on-error after exception restart<BR>`<value>` = define [Rule\<x\>](Rules)<BR>`+<value>` = append to [Rule\<x\>](Rules)<BR>`"` = clear Rule\<x\>
<a id="RuleTimer">	RuleTimer\<x\>	</a>	|	Up to eight timers to be used as countdown event (x = `1..8`)<BR>`0..32766` = set countdown rule timer in seconds
<a id="Template">	Template	</a>	|	Show current [Template](Templates)<BR>`0` = create template from active module<BR>`1..69` = create template from a supported module<BR>`{..}` = create a template with a [JSON string](Templates#explanation-of-template-properties)
<a id="SaveData">	SaveData	</a>	|	`0` = save parameter changes only manually<BR>`1` = save parameter changes every second *(default)*<BR>`2..3600`= save parameter changes every x second 
<a id="Sleep">	Sleep	</a>	|	`0` = turn sleep off<BR>`1..250` = set sleep duration in mSec to enable energy saving *(default = `50`)*
<a id="State">	State	</a>	|	Show current device state in `%prefix%/%topic%/RESULT` topic
<a id="Status">	Status	</a>	|	Show abbreviated [status information](JSON-Status-Responses#basic-response)<BR>`0` = show basic status information<BR>`1` = show more status information<BR>`2` = show firmware information<BR>`4` = show memory information<BR>`5` = show network information<BR>`6` = show MQTT information<BR>`7` = show time information<BR>`8` = show connected sensor information<BR>`9` = show power thresholds *(only on modules with power monitoring)*<BR>`10` = same as `Status 8` *(kept for backwards compatibility)*<BR>`11` = show information equal to `TelePeriod` state message
<a id="Timezone">	Timezone	</a>	|	`-13..13` = set timezone<BR>`99` = use timezone configured with `TimeDST` and `TimeSTD`
<a id="TimeDST">	TimeSTD<BR>TimeDST	</a>	|	Set standard (STD) and daylight saving (DST) timezones<BR>`0` = reset timezone parameters to user_config(_override).h values<BR> `H` = hemisphere (`0` = northern hemisphere / `1` = southern hemisphere)<BR>`W` = week (`0` = last week of month, `1..4` = first .. fourth)<BR>`M` = month (`1..12`)<BR>`D` = day of week (`1..7` = sunday saturday saturday<BR>`h` = hour (`0..23`)<BR>`T` = timezone (`-780..780`)(offset from UTC in **MINUTES** - 780min/60min=13hrs)
<a id="Upgrade">	Upgrade	</a>	|	`1` = download firmware from `OtaUrl` and restart<BR>`<value>` = download firmware from `OtaUrl` if \<value\> is higher than device version
<a id="Upload">	Upload	</a>	|	`1` = download firmware from `OtaUrl` and restart<BR>`<value>` = download firmware from `OtaUrl` if \<value\> is higher than device version
<a id="Var">	Var\<x\>	</a>	|	Manage up to 5 variables stored in memory (x = `1..5`)<BR>`<string>` = store a string value in a variable<BR>`"` = clear stored value in Var\<x\>
<a id="Add">	Add\<x\>	</a>	|	`<value>` = add value to Var\<x\>
<a id="Sub">	Sub\<x\>	</a>	|	`<value>` = subtract value to Var\<x\>
<a id="Mult">	Mult\<x\>	</a>	|	`<value>` = multiply value to Var\<x\>
<a id="Scale">	Scale\<x\>	</a>	|	Scale value from a low and high limit to another low and high limits and save in Var\<x\><BR>`v` = value: the number to scale<BR>`fl` = fromLow: the lower bound of the value’s current range<BR>`fh` = fromHigh: the upper bound of the value’s current range<BR>`tl` = toLow: the lower bound of the value’s target range<BR>`th` = toHigh: the upper bound of the value’s target range
<a id="CalcRes">	CalcRes	</a>	|	`0..7` = set number of decimals to be used in `Add`, `Sub`, `Mult` and `Scale`
	
### Sensor
Command			|	Description with options
---:			|	-------------------------------------------------------------------------------------------------------------------------
<a id="Altitude">	Altitude	</a>	|	Set altitude<BR>`-30000..30000` - altitude in meters
<a id="AmpRes">	AmpRes	</a>	|	Current sensor resolution<BR>`0..3` - maximum number of decimal points
<a id="Counter">	Counter\<x\>	</a>	|	Counter sensors<BR> `0` - reset Counter\<x\><BR> `1..64900` - preset Counter\<x\><BR>`-1..64900` - decrease Counter\<x\><BR>`+1..64900` - increase Counter\<x\>
<a id="CounterDebounce">	CounterDebounce	</a>	|	Counter debounce time<BR> `0` - turn off counter debounce<BR> `1..3200` - set counter debounce in msec
<a id="CounterType">	CounterType\<x\>	</a>	|	Counter type configuration<BR>`0` - set Counter\<x\> as pulse Counter<BR>`1` - set Counter\<x\> as pulse Timer
<a id="EnergyRes">	EnergyRes	</a>	|	Energy sensor resolution<BR>`0..5` - maximum number of decimal points
<a id="HumRes">	HumRes	</a>	|	Humidity sensor resolution<BR>`0..3` - maximum number of decimal points
<a id="PressRes">	PressRes	</a>	|	Pressure sensor resolution<BR>`0..3` - maximum number of decimal points
<a id="Sensor13">	Sensor13	</a>	|	[INA219](https://github.com/arendst/Sonoff-Tasmota/blob/304ac6fe44c9ba9aca4478036555e9eaa442dc9b/sonoff/xsns_13_INA219.ino) calibration Mode<BR>`0` - set INA219 calibration to max 32V and 2A<BR>`1` - set INA219 calibration to max 32V and 1A<BR>`2` - set INA219 calibration to max 16V and 0.4A
<a id="Sensor15">	Sensor15	</a>	|	Automatic Baseline Correction for [MH-Z19B](MH-Z19B)<BR>`0` - enabled *(default)*<BR>`1` - disabled<BR>`2` - start Zero Point Calibration
<a id="Sensor27">	Sensor27	</a>	|	[APDS-9960](APDS-9960) sensor mode<BR>`0` - enable light level and proximity / disable gesture mode *(default)* <BR> `1` - enable gesture mode/ disable light level and proximity<BR> `2` - enable gesture mode with half gain / disable light and proximity<BR>`3..255` - Set [ATIME register](APDS-9960#known-issues) for different integration times
<a id="TempRes">	TempRes	</a>	|	Temperature sensor resolution<BR>`0..3` - maximum number of decimal points
<a id="VoltRes">	VoltRes	</a>	|	Voltage sensor resolution<BR>`0..3` - maximum number of decimal points
<a id="WattRes">	WattRes	</a>	|	Power sensor resolution<BR>`0..3` - maximum number of decimal points
SetOption			|	[`SetOption8`](#SetOption8) - set temperature unit standard (Celsius/Fahrenheit)<BR>[`SetOption18`](#SetOption18) - set status of signal light paired with CO2 sensor

### Wi-Fi

Command          | Payload     | Description                                                                   | Min. Version
-----------------|-------------|-------------------------------------------------------------------------------|-------------
AP               |             | Show current selected Wifi Access Point (AP)
AP               | 0           | Switch to other Wifi Access Point (AP)
AP               | 1           | Select Wifi Access Point 1 (AP)
AP               | 2           | Select Wifi Access Point 2 (AP)
Hostname         |             | Show current hostname
Hostname         | 1           | Reset hostname to `MQTT_TOPIC-<4digits>` and restart
Hostname         | \<host\>    | Set hostname (32 chars max) and restart. If \<host\> contains % the hostname will be reset to the default.
IPAddress1       |             | Show current IP address
IPAddress1       | 0.0.0.0     | Use dynamic IP addresses (DHCP) [follow this with a "restart 1" command once you complete your IP config of IP Address, subnet mask & gateway]
IPAddress1       | x.x.x.x     | Set (decimal) static IP address  [follow this with a "restart 1" command once you complete your IP config of IP Address, subnet mask & gateway]
IPAddress2       |             | Show current IP address of Gateway
IPAddress2       | x.x.x.x     | Set (decimal) IP address of Gateway [follow this with a "restart 1" command once you complete your IP config of IP Address, subnet mask & gateway]
IPAddress3       |             | Show current subnet mask
IPAddress3       | x.x.x.x     | Set (decimal) subnet mask  [follow this with a "restart 1" command once you complete your IP config of IP Address, subnet mask & gateway]
IPAddress4       |             | Show current IP address of DNS server
IPAddress4       | x.x.x.x     | Set (decimal) IP address of DNS server  [follow this with a "restart 1" command once you complete your IP config of IP Address, subnet mask & gateway]
NtpServer\<x\>   |             | Show NTP server 1 to 3 name or ip address
NtpServer\<x\>   | 0           | Set NTP server 1 to 3 name to none and restart
NtpServer\<x\>   | 1           | Reset NTP server 1 to 3 name to `user_config.h` (`NTP_SERVERx`) and restart
NtpServer\<x\>   | \<ntphost\> | Set NTP server 1 to 3 name or ip address (32 chars max)
Password         |             | Show AP1 current Wifi password
Password         | 1           | Reset AP1 Wifi password to `user_config.h` (`STA_PASS1`) and restart
Password         | \<pwd\>     | Set AP1 Wifi password (64 chars max) and restart
Password\<x\>    |             | Show APx current Wifi password
Password\<x\>    | 1           | Reset APx Wifi password to `user_config.h` (`STA_PASS1` or `STA_PASS2`) and restart
Password\<x\>    | \<pwd\>     | Set APx Wifi password (64 chars max) and restart
SSId / SSId\<x\> |             | Show APx current Wifi SSId
SSId / SSId\<x\> | 1           | Reset APx Wifi SSId to `user_config.h` (`STA_SSID1` or `STA_SSID2`) and restart
SSId / SSId\<x\> | \<ssid\>    | Set APx Wifi SSId (32 chars max) and restart
SetOption55      | 0 / off     | 0/1 to disable/enable mDNS (off = default)                                    | 6.4.1.5
SetOption56      |             | Enable wifi network scan to select strongest signal on restart                | 6.3.0.10
SetOption57      |             | Enable wifi network scan every 44 minutes to switch to +10dB stronger signal if detected | 6.3.0.10
WebPassword      |             | Show current web server Admin password for user `WEB_USERNAME`
WebPassword      | 0           | Disable use of password
WebPassword      | 1           | Reset password to value in `user_config.h` (`WEB_PASSWORD`)
WebPassword      | \<pwd\>     | Set web server Admin password for user `WEB_USERNAME` (32 chars max)
WebSend          | [\<host\>] \<command\> | Send command to host where host is hostname or IP address. If command start with a \\ it will be used as a link
WebSend          | [\<host\>:\<port\>] \<command\> | Send command to host where host is hostname or IP address
WebSend          | [\<host\>,\<user\>:\<password\>] \<command\> | Send command to host where host is hostname or IP address
WebSend          | [\<host\>:\<port\>,\<user\>:\<password\>] \<command\> | Send command to host where host is hostname or IP address
WebServer        |             | Show current web server state
WebServer        | 0 / off     | Stop web server
WebServer        | 1 / user    | Start web server in user mode
WebServer        | 2 / admin   | Start web server in admin mode
WifiConfig       |             | Show current config tool
WifiConfig       | 0           | Disable wifi config but restart (used with alternate AP)
WifiConfig       | 1           | Start smart config for 1 minute and set as current config tool
WifiConfig       | 2           | Start wifi manager (web server at 192.168.4.1) and set as current config tool
WifiConfig       | 3           | Start WPS config for 1 minute and set as current config tool
WifiConfig       | 4           | Disable wifi config but retry other AP without restart
WifiConfig       | 5           | Disable wifi config but retry same AP without restart and flash writes

### MQTT commands

Command         | Payload        | Description
----------------|----------------|-----------------------------------------------------------------------------
ButtonRetain    |                | Show current button MQTT retain flag state
ButtonRetain    | 0 / off        | (default) Disable use of MQTT retain flag
ButtonRetain    | 1 / on         | Set ButtonTopic to Topic and enable MQTT retain flag on button press
ButtonTopic     |                | Show current MQTT button topic
ButtonTopic     | 0 / off        | Disable use of MQTT button topic
ButtonTopic     | 1              | Set MQTT button topic to Topic
ButtonTopic     | 2              | Set MQTT button topic to compile time define `MQTT_BUTTON_TOPIC`
ButtonTopic     | \<topic\>      | Set MQTT button topic (32 chars max)
FullTopic       |                | Show current MQTT fulltopic string
FullTopic       | 1              | Reset MQTT fulltopic to `user_config.h` (`MQTT_FULLTOPIC`) and restart
FullTopic       | \<fulltopic\>  | Set MQTT fulltopic (100 chars max) using optional %topic% and %prefix% and restart
GroupTopic      |                | Show current MQTT group topic
GroupTopic      | 1              | Reset MQTT group topic to `user_config.h` (`MQTT_GRPTOPIC`) and restart
GroupTopic      | \<grouptopic\> | Set MQTT group topic (32 chars max) and restart
MqttClient      |                | Show current MQTT client
MqttClient      | 1              | Reset MQTT client to `user_config.h` (`MQTT_CLIENT_ID`) and restart
MqttClient      | \<client\>     | Set MQTT client (32 chars max) and restart. May use wildcard %06X to be replaced by last six characters of MAC address
MqttFingerprint |                | (TLS only) Show current fingerprint
MqttFingerprint | \<print\>      | (TLS only) Set current fingerprint as 20 space separated bytes (59 chars max)
MqttHost        |                | Show current MQTT host
MqttHost        | 0              | Clear MQTT host field and allow mDNS to find MQTT host
MqttHost        | 1              | Reset MQTT host to `user_config.h` (`MQTT_HOST`) and restart
MqttHost        | \<host\>       | Set MQTT host (32 chars max) and restart
MqttPassword    |                | Show current MQTT password
MqttPassword    | 0              | Set MQTT password to none
MqttPassword    | 1              | Reset MQTT password to `user_config.h` (`MQTT_PASS`) and restart
MqttPassword    | \<pswrd\>      | Set MQTT password (32 chars max) and restart
MqttPort        |                | Show current MQTT port
MqttPort        | 1              | Reset MQTT port to `user_config.h` (`MQTT_PORT`) and restart
MqttPort        | \<port\>       | Set MQTT port between 2 and 32766 and restart
SetOption4      |                | Replaces MqttResponse command
MqttRetry       |                | Show current MQTT connection retry timer in seconds
MqttRetry       | 10             | (default) Set MQTT connection retry timer in seconds
MqttRetry       | 10..32000      | Set MQTT connection retry timer in seconds
MqttUser        |                | Show current MQTT user name
MqttUser        | 0              | Set MQTT user name to none
MqttUser        | 1              | Reset MQTT user name to `user_config.h` (`MQTT_USER`) and restart
MqttUser        | \<user\>       | Set MQTT user name (32 chars max) and restart
PowerRetain     |                | Show current MQTT power retain state
PowerRetain     | 0 / off        | (default) Disable MQTT power retain on status update
PowerRetain     | 1 / on         | Enable MQTT power retain on status update
Prefix1         |                | Show current MQTT command subscription prefix
Prefix1         | 1              | Reset MQTT command subscription prefix to `user_config.h` (`SUB_PREFIX`) and restart
Prefix1         | \<prefix\>     | Set MQTT command subscription prefix (10 chars max) and restart
Prefix2         |                | Show current MQTT status prefix
Prefix2         | 1              | Reset MQTT status prefix to `user_config.h` (`PUB_PREFIX`) and restart
Prefix2         | \<prefix\>     | Set MQTT status prefix (10 chars max) and restart
Prefix3         |                | Show current MQTT telemetry prefix
Prefix3         | 1              | Reset MQTT telemetry prefix to `user_config.h` (`PUB_PREFIX2`) and restart
Prefix3         | \<prefix\>     | Set MQTT telemetry prefix (10 chars max) and restart
Publish         | \<topic\> \<payload\> | Publish any topic and optional payload
Publish2        | \<topic\> \<payload\> | Publish any topic and optional payload with retain
SensorRetain    |                | Show current sensor MQTT retain flag state
SensorRetain    | 0 / off        | (default) Disable use of sensor MQTT retain flag
SensorRetain    | 1 / on         | Enable MQTT retain flag on message tele/sonoff/SENSOR
SetOption2      |                | Show current Units state
SetOption2      | 0 / off        | (default) Do not show units to messages
SetOption2      | 1 / on         | Add units to messages
SetOption3      |                | Show current MQTT state
SetOption3      | 0 / off        | Disable MQTT
SetOption3      | 1 / on         | Enable MQTT
SetOption4      |                | Show current MQTT response state
SetOption4      | 0 / off        | Return response as RESULT topic
SetOption4      | 1 / on         | Return response as Command topic
SetOption10     |                | Show current LWT action when changing topic
SetOption10     | 0 / off        | (default) When topic changes drop retained old topic LWT
SetOption10     | 1 / on         | When topic changes send old topic retained LWT offline
StateText1      |                | Show current Off state text
StateText1      | \<text\>       | Set Off state text (10 chars max)
StateText2      |                | Show current On state text
StateText2      | \<text\>       | Set On state text (10 chars max)
StateText3      |                | Show current Toggle state text
StateText3      | \<text\>       | Set Toggle state text (10 chars max)
StateText4      |                | Show current button Hold state text
StateText4      | \<text\>       | Set button Hold state text (10 chars max)
SwitchRetain    |                | Show current button MQTT retain flag state
SwitchRetain    | 0 / off        | (default) Disable use of MQTT retain flag
SwitchRetain    | 1 / on         | Set ButtonTopic to Topic and enable MQTT retain flag on button press
SwitchTopic     |                | Show current MQTT switch topic
SwitchTopic     | 0              | Disable use of MQTT switch topic
SwitchTopic     | 1              | Set MQTT switch topic to Topic
SwitchTopic     | 2              | Set MQTT switch topic to compile time define `MQTT_SWITCH_TOPIC`
SwitchTopic     | \<topic\>      | Set MQTT switch topic (32 chars max)
TelePeriod      |                | Show current telemetry period in seconds
TelePeriod      | 0 / off        | Disable telemetry messages
TelePeriod      | 1              | Reset telemetry period to `user_config.h` (`TELE_PERIOD`)
TelePeriod      | \<secs\>       | Set telemetry period between 10 and 3600 seconds
Topic           |                | Show current MQTT topic
Topic           | 1              | Reset MQTT topic to `user_config.h` (`MQTT_TOPIC`) and restart
Topic           | \<topic\>      | Set MQTT topic (32 chars max) AND button topic and restart
SetOption2      |                | Replaces Units command


### Timers
To control a device locally 16 Timers are available. They can be configured with the Timer\<x\> command following by a JSON string with optional parameters. Full command examples are:
```
Timer1 {"Arm":1,"Time":"02:23","Window":0,"Days":"--TW--S","Repeat":1,"Output":1,"Action":1}
Timer4 {"Arm":1,"Time":"16:23","Window":15,"Days":"SM00TF0","Repeat":0,"Output":2,"Action":2}
```
When define USE_SUNRISE is enabled commands ``Latitude`` and ``Longitude`` together with parameter mode become available. In that case the Time value is ALWAYS used as an offset so make sure to set it to 00:00 if no offset is wanted.
```
Timer1 {"Arm":1,"Mode":2,"Time":"-2:23","Window":0,"Days":"11TW11S","Repeat":1,"Output":1,"Action":1}
```

Command			|	Description with options
---:			|	---------------------------------------------------------------------------
<a id="Latitude">	Latitude	</a>	|	`<value>` = set latitude
<a id="Longitude">	Longitude	</a>	|	`<value>` = set longitude
<a id="Timers">	Timers	</a>	|	Timers control<BR> `0` = disable all timers<BR>`1` = enable all timers<BR>`2` = toggle all timers<BR>
<a id="Timer">	Timer\<x\>	</a>	|	Parameters for Timer\<x\> where x = `1..16`<BR>`0` - clear parameters for Timer\<x\><BR>`1..16` = copy Timer\<y\> parameters to Timer\<x\><BR>`{ ... }` = set all or individual parameters using JSON string with values from the following table
				
JSON 			|	Timer\<x\> JSON values
---:			|	---------------------------------------------------------------------------
Arm			|	`0` = disarm or disable timer<BR>`1` = arm or enable timer
Mode			|	`0` = use clock time<BR>`1` = Use local sunrise time using `Longitude`, `Latitude` and `Time` offset<BR>`2` = use local sunset time using `Longitude`, `Latitude` and `Time` offset
Time			|	`hh:mm` = set time in hours `0 .. 23` and minutes `0 .. 59`<BR>`-hh:mm` = set time in offset hours `-11 .. 12` and minutes `0 .. 59` (used with `Mode 1` and `Mode 2`)
Window			|	`0..15` = add or substract a random number of minutes to `Time`
Days			|	`SMTWTFS` = set day of weeks mask where `0` or `-` = OFF and any different character = ON
Repeat			|	`0` = allow timer only once<BR>`1` = repear timer execution
Output			|	`1..16` = select an output to be used if no rule is enabled
Action			|	`0` = turn output OFF<BR> `1` = turn output ON<BR>`2` = TOGGLE output<BR>`3` = BLINK output using [BlinkCount](#BlinkCount) parameters or execute a rule when enabled 

### Logging

Command         | Payload   | Description
----------------|-----------|--------------------------------------------------------
LogHost         |           | Show current syslog host
LogHost         | 1         | Reset syslog host to `user_config.h` (`SYS_LOG_HOST`)
LogHost         | \<host\>  | Set syslog host (32 chars max)
LogPort         |           | Show current syslog port
LogPort         | 1         | Reset syslog port to `user_config.h` (`SYS_LOG_PORT`)
LogPort         | \<port\>  | Set syslog port between 2 and 32766
SerialLog       |           | Show current serial log level
SerialLog       | 0 / off   | Disable Hardware Serial Bridge and disable serial logging
SerialLog       | 1         | Disable Hardware Serial Bridge and Show only error messages
SerialLog       | 2         | Disable Hardware Serial Bridge and Show error and info messages
SerialLog       | 3         | Disable Hardware Serial Bridge and Show error, info and debug messages
SerialLog       | 4         | Disable Hardware Serial Bridge and Show all messages
SysLog          |           | Show current syslog level
SysLog          | 0 / off   | Disable syslog logging
SysLog          | 1         | Show only error messages
SysLog          | 2         | Show error and info messages
SysLog          | 3         | Show error, info and debug messages
SysLog          | 4         | Show all messages
WebLog          |           | Show current Web log level
WebLog          | 0 / off   | Disable Web logging
WebLog          | 1         | Show only error messages
WebLog          | 2         | Show error and info messages
WebLog          | 3         | Show error, info and debug messages
WebLog          | 4         | Show all messages

### SetOption Overview

### Management				
Command			|	Description with options
---:			|	-----------------------------------------------------------------------------------------
<a id="Backlog">	Backlog	</a>	|	List of commands to be executed in sequence separated by  `;`<BR> See [Using Backlog](#using-backlog) for examples.
<a id="Delay">	Delay	</a>	|	`2..3600` = set delay between two backlog commands with 0.1 second increment
<a id="Emulation">	Emulation	</a>	|	`0` = disable emulation<BR>`1` = enable Belkin WeMo emulation for Alexa<BR>`2` = enable Hue Bridge emulation for Alexa
<a id="Event">	Event	</a>	|	Execute an event to trigger a rule as [documented](Rules)
<a id="FriendlyName">	FriendlyName\<x\>	</a>	|	`1` = Reset friendly name to user_config(_override).h value<BR>`<value>` = set friendly name (32 char limit)
<a id="Gpios">	Gpios	</a>	|	Show list of available sensors and devices by name and index 
<a id="Gpio">	Gpio	</a>	|	Show current GPIO usage for current module
<a id="Gpio">	Gpio\<x\>	</a>	|	`<sensor>` = configure [sensor](https://github.com/arendst/Sonoff-Tasmota/blob/0658ae19599e88432bbb20348f1d49279276acd7/sonoff/sonoff_template.h#L192) to Gpio\<x\>
<a id="I2Cscan">	I2Cscan	</a>	|	Scan I2C bus and show addresses for found devices
<a id="Mem">	Mem\<x\>	</a>	|	Manage up to 5 variables stored on flash (x = `1..5`)<BR>`<value>` = store a string value in a variable<BR>`"` = clear stored value in Mem\<x\>
<a id="Modules">	Modules	</a>	|	Show available modules by name and index
<a id="Module">	Module	</a>	|	Displays active module by name and index<BR>`<x>` = switch to Module\<x\> and restart
<a id="OtaUrl">	OtaUrl	</a>	|	Display current OTA URL<BR> `1` = Reset OtaUrl to user_config(_override).h value<BR> `url` = set address for OTA (100 char limit)
<a id="Pwm">	Pwm	</a>	|	Display current PWM setting for enabled channels<BR>
<a id="Pwm">	Pwm\<x\>	</a>	|	`0..1023` = set PWM\<x\> channel to value
<a id="PwmFrequency">	PwmFrequency	</a>	|	`1` = reset PWM frequency to 880Hz<BR>`100..4000` = set PWM frequency (100Hz to 4kHz)
<a id="PwmRange">	PwmRange	</a>	|	`1` = reset maximum PWM range to 1023<BR>`255..1023` = set maximum PWM range
<a id="Reset">	Reset	</a>	|	`1` = reset sonoff parameters to user_config(_override).h values and restart<BR>`2` = erase flash, reset sonoff parameters to user_config(_override).h values and restart<BR> `3` = erase flash SDK parameters and restart<BR> `4` = reset sonoff parameters to user_config(_override).h values but retain Wi-Fi credentials and restart<BR> `5` = erase all flash and reset parameters to firmware defaults but keep Wi-Fi settings and restart<BR>`6` = erase all flash and reset parameters to firmware defaults but keep Wi-Fi and MQTT settings and restart *(from 6.4.1.18)*<BR>*(Erase of flash can take a few seconds to complete and there is no output during the erase process on the serial or web console)*
<a id="Restart">	Restart	</a>	|	`1` = restart device<BR>`99` = force restart device without configuration save
<a id="Rule">	Rule\<x\>	</a>	|	Create up to 3 [rules](Rules) with a 511 character limit (x = `1..3`) <BR>`0` = disable Rule\<x\><BR>`1` = enable Rule\<x\><BR>`2` = toggle Rule\<x\><BR>`3` = disable one-shot detection<BR>`5` = enable one-shot detection<BR>`6` = toggle one-shot detection<BR>`8` = disable stop-on-error after exception restart<BR>`9` = enable stop-on-error after exception restart<BR>`10` = toggle stop-on-error after exception restart<BR>`<value>` = define [Rule\<x\>](Rules)<BR>`+<value>` = append to [Rule\<x\>](Rules)<BR>`"` = clear Rule\<x\>
<a id="RuleTimer">	RuleTimer\<x\>	</a>	|	Up to eight timers to be used as countdown event (x = `1..8`)<BR>`0..32766` = set countdown rule timer in seconds
<a id="Template">	Template	</a>	|	Show current [Template](Templates)<BR>`0` = create template from active module<BR>`1..69` = create template from a supported module<BR>`{..}` = create a template with a [JSON string](Templates#explanation-of-template-properties)
<a id="SaveData">	SaveData	</a>	|	`0` = save parameter changes only manually<BR>`1` = save parameter changes every second *(default)*<BR>`2..3600`= save parameter changes every x second 
<a id="Sleep">	Sleep	</a>	|	`0` = turn sleep off<BR>`1..250` = set sleep duration in mSec to enable energy saving *(default = `50`)*
<a id="State">	State	</a>	|	Show current device state in `%prefix%/%topic%/RESULT` topic
<a id="Status">	Status	</a>	|	Show abbreviated [status information](JSON-Status-Responses#basic-response)<BR>`0` = show basic status information<BR>`1` = show more status information<BR>`2` = show firmware information<BR>`4` = show memory information<BR>`5` = show network information<BR>`6` = show MQTT information<BR>`7` = show time information<BR>`8` = show connected sensor information<BR>`9` = show power thresholds *(only on modules with power monitoring)*<BR>`10` = same as `Status 8` *(kept for backwards compatibility)*<BR>`11` = show information equal to `TelePeriod` state message
<a id="Timezone">	Timezone	</a>	|	`-13..13` = set timezone<BR>`99` = use timezone configured with `TimeDST` and `TimeSTD`
<a id="TimeDST">	TimeSTD<BR>TimeDST	</a>	|	Set standard (STD) and daylight saving (DST) timezones<BR>`0` = reset timezone parameters to user_config(_override).h values<BR> `H` = hemisphere (`0` = northern hemisphere / `1` = southern hemisphere)<BR>`W` = week (`0` = last week of month, `1..4` = first .. fourth)<BR>`M` = month (`1..12`)<BR>`D` = day of week (`1..7` = sunday saturday saturday<BR>`h` = hour (`0..23`)<BR>`T` = timezone (`-780..780`)(offset from UTC in **MINUTES** - 780min/60min=13hrs)
<a id="Upgrade">	Upgrade	</a>	|	`1` = download firmware from `OtaUrl` and restart<BR>`<value>` = download firmware from `OtaUrl` if \<value\> is higher than device version
<a id="Upload">	Upload	</a>	|	`1` = download firmware from `OtaUrl` and restart<BR>`<value>` = download firmware from `OtaUrl` if \<value\> is higher than device version
<a id="Var">	Var\<x\>	</a>	|	Manage up to 5 variables stored in memory (x = `1..5`)<BR>`<string>` = store a string value in a variable<BR>`"` = clear stored value in Var\<x\>
<a id="Add">	Add\<x\>	</a>	|	`<value>` = add value to Var\<x\>
<a id="Sub">	Sub\<x\>	</a>	|	`<value>` = subtract value to Var\<x\>
<a id="Mult">	Mult\<x\>	</a>	|	`<value>` = multiply value to Var\<x\>
<a id="Scale">	Scale\<x\>	</a>	|	Scale value from a low and high limit to another low and high limits and save in Var\<x\><BR>`v` = value: the number to scale<BR>`fl` = fromLow: the lower bound of the value’s current range<BR>`fh` = fromHigh: the upper bound of the value’s current range<BR>`tl` = toLow: the lower bound of the value’s target range<BR>`th` = toHigh: the upper bound of the value’s target range
<a id="CalcRes">	CalcRes	</a>	|	`0..7` = set number of decimals to be used in `Add`, `Sub`, `Mult` and `Scale`

### Power monitoring specific
Command         | Payload       | Description                                              | Min. Version
----------------|---------------|----------------------------------------------------------|-------------
AmpRes          |               | Show current Current Resolution
AmpRes          | 0..3          | Set Current Resolution
CurrentHigh     |               | Show current current high threshold value
CurrentHigh     | 0 / off       | (default) Disable current high threshold
CurrentHigh     | \<milliamps\> | Set current high threshold value
CurrentLow      |               | Show current current low threshold value
CurrentLow      | 0 / off       | (default) Disable current low threshold
CurrentLow      | \<milliamps\> | Set current low threshold value
CurrentSet      | \<milliamps\> | Auto-calibrate current to a target value
EnergyRes       |               | Show current Energy Resolution
EnergyRes       | 0..5          | Set Energy Resolution
EnergyReset     |               | Show Energy Total, Yesterday and Today
EnergyReset1    | 0..42500      | ((P)Re)Set Energy Today in Wh
EnergyReset2    | 0..42500      | ((P)Re)Set Energy Yesterday in Wh
EnergyReset3    | 0..42500000   | ((P)Re)Set Energy Total in Wh
FreqRes         |               | Show current Frequency Resolution                        | 6.2.1.5
FreqRes         | 0..3          | Set Frequency Resolution                                 | 6.2.1.5
FrequencySet    | \<hertz\>     | Auto-calibrate frequency to a target value               | 6.2.1.5
MaxPower        |               | Show current maximum power allowed setting
MaxPower        | 0 / off       | Disable use maximum power monitoring
MaxPower        | \<watt\>      | Set maximum allowed power
MaxPowerHold    |               | Show current time in seconds to stay over MaxPower before power off
MaxPowerHold    | 1             | Set default time to 10 seconds to stay over MaxPower before power off
MaxPowerHold    | \<seconds\>   | Set time in seconds to stay over MaxPower before power off
MaxPowerWindow  |               | Show current time in seconds to stay power off before re-applying power up to 5 times
MaxPowerWindow  | 1             | Set default time to 30 seconds to stay power off before re-applying power up to 5 times
MaxPowerWindow  | \<seconds\>   | Set time in seconds to stay power off before re-applying power up to 5 times
PowerDelta      | 0             | Disable reporting on power change
PowerDelta      | 1             | Enable reporting on 80% power change
PowerDelta      | \<percentage\> | Enable reporting on percentage power change to send an MQTT telemetry message
PowerHigh       |               | Show current power high threshold value
PowerHigh       | 0 / off       | (default) Disable power high threshold
PowerHigh       | \<watt\>      | Set power high threshold value to send an MQTT telemetry message
PowerLow        |               | Show current power low threshold value
PowerLow        | 0 / off       | (default) Disable power low threshold
PowerLow        | \<watt\>      | Set power low threshold value to send an MQTT telemetry message
PowerSet        | \<watt\>      | Auto-calibrate power to a target value
SetOption21     | 1 / on        | Enable reporting Energy usage while power off
SetOption33     |               | Show Sonoff Pow Max_Power_Retry value
SetOption33     | 1..250        | Set Sonoff Pow Max_Power_Retry from 1 to 250 
Status          | 8             | Show Power usage
Status          | 9             | Show Power thresholds
VoltageHigh     |               | Show current voltage high threshold value
VoltageHigh     | 0 / off       | (default) Disable voltage high threshold
VoltageHigh     | \<voltage\>   | Set voltage high threshold value
VoltageLow      |               | Show current voltage low threshold value
VoltageLow      | 0 / off       | (default) Disable voltage low threshold
VoltageLow      | \<voltage\>   | Set voltage low threshold value
VoltageSet      | \<volt\>      | Auto-calibrate voltage to a target value
VoltRes         |               | Show current Voltage Resolution
VoltRes         | 0..3          | Set Voltage Resolution
WattRes         |               | Show current Power Resolution
WattRes         | 0..3          | Set Power Resolution

Note: Beside results initiated by a command (synchronous) you can get asynchronous results initiated by rule trigger, telemetry event, and other changed device related values. See ["Pushing result using Telemetry"](https://github.com/arendst/Sonoff-Tasmota/wiki/Sonoff-Pow-and-Pow-R2#push-result-using-telemetry) for further descriptions.

### PWM LED light specific
Command         | Payload   | Description
----------------|-----------|--------------------------------------------------------
Channel\<x\>    |           | Show current channel color where x is 1(red), 2(green), 3(blue), 4(cold), 5(warm)
Channel\<x\>    | 0..100    | Set channel dimmer value from 0 to 100%
Color           |           | Show current color setting as CCWW, RRGGBB, RRGGBBWW or RRGGBBCCWW
Color           | \<red\>,\<green\>,\<blue\> | Set color to decimal values
Color           | #\<value\>   | Set color to hexadecimal value
Color           | \<CCWW\>  | (Sonoff Led) Set color to CCWW hexadecimal value
Color           | \<RRGGBB\>   | (WS2812, H801, MagicHome) Set color to RRGGBB hexadecimal value
Color           | \<RRGGBBWW\> | (AiLight, H801, MagicHome) Set color to RRGGBBWW hexadecimal value
Color           | \<RRGGBBCCWW\> | (Sonoff B1) Set color to RRGGBBCCWW hexadecimal value
Color           | 1         | Set color to Red
Color           | 2         | Set color to Green
Color           | 3         | Set color to Blue
Color           | 4         | Set color to Orange
Color           | 5         | Set color to Light Green
Color           | 6         | Set color to Light Blue
Color           | 7         | Set color to Amber
Color           | 8         | Set color to Cyan
Color           | 9         | Set color to Purple
Color           | 10        | Set color to Yellow
Color           | 11        | Set color to Pink
Color           | 12        | Set color to White
Color           | +         | Set next color out of 12
Color           | -         | Set previous color out of 12
Color2          | #\<value\>   | Set color to hexadecimal value but adjust to current Dimmer value
CT              |           | (Sonoff B1 and Led) Show current Color Temperature (153 = Cold, 500 = Warm)
CT              | 153..500  | (Sonoff B1 and Led) Set color temperature from cold to warm
CT              | +         | Increment CT in 10 steps
CT              | -         | Decrement CT in 10 steps
Dimmer          |           | Show current dimmer setting from 0 to 100%
Dimmer          | 0..100    | Set dimmer value from 0 to 100%
Dimmer          | +         | Increment brightness in 10 steps
Dimmer          | -         | Decrement brightness in 10 steps
Fade            |           | Show current fade state
Fade            | 0 / off   | (default) Do not use fade
Fade            | 1 / on    | Use fade
HsbColor        |           | Show current Hue, Saturation and Brightness
HsbColor        | \<hue\>,\<sat\>,\<bri\> | Set Hue, Saturation and Brightness
HsbColor1       | \<hue\>   | Set Hue
HsbColor2       | \<sat\>   | Set Saturation
HsbColor3       | \<bri\>   | Set Brightness
LedTable        |           | Show current Led table intensity correction state
LedTable        | 0 / off   | (default) Do not use Led table for intensity correction
LedTable        | 1 / on    | Use Led table for intensity correction
Scheme          |           | Show current selected scheme
Scheme          | 0         | (default) Use a single color for all pixels in light/strip/ring
Scheme          | 1         | (= Wakeup) Start wake up sequence
Scheme          | 2         | Cycle through RGB colors using speed option
Scheme          | 3         | Cycle through RBG colors using speed option
Scheme          | 4         | Random cycle through colors using speed and fade options
Scheme          | +         | Set next Scheme
Scheme          | -         | Set previous Scheme
SetOption15     |           | Show current PWM control mode
SetOption15     | 0 / off   | Allow Pwm command control
SetOption15     | 1 / on    | (default) Disable Pwm command and allow control by Dimmer or Color commands
SetOption17     | 0 / off   | Respond with hex color string
SetOption17     | 1 / on    | Respond with comma-separated decimal string
SetOption20     | 1 / on    | Enable changing Dimmer value without turning power on
Speed           |           | Show current fade speed selection
Speed           | 1..20     | Select desired fade speed from 1 = fast to 20 = very slow
Speed           | +         | Increase Speed
Speed           | -         | Decrease Speed
Wakeup          |           | Start wake up sequence from Off to Dimmer value
Wakeup          | 0..100    | Start wake up sequence from Off to provided Dimmer value
WakeupDuration  |           | Show current wake up light duration in seconds
WakeupDuration  | 1..3600   | Set wake up light duration in seconds


### Addressable LED specific

Command            | Payload    | Description
-------------------|------------|------------------------------------------------------
Color              | \<red\>,\<green\>,\<blue\> | Set color to decimal values
Color              | #RRGGBB    | (WS2812x) Set Color to hexadecimal value
Color              | #RRGGBBWW  | (SK6812) Set Color to hexadecimal value
Color2             | #\<value\> | Set color to hexadecimal value but adjust to current Dimmer value
Color3             |            | Show current seconds clock hand color setting as RRGGBB
Color3             | \<RRGGBB\> | Set seconds clock hand color to RRGGBB hexadecimal value
Color4             |            | Show current minutes clock hand color setting as RRGGBB
Color4             | \<RRGGBB\> | Set minutes clock hand color to RRGGBB hexadecimal value
Color5             |            | Show current hour clock hand color setting as RRGGBB
Color5             | \<RRGGBB\> | Set hour clock hand color to RRGGBB hexadecimal value
Color6             |            | Show current marker color setting as RRGGBB
Color6             | \<RRGGBB\> | Set marker color to RRGGBB hexadecimal value
Led1..Led\<count\> |            | Show specific led current color as RRGGBB
Led1..Led\<count\> | \<RRGGBB\> | Set specific led to desired color RRGGBB
Pixels             |            | Show current pixel count
Pixels             | \<count\>  | Set amount of pixels in strip or ring up to 512 and reset Rotation
Rotation           |            | Show current rotation in pixel count
Rotation           | \<count\>  | Set amount of pixels to rotate strip or ring up to Pixels value
Scheme             |            | Show current selected scheme
Scheme             | 0          | (default) Use a single color for all pixels in light/strip/ring
Scheme             | 1          | (= Wakeup) Start wake up sequence
Scheme             | 2          | Cycle through RGB colors using speed option
Scheme             | 3          | Cycle through RBG colors using speed option
Scheme             | 4          | Random cycle through colors using speed and fade options
Scheme             | 5          | Show clock
Scheme             | 6          | Show incandescent pattern
Scheme             | 7          | Show RGB pattern
Scheme             | 8          | Show Christmas pattern
Scheme             | 9          | Show Hanukkah pattern
Scheme             | 10         | Show Kwanzaa pattern
Scheme             | 11         | Show rainbow pattern
Scheme             | 12         | Show fire pattern
SetOption16        |            | Show LED reverse (clock Scheme)
SetOption16        | 0          | (default) LED clock-wise mode
SetOption16        | 1          | Set LED counter-clock-wise mode
SetOption20        | 1 / on     | Enable changing Dimmer value without turning power on
Width(1)           |            | Show current led group width
Width(1)           | 0..4       | Set led group width used by Schemes 6 - 12
Width2             |            | Show current width of the seconds clock hand 
Width2             | 0..30      | Set the width of the seconds clock hand 
Width3             |            | Show current width of the minutes clock hand
Width3             | 0..30      | Set the width of the minutes clock hand 
Width4             |            | Show current width of the hour clock hand 
Width4             | 0..30      | Set the width of the hour clock hand 

### Serial Bridge
Both Hardware and Software Serial Bridge are supported.
Hardware Serial Bridge uses GPIO1 (Tx) and GPIO3 (Rx) pins of your device.
Software Serial Bridge can use any other GPIO to be selected with command ``GPIOxx 67``, ``GPIOxx 68`` or Web Module Configuration options ``SerBr Tx`` and ``SerBr Rx``.

#### Hardware Serial Bridge commands

Command         | Payload        | Description
----------------|----------------|----------------------------------------------------------------
Baudrate        |                | Show current serial baudrate
Baudrate        | 1              | Set to default baudrate of 115200 bps
Baudrate        | \<baudrate\>   | Set to baudrate
SerialDelimiter |                | Show current serial delimiter
SerialDelimiter | 1..127         | Set serial delimiter to decimal ASCII code
SerialDelimiter | 128            | Only allow ASCII characters 32 to 127 in response text
SerialDelimiter | 129..255       | Disable serial delimiter
SerialDelimiter | \<\\escapechar\> | Set serial delimiter to escape character code
SerialDelimiter | \<non-number\> | Set serial delimiter to ASCII character
SerialLog       | 0 / off        | Disable Hardware Serial Bridge and disable serial logging
SerialLog       | 1              | Disable Hardware Serial Bridge and Show only error messages
SerialLog       | 2              | Disable Hardware Serial Bridge and Show error and info messages
SerialLog       | 3              | Disable Hardware Serial Bridge and Show error, info and debug messages
SerialLog       | 4              | Disable Hardware Serial Bridge and Show all messages
SerialSend      | \<text\>       | Disable Serial logging and send text to serial port ending with "\n"
SerialSend2     | \<text\>       | Disable Serial logging and send text to serial port
SerialSend3     | \<text\>       | Disable Serial logging, replace escape characters and send text to serial port
SerialSend4     | \<binary\>     | Disable Serial logging and send binary data to serial port. Data in serial response messages is encoded as hex strings.
SerialSend5     | \<hextext\>    | Disable Serial logging and send hex text to serial port. Data in serial response messages is encoded as hex strings.

#### Software Serial Bridge commands
Expect possible communication errors when additional sensors are configured.

Command         | Payload        | Description
----------------|----------------|----------------------------------------------------------------
SBaudrate       |                | Show current Software Serial baudrate
SBaudrate       | 1              | Set to default baudrate of 9600 bps
SBaudrate       | \<baudrate\>   | Set to baudrate
SerialDelimiter |                | Show current serial delimiter
SerialDelimiter | 1..127         | Set serial delimiter to decimal ASCII code
SerialDelimiter | 128            | Only allow ASCII characters 32 to 127 in response text
SerialDelimiter | 129..255       | Disable serial delimiter
SerialDelimiter | \<\\escapechar\> | Set serial delimiter to escape character code
SerialDelimiter | \<non-number\> | Set serial delimiter to ASCII character
SSerialSend     |                | Disable hex string response
SSerialSend4    |                | Enable hex string response
SSerialSend     | \<text\>       | Send text to Software Serial port ending with "\n"
SSerialSend2    | \<text\>       | Send text to Software Serial port
SSerialSend3    | \<text\>       | Replace escape characters and send text to Software Serial port
SSerialSend4    | \<binary\>     | Send binary data to Software serial port. Data in serial response messages is encoded as hex strings.
SSerialSend5    | \<hextext\>    | Send hex text to Software serial port. Data in serial response messages is encoded as hex strings.

### Sonoff RF Bridge 433

Command      | Payload     | Description
-------------|-------------|---------------------------------------------------------------------------------------------
SetOption28  |             | Enable hex (0) or decimal (1) RF signal receive data representation
RfCode       |             | Show last send 24-bit user code
RfCode       | 1..8388607  | Send 24-bit user code using RfSync, RfLow and RfHigh timing
RfCode       | #1..#7FFFFF | Send 24-bit hexadecimal user code using RfSync, RfLow and RfHigh timing
RfHigh       |             | Show high pulse time in microseconds
RfHigh       | 1           | Reset high pulse time to 840 microseconds
RfHigh       | 2..32767    | Set high pulse time in microseconds
RfHigh       | #2..#7FFF   | Set high pulse time in hexadecimal microseconds
RfHost       |             | Show 16-bit host part of user code
RfHost       | 1           | Reset 16-bit host part of user code to 11802 (#2E1A)
RfHost       | 2..32767    | Set 16-bit host part of user code
RfHost       | #2..7FFF    | Set 16-bit host part of user code in hexadecimal
RfKey\<x\>   |             | Send learned or default RF data for RfKey1 to RfKey16
RfKey\<x\>   | 1           | Send default RF data for RfKey1 to RfKey16 using RfSync, RfLow, RfHigh and RfHost parameters
RfKey\<x\>   | 2           | Learn RF data for RfKey1 to RfKey16
RfKey\<x\>   | 3           | Unlearn RF data for RfKey1 to RfKey16
RfKey\<x\>   | 4           | Save RF data using RfSync, RfLow, RfHigh and last RfCode parameters
RfKey\<x\>   | 5           | Show default or learnt RF data
RfLow        |             | Show low pulse time in microseconds
RfLow        | 1           | Reset low pulse time to 270 microseconds
RfLow        | 2..32767    | Set low pulse time in microseconds
RfLow        | #2..#7FFF   | Set low pulse time in hexadecimal microseconds
RfSync       |             | Show start sync pulse time in microseconds
RfSync       | 1           | Reset start sync pulse time to 8470 microseconds
RfSync       | 2..32767    | Set start sync pulse time in microseconds
RfSync       | #2..#7FFF   | Set start sync pulse time in hexadecimal microseconds

With EFM8BB1 RF chip firmware update support (released 20180604) the following commands become useful when the firmware has been updated by the provided Portisch firmware in folder tools/fw_efm8bb1.

Command      | Payload | Description
-------------|---------|---------------------------------------------------------------------------
RfRaw        |         | Show current state. Off for iTead default firmware, On for Portisch firmware support
RfRaw        | 0       | (Default on restart) Set iTead default firmware support and messages
RfRaw        | 1       | Set Portisch firmware support and messages
RfRaw        | 166 or AAA655 | (Portisch) Start sniffing/reading RF signals disabling iTead default RF handling
RfRaw        | 167 or AAA755 | (Portisch) Stop sniffing/reading RF signals enabling iTead default RF handling
RfRaw        | 168 or AAA855 | (Portisch) Transmiting iTead default RF protocols
RfRaw        | 169 or AAA955 | (Portisch) Start sniffing and learning predefined protocols
RfRaw        | 176 or AAB055 | (Portisch) Bucket Transmitting using command 0xB0
RfRaw        | 177 or AAB155 | (Portisch) Start Bucket sniffing using command 0xB1
RfRaw        | 192 or AAC000C055 | (Portisch) Beep - 00C0 is the length of the sound
RfRaw        | 255 or AAFF55 | (Portisch) Show Rf firmware version
RfRaw        | \<Hexadecimal\> | (Portisch) Data to be send to RF chip

### IRremote

Using IRsend as documented below it is possible to send the same IR code in decimal or hexadecimal notation using the 0x prefix:
```
IRsend {"Protocol":"NEC","Bits":32,"Data":2170978686}
IRsend {"Protocol":"NEC","Bits":32,"Data":0x8166817E}
IRsend 0,926,844,958,832,1798,868,902,848,900,870,900,852,908,918,958,794,934,874,928,1738,934,856,1764
```
See [Linux Infrared Remote Control (LIRC)](http://www.lirc.org/) for more information.

| Command | Payload                   | Description                                          | Min. Version
| --------|---------------------------|------------------------------------------------------|-------------
| IRsend  |                           | Send IR remote control as JSON encapsulated command.
|         | `{"Protocol": "<proto>",` | \<proto\> is NEC, SONY, RC5, RC6, DISH, JVC, PANASONIC or SAMSUNG
|         |  `"Bits": 1..32`          | bits are the required number of data bits or for PANASONIC the address.
|         |  `"Data": 1..(2^32)-1}`   | data is the data frame as 32 bit decimal.
|         |                           |
|         | `{"Protocol": "<proto>",` | \<proto\> is NEC, SONY, RC5, RC6, DISH, JVC, PANASONIC or SAMSUNG
|         |  `"Bits": 1..32`          | bits are the required number of data bits or for PANASONIC the address.
|         |  `"Data": 0x1..0xFFFFFFFF}` | data is the data frame as 32 bit hexadecimal.
|         |                           |
|         | \<frequency\>,\<rawdata1\>,\<rawdata2\>,.. | Send IR remote control as RAW command.
|         |                           |
| IRhvac  | `{"Vendor": "<Toshiba/Mitsubishi/LG/Fujitsu>",` | Send IR remote control data to Toshiba, Mitsubishi, LG or Fujitsu HVAC
|         |  `"Power": <0/1>,`                         | 
|         |  `"Mode": "<Hot/Cold/Dry/Auto>",`          |
|         |  `"FanSpeed": "<1/2/3/4/5/Auto/Silence>",` |
|         |  `"Temp": <17..30>}`                       |
| SetOption29 |                | Enable hex (0) or decimal (1) IR signal receive data representation
| SetOption58 |                | Enable IR Raw data received in JSON message. See [TASMOTA Issue #2116 (comment)](https://github.com/arendst/Sonoff-Tasmota/issues/2116#issuecomment-440716483) | 6.3.0.11

### MP3 Player

The MP3 Player driver is based on the one from DF Robot. They named it [DFPlayer mini](https://www.dfrobot.com/wiki/index.php/DFPlayer_Mini_SKU:DFR0299). All MP3 Players with the identical Serial Control Command structure can be used.

| Command   | Payload                   | Description
| ----------|---------------------------|------------------------------------------------------
| MP3Track  |    \<number\>             | Play Track <Number>
| MP3Play   |                           | Play, works as a normal play on a real MP3 Player, starts at 001.mp3 file on the selected device.
| MP3Pause  |                           | Pause
| MP3Stop   |                           | Stop
| MP3Volume |   0-100                   | Set Volume
| MP3Device |   1-2                     | specify playback device, USB=1, SD-Card=2, default is 2 also after reset or power down/up
| MP3EQ     |   0-5                     | specify the EQ(0/1/2/3/4/5), 0:Normal, 1:Pop, 2:Rock, 3:Jazz, 4:Classic, 5:Bass
| MP3DAC    |   0/1                     | set dac, 1=off, 0=on, DAC is turned on (0) by default
| MP3Reset  |                           | reset the mp3 player for a fresh and default restart of it

### Domoticz

Command                | Payload | Description
-----------------------|---------|---------------------------------------------------------------------------
DomoticzIdx\<x\>       |         | Show current Domoticz relay1 to relay4 index
DomoticzIdx\<x\>       | 0 / off | (default) Disable use of Domoticz
DomoticzIdx\<x\>       | \<idx\> | Set Domoticz relay1 to relay4 index
DomoticzKeyIdx\<x\>    |         | Show current Domoticz key1 to key4 index
DomoticzKeyIdx\<x\>    | 0       | (default) Disable use of key1 to key4 index
DomoticzKeyIdx\<x\>    | \<idx\> | Set Domoticz key1 to key4 index. To use it you'll need to enable ButtonTopic too
DomoticzSensorIdx\<x\> |         | Show current Domoticz sensor1 to sensor5 index
DomoticzSensorIdx\<x\> | 0       | (default) Disable use of sensor1 to sensor5 index
DomoticzSensorIdx\<x\> | \<idx\> | Set Domoticz sensor1 to sensor5 index.
DomoticzSwitchIdx\<x\> |         | Show current Domoticz switch1 to switch4 index
DomoticzSwitchIdx\<x\> | 0       | (default) Disable use of switch1 to switch4 index
DomoticzSwitchIdx\<x\> | \<idx\> | Set Domoticz switch1 to switch4 index. To use it you'll need to enable SwitchTopic too
DomoticzUpdateTimer    |         | Show current Domoticz update timer value in seconds
DomoticzUpdateTimer    | 0 / off | (default) Disable sending interrim Domoticz status
DomoticzUpdateTimer    | 1..3600 | Send status to Domoticz between every 1 and 3600 seconds

### KNX

Command                | Payload | Description
-----------------------|---------|---------------------------------------------------------------------------
KnxTx_Cmnd\<x\>       | 0 / 1 | Send KNX Commands using the Group Address set on KNX Menu at KNX_TX\<x\> slot
KnxTx_Val\<x\>       | value | Send KNX float values using the Group Address set on KNX Menu at KNX_TX\<x\> slot
KNX_ENABLED            |       | View Status of KNX Communications
|                      | 0 / 1 | 0 - Set Disable to KNX Communications / 1 - Set Enable to KNX Communications
KNX_ENHANCED           |       | View Status of Enhanced mode for KNX Communications
|                      | 0 / 1 | 0 - Set to Disable / 1 - Set to Enable Enhanced KNX Communications Mode
KNX_PA                 |       | View the device KNX Physical Address (0.0.0 means not set)
|                      | \<x\>.\<x\>.\<x\> | Set the device KNX Physical Address (like 1.1.0)
KNX_GA                 |       | View the number of Group Address Configured to Send Data/Commands
|                      | \<x\>     | View the configuration for the Group Address number x Send Data/Commands
KNX_GA\<x\>            | \<y\>,\<z\>,\<z\>,\<z\> | Set the Group Address number \<x\> to Send Data/Commands
|                      |       | \<y\> is the parameter OPTION to send its status to the Group Address
|                      |       | \<z\>,\<z\>,\<z\> is the Group Address number to Send Data/Commands
KNX_CB                 |       | View the number of Group Address Configured to Receive Data/Commands
|                      | \<x\>     | View the configuration for the Group Address number x to Receive Data/Commands
KNX_CB\<x\>            | \<y\>,\<z\>,\<z\>,\<z\> | Set the Group Address number \<x\> to ReceiveData/Commands
|                      |       | \<y\> is the parameter OPTION to Receive its status from the Group Address
|                      |       | \<z\>,\<z\>,\<z\> is the Group Address number to Receive Data/Commands

Posible values for the parameter OPTION:

OPTION Value | Device Parameter
-----------------------|---------
1 | Relay 1
2 | Relay 2
3 | Relay 3
4 | Relay 4
5 | Relay 5
6 | Relay 6
7 | Relay 7
8 | Relay 8
9 | Button 1
10 | Button 2
11 | Button 3
12 | Button 4
13 | Button 5
14 | Button 6
15 | Button 7
16 | Button 8
17 | TEMPERATURE        
18 | HUMIDITY           
19 | ENERGY_VOLTAGE     
20 | ENERGY_CURRENT     
21 | ENERGY_POWER       
22 | ENERGY_POWERFACTOR 
23 | ENERGY_DAILY       
24 | ENERGY_START       
25 | ENERGY_TOTAL       
26 | KNX_SLOT1              
27 | KNX_SLOT2              
28 | KNX_SLOT3              
29 | KNX_SLOT4              
30 | KNX_SLOT5              
255 | EMPTY