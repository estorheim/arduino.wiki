### Introduction
The present code is used to create a Larson scanner (c.f. the Cylon sweep from Battlestar Galactica, or KITT from Knight Rider). A trail of light sweeps from side to side, and vanishes for a short period of time when changing directions. The first LED has the highest intensity, and the trailing LED's have a decreasing in intensity.

### Equipment
* Arduino Uno
* 10 x LED
* 10 x current limiting resistors (e.g. 470 Ohm)
* Patch cables
* Prototyping board

### Setup
Connect the 10 LED's to digital pins 2 through 12 on the Arduino. Upload the code to the Arduino and watch the magic happen. Figure 1 shows an example of the wiring for the Larson scanner.

![](https://github.com/estorheim/arduino/blob/master/Larsonscanner_schematic_bb.png)
**Figure 1:** Wiring diagram for a 10 LED Larson scanner to an Arduino Uno.

For the present case, a push button is used to trigger a single sweep. This snippet of code can be removed to allow for a permanent sweep.

### Code
The outline of the software is as follows: Two different matrices are used to represent the path from right to left, and from left to right, respectively.