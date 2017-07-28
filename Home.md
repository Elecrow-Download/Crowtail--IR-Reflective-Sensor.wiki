This module emits the infrared and estimates if there is a echo or not,then it generates logic HIGH or logic LOW to Arduino according to the result.it Can be used for detecting distance ,for example you can make a project to detect if the tank is full or not.

This IR reflective sensor utilizes a RPR-220 to detect distance. The RPR-220 is a reflective photosensor.The emitter is GaAs infrared light emitting diode and the detector is a high-sensitivity,silicon planar phototransistor.
   
There is also an on-board potentiometer to adjust the sensitivity.

![](https://www.elecrow.com/wiki/images/thumb/3/3b/Crowtail-_IR_Reflective_Sensor.JPG/400px-Crowtail-_IR_Reflective_Sensor.JPG)

Specification：

Voltage:5V

Current：14.69 - 15.35 mA

Effective Distance ：4-15 mm

Usage:

This sensor can be used to help a robot car follow a black line on white background or vice versa.

1.Hardware Connetion
The Crowtail- IR Reflective Sensor connected the D5 of Arduino.

![](https://www.elecrow.com/wiki/images/thumb/b/b5/IR_Reflective.jpg/600px-IR_Reflective.jpg)

2.Connect the board to PC using USB cable.

3.Upload the following sample sketch:

void setup()  
{
 Serial.begin(9600);
 pinMode(5,INPUT);
}
void loop() 
{
   delay(500);
   if(digitalRead(5)==LOW)  {
     Serial.println("Somebody is here.");
   }
   else  {
     Serial.println("nobody.");
   }
}

4.Open the serial monitor. Hold the sensor 12mm or other height you need above the background. After that,keep the distance and move the sensor horizontally above the black line.You can see the test result. When it on the black line,the serial print "nobody".

![](https://www.elecrow.com/wiki/images/b/bd/IR_Reflectiveresult.jpg)
