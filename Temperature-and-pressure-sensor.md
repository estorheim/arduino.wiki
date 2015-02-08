### Overview
An MPL115A2 pressure/temperature (PT) sensor records the temperature (in degree C) and the barometric pressure (in hPa), and writes the output to the serial port. This can in turn be recorded by e.g. a Raspberry Pi, and stored to file, published to the web, etc. The PT sensor uses the I2C protocol to transfer the data to the Arduino.

Note that this is a low-cost sensor, with a pressure resolution of 1.5 hPa (no stated accuracy). This is primarily intended as a pressure sensor, and there is no information regarding the temperature probe, such as the accuracy or resolution.

### Equipment
* Arduino (Uno, Nano, etc.)
* MPL115A2 pressure/temperature sensor ([Adafruit product data](http://www.adafruit.com/product/992))
* Patch cables
* USB cable

Figure 1 shows a picture of the PT sensor.

![](http://www.adafruit.com/images/1200x900/992-00.jpg)
**Figure 1:** Picture of the Adafruit MPL115A2 PT sensor.

Connect the VDD pin to the 5 V voltage pin, the GND to the ground pin, SCL to the I2C clock (analog 5), and SDA to I2C data (analog 4).

### Setup

The following libraries are required: 
* Wire.h
* Adafruit_MPL115A2.h


### Code
Several different versions are available:
* getPT: Measure and transmit the pressure and the temperature at the push of a button