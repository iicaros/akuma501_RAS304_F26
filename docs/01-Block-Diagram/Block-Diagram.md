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

## How Each Block Meets the Product Requirements

The table below ties each block in Figure 1 to the team's [product requirements](https://ras304-f26-team104.github.io/RAS304-F26-104/04-Product-Requirements/). Requirement numbers match the team page.

| Block | What it Does | Product Requirements Supported |
| --- | --- | --- |
| LIS3DH accelerometer (U3) | Measures X, Y, and Z motion at 100 Hz so the board can detect vibration from an object slipping in the gripper | **2.1** hold payloads securely: when the vibration shows the gripper is exerting too much force, the main hub is told to loosen the grip so the object is held without being crushed. **2.10** backing off the grip helps keep the servo from stalling. **2.2/2.3** 100 Hz sampling with fast feedback. **1.1** gives feedback when grasping different objects |
| PIC18F57Q43 Curiosity Nano (U4) | Reads the accelerometer over I2C, filters out gravity, decides when the board is shaking, and sends slip messages | **2.1** closes the loop between the measured vibration and the grip force. **2.13/2.15** the gravity filter tracks orientation, so readings stay repeatable without recalibration. **6.1** the USB serial port shows the firmware output for checking |
| Power input and regulation (J1, F1, D2, U1, U2) | Turns the 9V battery into regulated 5V and 3.3V rails | **2.17** 5V rail from a 9V input. **6.4** the 1A fuse protects against over-current and shorts. D2 protects against a reversed battery |
| Team bus I/O, Connector 1 (J2) | UART TX/RX, shared ESTOP, and SLIP_INT to the main hub (Board 1) | **2.1** sends slip alerts to the hub that drives the grip servo. **2.4/2.10** the shared ESTOP stops the board immediately. **3.4** one connector links the board to the team system |
| Status LEDs (D3, D4) and power LED (D1) | Show power, sensor found, slip detected, and E-STOP states | **2.12/2.16** a user can see at a glance whether a problem is a missing sensor, a slip, or an E-STOP, without a debugger |
| Push button (SW1) | Tests or clears a slip alert | **2.12** simple self-test of the alert path without other boards connected |
| GPIO debug header (J3) and test points (TP1-TP11) | Bring out spare pins, I2C, power rails, and key signals for probing | **2.12/2.16** faults can be found with a multimeter or scope instead of deep debugging. **3.2** each test point matches a labeled net on the schematic |
| Socketed Curiosity Nano and LIS3DH breakout | Both plug into female headers instead of being soldered | **4.3** worn or damaged parts can be replaced without rebuilding the board. **3.1** simple assembly |

## Source Files

The draw.io source file and the exported image for the block diagram are available [*here*](board5-block-diagram-source.zip).
