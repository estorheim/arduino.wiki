### Overview
Use the Arduino to play a simple song through a small buzzer, similar to that of old cellphones prior to the polyphonic era.

### Equipment
* Arduino (Uno, Nano, etc.)
* Buzzer

### Setup
Connect the negative terminal of the buzzer to the ground pin, and the positive terminal to digital output 8.

Figure 1 shows an example of the schematic diagram for the circuit.

![](https://github.com/estorheim/arduino/blob/master/arduino_musicbox_schematic_bb.png)
**Figure 1:** Picture of an example wiring diagram for the Arduino music box.

### Code
The following libraries are required:
* pitches.h
* NewTone.h