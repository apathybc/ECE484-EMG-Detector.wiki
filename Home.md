# ECE484-EMG-Detector by Blake Apathy

## Background:
The chip that I have selected is a three lead differential muscle sensor. The chip itself costed around $20 dollars and came with cable connectors and 3 electrodes. The sensor has one main function measuring your electrical muscle activity. It scales a range 0-1023, when your arm is at rest the sensor will read 0, then the harder you clinch your arm or body part the sensor will scale up higher. The sensor has a lot of real world applications such as prosthetics, robotics, and medical analysis.
## Overview:
This repository has a solution for interfacing with my sensor discussed above on an Arduino Uno R3, using an AVR toolchain to compile low-level embedded C and upload it to the Arduino. The basic functionality of my sensor is for the user to connect the electrodes to their forearm. After this, flex that muscle area to get a LED to turn on when the sensor reading has a value of around 100, then at rest the LED will turn off. 
## Basic Circuit Setup: 
Basic setup of the circuit is shown below. For external power source (9V), connect the positive voltage signal to the positive terminal of the battery, connect the negative voltage signal to the negative terminal of the battery, then connect ground to both positive and negative terminals of the battery. For the actual connections to the Arduino, you must connect the ground signal to the ground pin on the Arduino, then connect the signal pin to an analog pin on the Arduino.
![](https://robu.in/wp-content/uploads/2019/02/Advancer-Technologies-EMG-Muscle-Sensor-V3.0-With-Cable-And-Electrodes-1-1.jpg)
