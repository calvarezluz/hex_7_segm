<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

This circuit converts a data hexadecimal to 7 segments.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

The circuit is used for triggering a TRIAC for AC voltage control or an SCR for controlling a rectified signal for DC. It can also be used to generate the triggers for 2 SCRs connected in anti-parallel for AC current control. To change the input voltage, there are two push buttons, which can increase or decrease the firing angle in 18° steps, from 180° to 0°. The circuit includes push button debounce. The value shown on the display from 0 to A is inversely proportional to the firing angle and directly, but not proportionally, to the voltage obtained with the SCR. The Cx0 sync input comes from a full-wave rectifier that must be connected to an optotransistor with 2 resistors at the input of 4.7kΩ (2W each for 120V input or 5W for 230V). A 4.7kΩ 1/2W resistor is connected to the output transistor. The frequency input is 6 MHz or 5 MHz depending on whether the line frequency is 60 or 50 Hz.

## How to test


For more details, you can write to cesar.alvarezar@anahuac.mx. 

Push buttons are needed to set the trigger level, a 6 MHz or 120 kHz oscillator to obtain a pulse count of 0.833 ms, which equals 18° per step. For line frequencies of 50 Hz, a 5 MHz or 100 kHz oscillator must be used.



## External hardware

To assemble the complete circuit, the following material could be used: 
1 5V power supply
2 push buttons
1 small switch (to enable or disable the trigger signal) 
6 MHz oscillator with xtal, can be replaced with a 120 kHz one that is as accurate as possible. 
1 rectifier bridge that supports 3 times the line voltage. 
2 resistors of 4.7kOhm 2W 
1 resistor of 4.7kOhm 1/4W 
1 optotransistor (e.g. 4N25) 
1 optoSCR or optoTRIAC (e.g. 4N40) 
1 SCR or 2, depending on whether DC or AC is to be controlled 1 incandescent bulb (not LED or fluorescent) of 100 W. 

