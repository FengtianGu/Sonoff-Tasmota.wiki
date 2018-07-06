### MCP230xx - Microchip MCP23008 / MCP23017 I2C GP INPUT

Technical Data from the manufacturer:
* Microchip MCP23008: [https://www.microchip.com/wwwproducts/en/MCP23008](https://www.microchip.com/wwwproducts/en/MCP23008)
* Microchip MCP23017: [https://www.microchip.com/wwwproducts/en/MCP23017](https://www.microchip.com/wwwproducts/en/MCP23017)

Although the MCP230xx chips allow for both INPUT and OUTPUT, only INPUT is supported by the driver as the main intention is not to extend output but to provide additional inputs, more specifically - inputs which are 5V tolerant.

The driver is disabled by default in the Tasmota firmware but can be enabled by uncommenting the #define USE_MCP230xx line in the user_config.h file, or added to the user_config_override.h file if you are using that option.

The ESP8266 will automatically detect whether you have connected an MCP23008 (8 input) or MCP23017 (16 input) and will provide telemetry data in accordance with how the device was configured from within the Tasmota firmware.

### Usage of the driver

The MCP230xx chip (or breakout board) must be connected to the ESP8266 and the I2C pins must be configured for the module similar to the following:

![https://github.com/andrethomas/images/raw/master/mcp230xx/Generic_Config_Menu.PNG](https://github.com/andrethomas/images/raw/master/mcp230xx/Generic_Config_Menu.PNG)

Once configured, a new option to configure the MCP230xx parameters will appear under the Configuration menu as follows:

![https://github.com/andrethomas/images/raw/master/mcp230xx/Configuration_Menu.png](https://github.com/andrethomas/images/raw/master/mcp230xx/Configuration_Menu.png)

It sometimes takes a few seconds after a reboot for the menu item to become available. Refresh the page if it does not show - if it never shows it means that the chip is not detected... check wiring and logs if the chip is detected.

Entering the marked menu item will provide the configuration for the MCP230xx chip which you have connected and will look as follows:

![https://github.com/andrethomas/images/raw/master/mcp230xx/MCP230xx_Config.PNG](https://github.com/andrethomas/images/raw/master/mcp230xx/MCP230xx_Config.PNG)

The above image is for an MCP23016 which has two 8 pin ports - PORTA bit 0 through 7 is marked as D0 through D7 whereas PORTB bit 0 through 7 is marked as D8 through D15 effectively making up a 16-bit input configuration.

If you have an MCP23008 connected it will only list 8 bits corresponding to the 8 input pins and marked as D0 through D7 on this configuration page.

Each of the input pins has two main settings:

* Enable Pullup checkbox enables the weak pull-up resistor built into the MCP230xx chip.

Each pin can be in the following modes:

* Disabled - Will not report anything in telemetry, log or to mqtt
* Input (Int on Change) - Will respond with immediate telemetry, log and mqtt for the specific pin which has changed either from 0 to 1 or from 1 to 0 (Low to High or High to Low)
* Input (Int on Low) - Will only respond with immediate telemetry, log and mqtt for the specific pin if the said pin was pulled down to ground (0, or Low)
* Input (Int on High) - Will only respond with immediate telemetry, log and mqtt for the specific pin if the said pin was pulled high to VCC (3.3V or 5V), that would be 1 or High in binary for the specific pin.

Default telemetry logging will occur for all pins as per the configured logging interval of the ESP8266 as configured in the Tasmota firmware options. The telemetry logging will push out to log and mqtt a JSON as follows:

`tele/sonoff/SENSOR = {"Time":"2018-06-30T18:31:49","MCP23008":{"D0":0, "D1":0, "D2":0, "D3":0, "D4":0, "D5":0, "D6":0, "D7":0 }}`

Again, this will depend on whether an MCP23008 or MCP23017 is used insofar that the number of pins/bits reported will be 8 or 16 respectively.

Interrupts will report for individual pins as and when the conditions which were configured are met and will look something like this:

`21:50:05 MQT: stat/sonoff/RESULT = {"Time":"2018-07-05T21:50:05","MCP230XX_INT":{"Pin":"D1", "State":0}}`
`21:50:11 MQT: stat/sonoff/RESULT = {"Time":"2018-07-05T21:50:11","MCP230XX_INT":{"Pin":"D1", "State":1}}`

The state of enabled input pins will also be reported on the main Tasmota web interface as follows:

![https://github.com/andrethomas/images/raw/master/mcp230xx/Web_Main.PNG](https://github.com/andrethomas/images/raw/master/mcp230xx/Web_Main.PNG)

Only pins that are enabled will be listed. If an input pin is disabled it will be excluded in this list.