This directory contains the source code for the **Motion-Based Smart LED Lighting System** developed using the ESP32 microcontroller.

## Description

This source code implements an **ESP32-based Smart Motion-Activated Lighting System** using the Arduino framework. The firmware integrates a PIR motion sensor, LDR, three potentiometers, Bluetooth Classic communication, PWM LED brightness control, and ESP32 deep sleep functionality.

The program operates in three modes: **AUTO**, **MANUAL ON**, and **MANUAL OFF**. In AUTO mode, the LED is activated only when motion is detected and, if enabled, the ambient light level is below the user-defined threshold. The LED brightness transitions through three configurable stages (T1, T2, and T3) before turning off automatically.

Bluetooth commands allow users to switch operating modes, enable or disable LDR-based control, configure timer values, and view the current system status. User settings are stored in the ESP32's Non-Volatile Storage (NVS) using the Preferences library, ensuring they persist after power cycles or resets.

To improve energy efficiency, the firmware automatically enters deep sleep after a period of inactivity and wakes on a PIR interrupt. Analog sensor readings are filtered to provide stable potentiometer and LDR measurements, enabling smooth adjustment of timing parameters and light threshold.

