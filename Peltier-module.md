### Hardware overview
A Peltier module consists of a an H-bridge and a connector for a [ds18b20](https://docs.rs-online.com/bbac/A700000006834625.pdf) temperature sensor. The H-bridge is based on the full-bridge configuration and conists of 2 n-channel and 2 p-channel MOSFETs. Transistors are driven by a TC4420 driver. The board features LED indicators for 5V and 12V lines. Output of the module is 12V5A maximum. <br>
The board features an LC low pass filter. Components are the same as used in a 5V3A power supply and the central board. The LC filter circuitry was implemented as any Peltier element has a very quick degradation slope if used in an ON-OFF mode. ([note](http://www.rmtltd.ru/technology/tips/dc_or_pwm.php), more [information](https://electronics.stackexchange.com/questions/28634/how-to-drive-a-peltier-element)) 
### Programming module
The TC4420 driver is an inverted follower, meaning that HIGH input results in LOW output. Both drivers are being controlled directly by ESP32. The cutoff frequency value is **5.91 kHz** 
 ### Safety
Do not connect or disconnect connectors while power is ON. All adjustments must be done ONLY when power is OFF. <br>
Be cautious when working components that produce heat. Make sure to have an experiment registered and supervised by a safety officer.
### 3D model
![Peltier module](https://github.com/isobianin/BeeHive/blob/master/hardware/peltier/peltier_3D.png?raw=true)