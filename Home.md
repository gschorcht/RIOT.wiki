## ESP8266

The RIOT-OS port for ESP8266 has been almost finished. There is a pull request for merge to the RIOT-OS master. 

For information about the current status of the port, see [[ESP8266 port]].

If you would like to try, just clone the repository and checkout branch ```esp8266```. Detailed instructions on installation and usage can be found in ```cpu/esp8266/README.md```. For simplicity, the precompiled toolchain from [RIOT-Xtensa-ESP8266-toolchain](https://github.com/gschorcht/RIOT-Xtensa-ESP8266-toolchain) could be used.

## ESP32

The RIOT-OS port for ESP32 is in an very early stage. Only some rudimentary functions have been implemented. Because RIOT-OS can only run on a single core, the port will only support one core of ESP32 at the moment.

For information about the current status of the port, see [[ESP32 port]].

If you would like to try, just clone the repository and checkout branch ```esp32```. Detailed instructions on installation and usage can be found in ```cpu/esp32/README.md```.