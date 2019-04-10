If your device is similar to the existing module it is best to use that as a starting point. When you're not sure which module is suitable for your device, use module Generic (18). Once you have selected the module type and saved the configuration, return to the module type configuration dialog.

1. Set every GPIO (excluding, at first, "dedicated" GPIO's such as Tx, Rx, GPIO0, GPIO2, etc.) to one of the available `Relay<x>` relays.

   _a._ Save the configuration. Once the device reboots, use the web UI to find which of the buttons assigned to GPIO actually control relays and LED's on the device.

      - If you are unable to control some of the relays or LED's on the device, they may be attached to one of the "dedicated" GPIO's. Set those to an unused `Relay<x>` and repeat step _1a_.

   _b._ Once you have found which GPIO controls which relay and LED, set these "active" GPIO's to associate them with the corresponding `Relay<x>` or `LED<x>`. If they behave opposite of expected change them to inverted (`Relay<x>i`/`LED<x>i`).

2. Set every remaining GPIO (excluding, once again, remaining "dedicated" ones like Tx/Rx & GPIO0/GPIO2, etc.) to `Switch<x>` switches.

   _a._ Save the configuration. Once the device reboots, use the web UI Console to run `Status 8` (sensors) command. This will display the current state of each GPIO.

   _b._ While pressing each button, display `Status 8` again. Whichever GPIO changes state from what was shown in step _2a_ is the GPIO tied to the button.

      - If none of the GPIO's change state, then configure the "dedicated" GPIO and retry.

   _c._ Once you have found which GPIO's are connected to each button, change the GPIO setting in the configuration to `Button<x>`. You may need to determine whether the internal pull-up is used or not. If so, select `Button<x>n`. *`n` indicates no pull-up or normally-closed.*

> See [Using a physical pushbutton with single press, double press, and hold](https://github.com/arendst/Sonoff-Tasmota/wiki/Rules#16-using-an-external-button-with-single-press---double-press-and-hold) to control multiple devices with one button.

3. Once you have determined which GPIO's your device uses, set any remaining GPIO's to `None` and **Save** the configuration.

4. Once the device reboots, your device hardware is configured for use.

5. Since you have configured a previously unknown device, you may want to [export the template](https://github.com/arendst/Sonoff-Tasmota/wiki/Templates#exporting-your-template) and contribute it to the [templates repository](https://blakadder.github.io/templates/).

For an example check out [**Digiblur DIY Video Tutorial**](https://youtu.be/5Oa27pCHtYo) on which this article is based.