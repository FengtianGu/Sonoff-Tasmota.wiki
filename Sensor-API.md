This wiki page is an attempt to document the Tasmota sensor API for sensor driver development.

# Directory/file structure
Sensor libraries are located in the `lib/` directory. Sensor drivers are located in the `sonoff/` directory. The filename of the sensor driver is `xsns_<driver_ID>_<driver_name>.ino`, e.g. `xsns_05_ds18b20.ino` where `<driver_ID>` is a _unique_ number between 01 and 90 and `<driver_name>` is a human-readable name of the driver.

# API structure
## Pre-processor directives
Conditional compiling of a sensor driver is achieved by commenting/uncommenting a pre-processor directive of the scheme `USE_<driver_name>` in `user_config.h`. Accordingly the driver code has to be wrapped in `#ifdef USE_<driver_name> ... #endif  // USE_<driver_name>`. Any Sensor driver must contain a pre-processor directive defining the driver ID by the scheme `#define XSNS_<driver_ID>`.

## Callback function

Any sensor driver needs a callback function following the scheme
```
// Conditional compilation of driver
#ifdef USE_<driver_name>

// Define driver ID
#define XSNS_<driver_ID>

/**
 * The callback function Xsns<driver_ID>() interfaces Tasmota with the sensor driver.
 *
 * It provides the Tasmota callback IDs.
 *
 * @param   byte    callback_id  Tasmota function ID.
 * @return  boolean              Return value.
 * @pre     None.
 * @post    None.
 *
 */
boolean Xsns<driverID>(byte callback_id) {

  // Set return value to `false`
  boolean result = false;

  // Check if I2C interface mode
// if(i2c_flg) {

  // Check which callback ID is called by Tasmota
  switch (callback_id) {
    case FUNC_PRE_INIT:
      break;
    case FUNC_INIT:
      break;
    case FUNC_LOOP:
      break;
    case FUNC_EVERY_50_MSECOND:
      break;
    case FUNC_EVERY_SECOND:
      break;
    case FUNC_PREP_BEFORE_TELEPERIOD:
      break;
    case FUNC_JSON_APPEND:
      break;
#ifdef USE_WEBSERVER
    case FUNC_WEB_APPEND:
      break;
#endif // USE_WEBSERVER
    case FUNC_SAVE_BEFORE_RESTART:
      break;
    case FUNC_COMMAND:
      break;
    case FUNC_MQTT_SUBSCRIBE:
      break;
    case FUNC_MQTT_INIT:
      break;
    case FUNC_MQTT_DATA:
      break;
    case FUNC_SET_POWER:
      break;
    case FUNC_SHOW_SENSOR:
      break;
    case FUNC_RULES_PROCESS:
      break;
    case FUNC_FREE_MEM
      break;
  }
// } // if(i2c_flg)

  // Return boolean result
  return result;
}
#endif // USE_<driver_name>
```


## Callback IDs

### FUNC_PRE_INIT
???

### FUNC_INIT
This callback ID is called when sensor drivers should be initialized.

### FUNC_LOOP
???

### FUNC_EVERY_50_MSECOND
This callback ID is called every 50 milliseconds, e.g. for near real-time operation

### FUNC_EVERY_SECOND
This callback ID is called every second.

### FUNC_PREP_BEFORE_TELEPERIOD
This callback ID is called before TELEPERIOD and is intended to make provision for your sensor to be ready for polling during FUNC_JSON_APPEND or FUNC_WEB_APPEND for example, amongst the other function call options used by your sensor in the boolean Xsns<driverID>(byte callback_id) function as referenced above.

You would normally want to make sure you've detected and initialised before it is used by JSON_APPEND etc so that its ready to serve data.

The generally accepted way to use this would be to detect your sensor and once this is done set a sensor value accordingly so that the function does not use unnecessary resources during future calls, for example:
```
void MySensorDetect()
{
  if (MySensorDetected) { return; }
  /*
   * Perform the code which needs to be completed to
   * detect your sensor and then set MySensorDetected to
   * a non-zero value which will prevent this section
   * of your code to re-run every time the function is
   * called.
   * 
   * Under normal circumstances you'd not need to do
   * re-detect or initialise your sensor once it has been
   * done
   */
}
```

### FUNC_JSON_APPEND
This callback ID is called when `TELEPERIOD` is due to append telemetry data to the MQTT JSON string, e.g.
```
snprintf_P(mqtt_data, sizeof(mqtt_data), PSTR("{\"MPR121%c\":{\"Button%i\":%i}}"), pS->id[i], j, BITC(i,j));
```

### FUNC_WEB_APPEND
This callback ID is called when HTML code should be added to the Tasmota web-interface main page, e.g.
```
snprintf_P(mqtt_data, sizeof(mqtt_data), PSTR("%s{s}MPR121%c Button%d{m}%d{e}"), mqtt_data, pS->id[i], j, BITC(i,j));
```
It should be wrapped in `#ifdef USE_WEBSERVER ... #endif  // USE_WEBSERVER`

### FUNC_SAVE_BEFORE_RESTART
???

### FUNC_COMMAND
???

### FUNC_MQTT_SUBSCRIBE
???

### FUNC_MQTT_INIT
???

### FUNC_MQTT_DATA
???

### FUNC_SET_POWER
???

### FUNC_SHOW_SENSOR
???

### FUNC_RULES_PROCESS
???

### FUNC_FREE_MEM
???

## Useful functions

### MQTT
___
#### void MqttPublishPrefixTopic_P(uint8_t prefix, const char* subtopic, boolean retained)
This function publishes MQTT messages immediately, e.g.
```
snprintf_P(mqtt_data, sizeof(mqtt_data), PSTR("{\"MPR121%c\":{\"Button%i\":%i}}"), pS->id[i], j, BITC(i,j));
MqttPublishPrefixTopic_P(RESULT_OR_STAT, mqtt_data);
```
### Logging
___
#### void AddLog(byte loglevel)
This function adds log messages to the local logging system, e.g.
```
snprintf_P(log_data, sizeof(log_data), PSTR(D_LOG_I2C "MPR121(%c) " D_FOUND_AT " 0x%X"), pS->id[i], pS->i2c_addr[i]);
AddLog(LOG_LEVEL_INFO);
```
#### void AddLogSerial(byte loglevel)
This function adds log messages to the serial UART, e.g.
```
snprintf_P(log_data, sizeof(log_data), PSTR(D_LOG_I2C "MPR121(%c) " D_FOUND_AT " 0x%X"), pS->id[i], pS->i2c_addr[i]);
AddLogSerial(LOG_LEVEL_INFO);
```
#### void AddLogMissed(char *sensor, uint8_t misses)
???

### I2C interface
___
#### bool I2cValidRead8(uint8_t *data, uint8_t addr, uint8_t reg)
#### bool I2cValidRead16(uint16_t *data, uint8_t addr, uint8_t reg)
#### bool I2cValidReadS16(int16_t *data, uint8_t addr, uint8_t reg)
#### bool I2cValidRead16LE(uint16_t *data, uint8_t addr, uint8_t reg)
#### bool I2cValidReadS16_LE(int16_t *data, uint8_t addr, uint8_t reg)
#### bool I2cValidRead24(int32_t *data, uint8_t addr, uint8_t reg)
#### bool I2cValidRead(uint8_t addr, uint8_t reg, uint8_t size)
These functions return `true` if 1, 2, 3 or `size` bytes can be read from the I2C address `addr` and register `reg` into `*data`.
Functions with a `S` read signed data types while functions without a `S` read unsigned data types.
Functions with LE read little endian byte order while functions without LE read machine byte order.

#### uint8_t I2cRead8(uint8_t addr, uint8_t reg)
#### uint16_t I2cRead16(uint8_t addr, uint8_t reg)
#### int16_t I2cReadS16(uint8_t addr, uint8_t reg)
#### uint16_t I2cRead16LE(uint8_t addr, uint8_t reg)
#### int16_t I2cReadS16_LE(uint8_t addr, uint8_t reg)
#### int32_t I2cRead24(uint8_t addr, uint8_t reg)
These functions return 1, 2 or 3 bytes from the I2C address `addr` and register `reg`.
Functions with a `S` read signed data types while functions without a `S` read unsigned data types.
Functions with LE read little endian byte order while functions without LE read machine byte order.


#### bool I2cWrite8(uint8_t addr, uint8_t reg, uint16_t val)
#### bool I2cWrite16(uint8_t addr, uint8_t reg, uint16_t val)
#### bool I2cWrite(uint8_t addr, uint8_t reg, uint32_t val, uint8_t size)
These functions return true after successfully writing 1, 2 or `size` bytes to the I2C address `addr` and register `reg`.

#### int8_t I2cReadBuffer(uint8_t addr, uint8_t reg, uint8_t *reg_data, uint16_t len)
#### int8_t I2cWriteBuffer(uint8_t addr, uint8_t reg, uint8_t *reg_data, uint16_t len)
These functions copy `len` bytes from/to `*reg_data` starting at I2C address `addr` and register `reg`.

#### void I2cScan(char *devs, unsigned int devs_len)
This functions writes a list of I2C addresses in use into the string `*dev` with maximum length `devs_len`.

#### boolean I2cDevice(byte addr)
This functions checks if the I2C address `addr` is in use.


## Useful pre-processor directives
### PSTR("string")
This pre-processor directive saves RAM by storing strings in flash instead of RAM.