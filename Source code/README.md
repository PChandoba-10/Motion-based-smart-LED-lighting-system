This directory contains the source code for the **Motion-Based Smart LED Lighting System** developed using the ESP32 microcontroller.

## Description

The firmware is responsible for:

- Reading motion data from the PIR sensor.
- Monitoring ambient light using the LDR.
- Controlling LED brightness using PWM.
- Implementing a three-stage dimming sequence (100%, 50%, and 20%).
- Resetting the timer whenever new motion is detected.
- Providing energy-efficient lighting based on environmental conditions.
