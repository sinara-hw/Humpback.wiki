Humpback is general purpose STM32/ESP32/OrangePi/Beaglebone baseboard with FPGA, one upstream  and 2 downstream EEM ports.

It has same ICE40HX8K-CT256 FPGA as Banker
It provides support for: 

- Nucleo 144 (compatible with Arduino), 
- Beaglebone Black, Orange Pi Zero, 
- Wiznet (2x UART only) 
- ESP32 which uses same code and tools as ESP8266 but has 2 CPU cores and much more memory.  It has ufl antenna connector for WiFi and Bluetooth so one can attach SMA pigtail to the 3D printed panel and gain wifi access. It is supported by Arduino so remote logging or control using MQTT with i.e.

All common ports like I2C, UARTs, SPI are routed together to save pins.
All SBCs have access to FPGA configuration pins so they can load the FPGA directly without supporting FLASH. 
All dedicated pins were connected to individual FPGA pins. 

![Humpback](Humpback_v1.0_top_small.jpg)

# Usage, firmware, gateware

* Scripts and notes on [usage with OrangePi](https://github.com/airwoodix/sinara-humpback-notes)
* [Flashing via I2C](https://github.com/quartiq/kasli-i2c/blob/master/flash_banker.py)