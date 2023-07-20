### Hardware overview
[DS18B20 temperature sensor](https://www.analog.com/media/en/technical-documentation/data-sheets/DS18B20.pdf) is quite frequently used to accurately acquire temperature. [This breakout board](https://github.com/BeeHive-org/BeeHive/tree/master/hardware/PCBs/temp_breakout) can work with up to 6 sensors. The way it works is due to so-called "1-wire interface" because each DS18B20 has a unique 64-bit serial code. More on Micropython implementation is on [the official documentation website](https://docs.micropython.org/en/v1.8.2/esp8266/esp8266/tutorial/onewire.html).
### Safety
Do not connect or disconnect connectors while power is ON. All adjustments must be done ONLY when power is OFF.
### 3D model
![temp sensor](https://github.com/BeeHive-org/BeeHive/blob/master/hardware/PCBs/temp_breakout/temp_breakout_3D.png?raw=true)