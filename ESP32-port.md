## ESP32 port
### Current status (2018-05-16)
- context saving and restoring (implementing the core's ```thread``` inteface) is implemented and tested
- interrupt handling (the core's ```irq``` interface) is implemented and tested
- GPIO module ```periph_gpio``` is implemented and tested
### Current work
- Timer (hardware and software) module ```perihph_timer``` implemented and tested
### Next step
- UART ```periph_uart``` module implemented and tested
- SPI ```periph_spi``` module implemeneted and tested
- Harware random number generator ```periph_hwrng``` module implemented and tested
- CPU id ```periph_cpuid``` module implemented and tested
- ADC ```periph_adc``` module implemented and tested
- I2C ```periph_i2c``` module implemented and tested with ```tests/lis3mdl```
- PWM ```periph_pwm``` module implemented and tested