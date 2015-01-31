# Ultrasonic distance sensor
## Overview
The US-020 ultrasonic (US) distance sensor consists of a transmitter/receiver transducer (T and R) pair which operates in pulse-echo mode. The distance is calculated from the transit time as d = ct. According to the documentation, an 8-cycle 40 kHz square wave with a 5 V peak voltage is transmitted by the transmitting transducer. The operating voltage of the device is 5 VDC, and the stated working range is from 2 cm to 7 m, with an accuracy of 3 cm.

Figure 1 shows and image of the device.
![Figure 1: Image of the US sensor.](http://www.google.com/url?sa=i&rct=j&q=&esrc=s&source=images&cd=&cad=rja&uact=8&ved=0CAcQjRw&url=http%3A%2F%2Fwww.aliexpress.com%2Fitem%2FFree-shipping-US-020-ultrasonic-sensor-distance-measuring-module-detection-range-2CM-700CM%2F653314063.html&ei=ftbMVOGmCIagPcbkgNgB&psig=AFQjCNGpdFPBZWDKpA7XYPDU95qbi5dRKA&ust=1422796796699103)

## Connection
The US sensor has four different pins, labelled VCC, Trig, Echo, and GND. Communication with the Arduino is performed by the I2C protocol. The 5 VDC supply voltage is connected to the VCC pin, and the ground to the GND pin. The Trig and Echo pins are connected to XXX inputs on the Arduino.

## Example code
The Arduino file us20_distance.ino is set up to calculate the distance from the US sensor, and display a green, yellow or red LED, depending on the distance from the sensor to the object.

```
/* YourDuino SKETCH UltraSonic Serial 2.0
 Runs HC-04 and SRF-06 and other Ultrasonic Modules
 Open Serial Monitor to see results
 Reference: http://playground.arduino.cc/Code/NewPing
 Questions?  terry@yourduino.com */

/*-----( Import needed libraries )-----*/
#include <NewPing.h>
/*-----( Declare Constants and Pin Numbers )-----*/
#define  TRIGGER_PIN  11
#define  ECHO_PIN     10
#define MAX_DISTANCE 200 // Maximum distance we want to ping for (in centimeters).
                         //Maximum sensor distance is rated at 400-500cm.
/*-----( Declare objects )-----*/
NewPing sonar(TRIGGER_PIN, ECHO_PIN, MAX_DISTANCE); // NewPing setup of pins and maximum distance.
/*-----( Declare Variables )-----*/
int DistanceIn;
int DistanceCm;
int led = 13;
int led2 = 5;
int led3 = 6;
int threshold = 10;
int threshold2 = 40;
int threshold3 = 100;

void setup()   /****** SETUP: RUNS ONCE ******/
{
  Serial.begin(9600);
  Serial.println("UltraSonic Distance Measurement");
  Serial.println("YourDuino.com  terry@yourduino.com");
  pinMode(led,OUTPUT);
  pinMode(led2,OUTPUT);
  pinMode(led3,OUTPUT);
}//--(end setup )---


void loop()   /****** LOOP: RUNS CONSTANTLY ******/
{
  //delay(100);// Wait 100ms between pings (about 10 pings/sec). 29ms should be the shortest delay between pings.
  //DistanceIn = sonar.ping_in();
  //Serial.print("Ping: ");
  //Serial.print(DistanceIn); // Convert ping time to distance and print result 
                            // (0 = outside set distance range, no ping echo)
  //Serial.print(" in     ");
  
  delay(100);// Wait 100ms between pings (about 10 pings/sec). 29ms should be the shortest delay between pings.
  DistanceCm = sonar.ping_cm();
  //Serial.print("Ping: ");
  //Serial.print(DistanceCm); 
  //Serial.println(" cm");  
   if (DistanceCm < threshold && DistanceCm > 0) {
    digitalWrite(led, HIGH);
  }
  else {
    digitalWrite(led,LOW);
  }

   if (DistanceCm < threshold2 && DistanceCm > threshold) {
    digitalWrite(led2, HIGH);
  }
  else {
    digitalWrite(led2,LOW);
  }
  
     if (DistanceCm < threshold3 && DistanceCm > threshold2) {
    digitalWrite(led3, HIGH);
  }
  else {
    digitalWrite(led3,LOW);
  }

}//--(end main loop )---

/*-----( Declare User-written Functions )-----*/

// None
//*********( THE END )***********
```