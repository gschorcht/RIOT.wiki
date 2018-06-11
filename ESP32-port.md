### Current status (2018-06-10)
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
- MTD device implemented for flash that can be used with SPIFFS and VFS

### Current work
- complete power management functions
- complete startup procedure

### Next steps
- improve clock selection
- implement some WiFi/Bluetooth based networking (if it is possible without ESP-IDF SDK at all)
- implement deep sleep mechanisms
