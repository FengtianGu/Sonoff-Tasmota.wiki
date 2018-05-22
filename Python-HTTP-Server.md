
Sonoff-Tasmota firmware can be ugraded using 'Firmware Upgrade' option on main menu and selecting an OTA URL to fetch (and flash) a new firmware on the device.

<p align="center">
  <img src="https://raw.githubusercontent.com/gtortone/Sonoff-Tasmota/development/media/fw-upgrade-menu.png">
</p>

To use this nice feature users need to deploy an HTTP server with Apache, Nginx or other software solutions switching
to superuser privileges and installing additional packages (and libraries) on his own Linux/Windows box.

Python makes available Flask (micro)framework (http://flask.pocoo.org) that can be used at different levels of complexity due to its modular architecture. A simple HTTP server (hello-world) can be developed only by *six* lines of Python code (http://flask.pocoo.org/docs/1.0/quickstart/#a-minimal-application).

A Flask application to offer Sonoff-Tasmota firmware images for OTA upgrades is available in 'tools' directory (https://github.com/arendst/Sonoff-Tasmota/blob/development/tools/fw-server.py).



