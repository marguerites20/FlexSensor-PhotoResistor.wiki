**Introduction:**
The project involves interfacing a Flex Sensor and a Photoresistor with an Arduino Uno using C programming. Both sensors serve different purposes and have distinct characteristics, and integrating them with the Arduino platform expands the possibilities for various applications.

***

**Flex Sensor:**
* The Flex Sensor is a bend sensor with a layer of conductive ink on one side. As the sensor bends, the particles separate, causing an increase in resistance.
* Flat Resistance: 25 kΩ
* Max Bend Resistance: 125 kΩ
* Price: $0.80/unit
* Potential Applications: Prosthetics, Robotics, VR Equipment

![image](https://github.com/marguerites20/FlexSensor-PhotoResistor/assets/93600413/934d7917-61c1-4a3b-a6a9-cdf6dbad4fb7)


***

**Photoresistor:**
* The Photoresistor has a semiconductive surface. When exposed to light, electrons start moving, altering conductivity and resistance.
* Light Resistance: 8-20 kΩ
* Dark Resistance: 1 MΩ
* Price: $.10/unit
* Potential Applications: Solar Panels, Street Lights, Smartphone Screens

![image](https://github.com/marguerites20/FlexSensor-PhotoResistor/assets/93600413/774f5def-8f4f-43ab-a95b-a43c88bd478e)


***

**Interface Diagrams:**

Flex Sensor Interface Diagram: 

![image](https://github.com/marguerites20/FlexSensor-PhotoResistor/assets/93600413/376f85db-12a0-4fc9-b501-9012aa2d13fe)

***

Photoresistor Interface Diagram: 

![image](https://github.com/marguerites20/FlexSensor-PhotoResistor/assets/93600413/4d3f6ec6-1295-448b-b3b1-53de34f2c20b)

***

**Demo:**

A demo of the Flex Sensor can be viewed [[HERE]](https://www.youtube.com/shorts/1NMFAQ1FsDk)
This demo shows the LED decreasing in brightness corresponding to increasing degrees of bend of the flex sensor. 

A demo of the Photoresistor can be viewed [[HERE]](https://youtube.com/shorts/9hsHc4YJ9Aw)
This demo shows the LED turning off when the photocell detects very little or no light. The LED is on when the photocell turns on when ambient light is detected.

***

**Implementation:**

The project utilizes an Arduino Uno microcontroller to interface with the sensors.
C programming language reads analog sensor values and is employed to program and upload code to the Arduino Uno.

**Conclusion:**
Integrating Flex Sensor and Photoresistor with Arduino Uno provides a versatile platform for various applications, ranging from prosthetics and robotics to solar panels and street lights. The project demonstrates Arduino's capability of interfacing with different sensors and lays the foundation for further exploration and development in the field of sensor-based electronics.

**Future Work:**
* Further refine the code for better sensor data processing and accuracy.
* Explore additional sensors and peripherals for enhanced functionality.
* Develop applications leveraging the sensor data for specific use cases.

***

**Datasheets:**

Flex Sensor: https://www.sparkfun.com/datasheets/Sensors/Flex/flex22.pdf

Photoresistor: https://cdn.sparkfun.com/datasheets/Sensors/LightImaging/SEN-09088.pdf
