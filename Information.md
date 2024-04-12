# Project Overview

This project interfaces both a Flex Sensor and a Photoresistor on the Arduino Uno, using C programming. Both Arduino IDE and C code are included for the interfaces.

## Flex Sensor

- **Description:** Flex sensors are flexible devices capable of changing resistance in response to bending. Typically composed of a conductive ink layer on a flexible substrate, these sensors exhibit increased resistance as they bend.
- **Datasheet:** [Flex Sensor Datasheet](https://www.sparkfun.com/datasheets/Sensors/Flex/flex22.pdf)  

![Flex Sensor](https://github.com/marguerites20/FlexSensor-PhotoResistor/assets/93600413/810422f2-584c-49a0-aa4f-f394cb02c3e5)

- **Components:**
  - Flex Sensor
  - LED
  - Wires
  - Arduino Uno R3
  - Resistors

## Photoresistor

- **Description:** Photoresistors, or light-dependent resistors (LDRs), exhibit changes in resistance based on light intensity. Composed of a semiconductive material, these resistors become more conductive when exposed to light and less conductive in darkness.
- **Datasheet:** [Photoresistor Datasheet](https://cdn.sparkfun.com/datasheets/Sensors/LightImaging/SEN-09088.pdf)  

![Photoresistor](https://github.com/marguerites20/FlexSensor-PhotoResistor/assets/93600413/7463fe23-b0e6-4b47-b8d1-0c6859656632)

- **Components:**
  - Photoresistor
  - LED
  - Wires
  - Arduino Uno R3
  - Resistors

## Applications

The integration of Flex Sensors and Photoresistors with the Arduino Uno opens up numerous possibilities in various fields, including healthcare, robotics, environmental monitoring, and consumer electronics. These sensors can be utilized for precise control, feedback mechanisms, and automation in diverse scenarios.

## Future Directions

Future developments may include refining the code for enhanced sensor data processing, exploring additional sensors and peripherals for expanded functionality, and developing specific applications leveraging the sensor data for various use cases. Additionally, optimization of power consumption and implementation of wireless communication protocols could further extend the capabilities of the system.

## Installation Instructions with AVR Toolchain

To compile and upload the programs to your AVR microcontroller, you'll need to set up the AVR toolchain on your system. Follow the steps below to download and install the necessary software:

1. **Download AVRDUDE:**
   - Visit the following link: [AVR-GCC Toolchain Installation Guide](https://tinusaur.com/guides/avr-gcc-toolchain/)
   - Follow the instructions provided to download and install AVRDUDE on your system. It's recommended to use a Windows system for ease of use.

2. **Verify Installation:**
   - Once the installation is complete, open your command prompt.
   - Type the following commands to check if you have installed the software correctly:
     ```
     avr-gcc -v
     avrdude -v
     avr-objcopy -V
     ```
