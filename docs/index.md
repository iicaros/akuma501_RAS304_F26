---
title: Welcome
tags:
- tag1
- tag2
---
<center>
<font size= "6">Aakash Kumar's Datasheet</font><br>
<font size= "5"> RAS304 </font>

</center>

## Introduction

<center> 
<font size=5> Hey! My name is Ash. I'm a third year RAS student. </font>
</center>

### Project Summary

The Smart Gripper we are constructing is an end-effector that uses a five-node architecture. A central Master bus node (powered by a PIC18F57Q43) coordinates telemetry from four dedicated peripheral subsystems: grip actuation, tactile force sensing, infrared proximity detection, and a 3-axis accelerometer for real-time slip detection. By continuously polling sensor data and evaluating logic states across the UART network, the master controller dynamically adjusts motor actuation. This closed-loop feedback allows the system to autonomously adjust its grip strength, ensuring it can safely secure delicate items without crushing them and automatically recover if payload slippage is detected.


* Our team's website can be found [here](https://ras304-f26-team104.github.io/RAS304-F26-104/).
* The Hardware BOM for this subsystem can be found [here](https://iicaros.github.io/akuma501_RAS304_F26/03-BOM/BOM/)


### My Contribution

<center>
<font size=4> Board 5 - Accelerometer Slip Detection</font>
</center>

My board is the slip detection node of the smart gripper. A SparkFun LIS3DH 3-axis accelerometer sends motion data over I2C to a PIC18F57Q43 Curiosity Nano 100 times per second. The firmware removes the effect of gravity from each reading and watches for the sudden vibration that happens when an object starts to slide in the gripper. When this vibration is detected, the board turns on its red LED and sends a slip message to the main hub (Board 1) over UART, telling the hub to loosen the grip because the gripper is exerting too much force. The board also follows the team's shared E-STOP line and runs from its own 9V battery through onboard 5V and 3.3V regulators.

### Datasheet Contents

| Page | Contents |
| --- | --- |
| [01 Block Diagram](01-Block-Diagram/Block-Diagram.md) | Final block diagram and how each block meets the product requirements |
| [02 Component Selection](02-Component-Selection/Component-Selection.md) | Major component choices, summary table, and MCC configuration |
| [03 BOM](03-BOM/BOM.md) | Final bill of materials |
| [04 Schematic](04-Schematic/schematic.md) | Rev D schematic (image, PDF, and KiCad project) |
| [05 Power Budget](05-Power-Budget/Power-Budget.md) | Power budget and conclusions |
| [06 PCB Design](06-PCB-Design/pcb.md) | PCB layout, raw and finished board photos, and Gerber files |
| [07 Microcontroller Code](07-Microcontroller%20Code/Microcontroller-Code.md) | Firmware overview and source code |
| [08 Hardware V2](08-Hardware-V2/Hardware-V2.md) | Improvements for a Version 2.0 of the board |
| [09 Resources](09-Resources/Resources.md) | Project zip files (MPLAB X, KiCad, Gerbers) |
