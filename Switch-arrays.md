### Hardware overview

In order to allow to use arbitrary type and number of simple tools such as low power electronics (LEDs, fans, etc) in experiments, a set of 4 and 8 switch arrays was developed. The 4 pin version simply uses transistors as switches. The 8 pin version utilizes a 74HC595 shift register, allowing to connect more components with less amount of pins. The power fed to the element being switched can vary from **5 to 12 volts**.

### Programming switches

A 4 switch array is a simple follower meaning that if a respective pin is HIGH, a corresponding pin of the switch is HIGH too.

An 8 switch array behaves exactly like a 74HC595 shift register but transistor switches allow bigger currents to flow through given loads

### Safety
Do not connect or disconnect connectors while the power is ON. All adjustments should be done ONLY when power is OFF.

### 3D models

Current design of 4 switch version:
![4 switch version](https://github.com/isobianin/BeeHive/blob/master/hardware/4%20switch%20array%20(ver%204)/4_switch_array_3d.png?raw=true)

Current design of 8 switch version:
![8 switch version](https://github.com/isobianin/BeeHive/blob/master/hardware/8%20switch%20array%20(ver%202)/8_switch_array_3D.png?raw=true)