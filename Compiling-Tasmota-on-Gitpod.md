Even if we offer various Tasmota flavors, sometimes the ready-to-flash binary aren't enough.
Do you want to enable or disable some features, or simply change some parameters? Then you need to compile yourself a binary.

If you are not skilled enough or don't want to install an IDE (Integrated Development Environment) like PlatformIO or Arduino-IDE on your computer, you can compile yourself in a breeze on [Gitpod](https://www.gitpod.io/).

#### Gitpod:
is a One-Click Online IDE, running on any recent browser. All you need to use it is just link your GitHub account (or make a new one [here](https://github.com/join?source=header)).

![Gitpod login](https://i.imgur.com/irTdi4A.png)

After you successfully sign in you can start your personal project.
The fastest way to load Tasmota on Gitpod is with the following link

[https://gitpod.io#https://github.com/arendst/Sonoff-Tasmota](https://gitpod.io#https://github.com/arendst/Sonoff-Tasmota)

Gitpod will take care of all the dependency needed for you.

After loading the project, you will be greeted by the main window, presenting three main sections:

1. Explorer
2. Editor
3. Terminal

![Gitpod main screen](https://i.imgur.com/nfAYnwM.png)

Explorer is the first place you need to look if you want to edit your configuration.

#### :warning: ATTENTION:
Users are strongly advised to use the `user_config_override.h` file for most changes and not the config `my_user_config.h` located under /sonoff folder.
To modify the stock configuration without changing the `my_user_config.h` file:

1. Copy this file to `user_config_override.h` (It will be ignored by Git)
2. Define your own settings below
3. On Gitpod:
   * open the file `platformio.ini` (on root directory)
   * find [common] section and uncomment `-DUSE_CONFIG_OVERRIDE` (remove the semicolon `;` at the beginning of the line) and save.

![Edit platformio.ini](https://i.imgur.com/AQml2kI.png)

You are now ready to change, add or remove all you need on your configuration file. 
When done save, now you're ready to compile.

#### COMPILING YOUR BINARY:
This action is done on terminal window with very simple commands.
The straight one is `platformio run -e sonoff`

![compile command](https://i.imgur.com/wXA4hvd.png)

With this command Gitpod will compile sonoff.bin for you.
If you like another flavor, we get you covered!

`platformio run -e [sonoff-flavor-you-like-here]`

For example:
`platformio run -e sonoff-sensors`
or
`platformio run -e sonoff-DE`

[Here](https://github.com/arendst/Sonoff-Tasmota/wiki/Builds) you can find a list of Tasmota builds with respective features supported.
Compiling time normally takes a couple of minutes, this time is directly related to the configuration you made: more feature added means more time needed to compile.
When done, you will find you binary (`firmware.bin`) on `/Sonoff-Tasmota/.pioenvs/[name of the build]/`

![folders](https://i.imgur.com/SEqyGy2.png)

You just need to download the file firmware.bin to your computer, you are now ready to flash with [Esptool](https://github.com/arendst/Sonoff-Tasmota/wiki/Esptool) or any other compatible [tool](https://github.com/arendst/Sonoff-Tasmota/wiki/Flashing).

#### Extension:
Gitpod has a browser extension (Chrome and Firefox) useful to load directly a GitHub project in your personal work-space. 

![Gitpod link](https://i.imgur.com/uEHszIn.png)

More information [here](https://www.gitpod.io/docs/20_Browser_Extension/).