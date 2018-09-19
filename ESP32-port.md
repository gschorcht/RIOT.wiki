### Status as requested for merge into RIOT-OS master [#9426](https://github.com/RIOT-OS/RIOT/pull/9426) (2018-09-19)
- context saving and restoring (implementing the core's ```thread``` inteface) is implemented and tested
- interrupt handling (the core's ```irq``` interface) is implemented and tested
- GPIO module ```periph_gpio``` is implemented and tested
- Hardware random number generator ```periph_hwrng``` implemented and tested
- CPU id module ```periph_cpuid``` implemented and tested
- timer module ```perihph_timer``` implemented and tested
- UART module ```periph_uart``` implemented and tested
- SPI module ```periph_spi``` implemented and tested
- shell and a lot of shell-based test applications are working
- I2C module ```periph_i2c``` implemented and tested
- PWM module ```periph_pwm``` implemented and tested
- ADC module ```periph_adc``` implemented and tested
- DAC module ```periph_dac``` implemented and tested
- RTC module ```periph_rtc``` implemented and tested
- MTD device implemented for flash that can be used with SPIFFS and VFS
- SPI RAM implemented and tested
- networking using IEEE 802.15.4 transceiver modules (MRF24J40) implemented, ```examples/gnrc_networking``` is working
- networking using built-in WiFi module and AP less ESP-NOW ```esp_now``` implemented and tested (compatible to ESP8266)
- built-in Ethernet interface (EMAC) ```esp_eth``` implemented as ```netdev``` and tested
- CAN device driver ```esp_can``` implemented and tested

### Current work
- extend built-in WiFi based networking using an AP (works already, but is still instable)

### Next steps
- try to use WiFi based ESP-MESH stack
- implement deep sleep mechanisms
- Bluetooth based networking (don't know whether it is really possible without ESP-IDF)