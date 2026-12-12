---
title: Individal Block Diagram
tags:
- tag1
- tag2
---

## Overview

Sensor: A SparkFun LIS3DH 3-axis accelerometer breakout (SEN-20659) captures the motion and vibration of an object slipping in the gripper. It sends X, Y, and Z data to the PIC18F57Q43 Curiosity Nano over I2C (SCL on RB1, SDA on RB2), and its INT1 pin (RA0) can flag sudden motion. A push button (RA4) is used to test or clear a slip alert, and green and red status LEDs (RD0, RD1) show the board's state.

Power Source: A 9V battery plugs into the barrel jack (J1) and passes through a 1A fuse and a 1N4007 reverse-protection diode into an L7805 regulator. The 5V rail powers the Curiosity Nano (through VTG and jumper JP2), the LEDs, and the push button. An LD1117V33 steps 5V down to 3.3V for the accelerometer.

Team Connections: Connector 1 (J2, 2x4) runs to our main hub (Sakiya: Board 1). Pin 1 receives UART data (RC4), pin 2 sends UART data (RA2), pin 3 carries the shared ESTOP signal (RB0), pin 4 sends the SLIP_INT alert (RA1), and pin 8 is ground. A 2x8 GPIO debug header (J3) breaks out 11 spare pins, the I2C bus, +5V, 3.3V, and ground, and test points TP1-TP11 allow probing of the key signals.

## Changes from the Original Block Diagram

* The analog ADXL335BCPZ was replaced with the SparkFun LIS3DH breakout, because the ADXL335BCPZ only comes in a surface-mount package and the board must be through-hole.
* The TLV9062 op-amp high-pass filters and peak detectors were removed, because the LIS3DH sends digital data over I2C. The three ADC inputs were replaced with I2C (RB1, RB2) and an interrupt input (RA0).
* The board now has its own power input (barrel jack, fuse, diode, L7805, and LD1117V33) instead of drawing 5V from the Curiosity Nano.
* The team connector was defined as a 2x4 header with UART, ESTOP, SLIP_INT, and ground.
* A push button, status LEDs, a GPIO debug header, and test points were added to make testing and debugging easier.

## Block Diagram

![Individual block diagram](indivblockdiagram.png)

**Figure 1:** Final individual block diagram for the slip detection subsystem (Board 5).
