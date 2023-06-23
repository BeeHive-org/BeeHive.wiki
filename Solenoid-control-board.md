### Hardware overview
[A solenoid control board](https://github.com/BeeHive-org/BeeHive/tree/master/hardware/PCBs/spike_n_hold) is adopted from https://github.com/Sussex-Neuroscience/odour-stimulator/tree/master/hardware/electronics/spike_n_hold . The only change in BeeHive is an addition of 24V boost converter (also available as [a discrete module](https://github.com/BeeHive-org/BeeHive/tree/master/hardware/PCBs/12_24_boost_converter)). A connector that is present on the board can be used to connect to the board a discrete boost converter OR provide 24V1A to other modules.
### Components
As mentioned in the schematics, boost converter can be assembled with different components accounting for what you have at your disposal. If you are building boost converter as a discrete module without solenoid control board, you are highly likely to find yourself with a lot of 100nF capacitors and 47 Ohm resistors as they are heavily used in BeeHive. If you are building booster and you are going to build a solenoid control board, you may want to order more 10nF capacitors and 330 Ohm resistors. The values of capacitors and resistors are interrelated and they act as a reference for a frequency that 555 generates. It should be about 100kHz. The reason why this frequency was chosen is that 555 is still stable working with this frequency and components such as inductors and capacitors are much smaller than on lower frequencies.
References:
https://www.mikrocontroller.net/attachment/256699/50-555Circuits.pdf
https://www.electronics-tutorials.ws/waveforms/555_timer.html
https://learn.adafruit.com/diy-boost-calc/the-calculator
### Safety
Do not connect or disconnect connectors while power is ON. All adjustments must be done ONLY when power is OFF.#