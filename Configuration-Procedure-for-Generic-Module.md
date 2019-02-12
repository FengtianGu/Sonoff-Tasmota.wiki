[**Digiblur DIY Tutorial**](https://youtu.be/5Oa27pCHtYo)

Once you have selected the module type as Generic and saved the configuration, return the the module type configuration dialog.
1. Set every GPIO (excluding, at first,  "dedicated" GPIO such as Tx/Rx & GPIO0/GPIO2, etc.) each assigned to one of the available `RelayX` relays.

   _a._ Save the configuration. Once the device reboots, use the web GUI virtual buttons to find which of the buttons assigned to GPIO actually control relays and LEDs on the device.

      - If you are unable to control some of the relays or LEDs on the device, they may be attached to the "dedicated" GPIO. Set those GPIO to an unused `RelayX` and repeat step _1a_.

   _b._ Once you have found which GPIO control which relays and LEDs, set these "active" GPIO to associate them with the corresponding `RelayX` or `LEDX`. Proper operation may dictate the use regular or inverted (`RelayXi`/`LEDXi`) settings.

2. Now, set every remaining GPIO (excluding, once again, remaining "dedicated" like Tx/Rx & GPIO0/GPIO2, etc.) to `Switch`es.

   _a._ Save the configuration. Once the device reboots, use the web GUI Console to run the<br>`Status 8` (sensors) command. This will display the current state of each GPIO.

   _b._ Then, while pressing each button, display Status 8 again. Whichever GPIO changes state from what was shown in step _1a_ is the GPIO tied to the button.

      - If none of the GPIO change state, then configure the "dedicated" GPIO and retry.

   _c._ Once you have found which GPIO are connected to each button, change the GPIO setting in the configuration to a `ButtonX`. You may need to determine whether the internal pull-up is used or not. If so, select `ButtonX`_**n**_. _**n**_ indicates no pull-up or normally-closed.

      - If you want to use short-press/long-press ( Control multiple devices from one TASMOTA smart switch), configure the button as a Switch instead.

3. Set remaining GPIO to None


