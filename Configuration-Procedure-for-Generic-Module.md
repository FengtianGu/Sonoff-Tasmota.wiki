[**Digiblur DIY Tutorial**](https://youtu.be/5Oa27pCHtYo)

Once you have selected the module type as Generic and saved the configuration, return the the module type configuration dialog.
1. Set every GPIO (excluding, at first,  "dedicated" GPIO such as Tx/Rx & GPIO0/GPIO2, etc.) each assigned to one of the available `RelayX` relays.

   **a.** Save the configuration. Once the device reboots, use web GUI toggle buttons to find which of the GPIO "attached" virtual buttons on the GUI control relays and LEDs on the device.

   **b.** If you are unable to control some of the relays or LEDs on the device, they may be attached to the "dedicated" GPIO. Set those GPIO to an unused RelayX and repeat step 1a.

   _c._ Once you have found which GPIO control which relays and LEDs, set these "active" GPIO to associate them with the corresponding RelayX or LEDX. Proper operation may dictate the use regular or inverted (RelayXi/LEDXi) settings.

2. Set every remaining GPIO (excluding, at first,  "dedicated" like Tx/Rx & GPIO0/GPIO2) to Switches. Save configuration. Display Status 8 (sensors) in the Console to see the current state of the GPIO. Then, while pressing the button(s), display Status 8 again. Whichever GPIO changes state is the GPIO tied to the button. If none change state, then configure the "dedicated" GPIO and retry. Change the GPIO to a Button (may need to determine whether the internal pull-up is used or not - ButtonXn for no pull-up or normally-closed). If you want to use short-press/long-press ( Control multiple devices from one TASMOTA smart switch), configure the button as a Switch instead.
3. Set remaining GPIO to None


