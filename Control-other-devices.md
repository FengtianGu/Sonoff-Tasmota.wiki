## Double press & hold

It is possible to control another device from remote by using following options:

From version 5.1.6 on, hold button functionality for both the push button AND the external push button was implemented. 

If a ButtonTopic (and if [SetOption1](commands#SetOption1) (=ButtonRestrict) is `ON`) or SwitchTopic (and SwitchMode = `5` or `6`) has been defined and a button is pressed longer than define KEY_HOLD_TIME (default 4 seconds) a MQTT message like `cmnd/%topic%/POWER HOLD` will be sent. `HOLD` message can be changed with command [StateText4](commands#StateText4).

Command [`SetOption11`](commands#setoption11) `ON / OFF` allows for swapping the functionality of the push button.

These changes result in the following:

![Action matrix](https://user-images.githubusercontent.com/5904370/53020505-5129be00-3457-11e9-8bc0-17c1db303648.png)

### Example

You can control a ceiling fan from a Sonoff Touch:<br>
If your standard topic of Sonoff Touch is `light` and the ceiling fan topic is `ceilingfan` you can issue comnands 
```
buttontopic ceilingfan
setoption11 1
```
on the Sonoff Touch, to activate the double press feature.

Taken from the discussion:
[https://github.com/arendst/Sonoff-Tasmota/issues/200#issuecomment-343756826](https://github.com/arendst/Sonoff-Tasmota/issues/200#issuecomment-343756826)

[Example using Rules](https://github.com/arendst/Sonoff-Tasmota/wiki/Rules#16-using-an-external-button-with-single-press---double-press-and-hold)
