---
title: PCB Design
---

## Overview

This PCB is the layout for Board 5 of Team 104's smart gripper, the slip detection subsystem. It is a 2-layer through-hole board measuring 70 x 100 mm, within the 100 x 100 mm limit. A SparkFun LIS3DH breakout board plugs into two 1x6 female headers, and the PIC18F57Q43 Curiosity Nano plugs into two 1x28 female headers using a custom footprint from the AK_RAS304_Footprints library. Both boards can be removed for replacement or programming.

The power section runs along the top edge of the board, with the barrel jack, fuse, reverse-polarity diode, L7805 5V regulator, and LD1117V33 3.3V regulator placed in a short chain. Each regulator's capacitors sit directly at its input and output pins, and the bypass capacitors for the Curiosity Nano and the LIS3DH sit next to their power and ground pins. Jumpers JP1 (VOFF to GND) and JP2 (5V to VTG) select between board power and USB-only power for the Curiosity Nano. The 2x4 interboard connector, the 2x8 extra header, the LEDs, and the push button are placed along the board edges for access, and 11 test points are spread across the key signals and power rails.

Both copper layers carry a ground pour with thermal relief connections. Power and ground traces are 1.02 mm (40 mil) wide and signal traces are 0.25 mm. The board passes KiCad DRC with zero errors and the JLCDFM manufacturing check with zero errors.

![PCB front](PCB-Front.png){style width:"350" height:"300;"}
**Figure 1:** Front (top layer) of the Board 5 PCB layout.

![PCB back](PCB-Back.png){style width:"350" height:"300;"}
**Figure 2:** Back (bottom layer) of the Board 5 PCB layout.


## Resources

The PCB layout as a PDF download is available [*here*](AK_PCB_Layout.pdf), the Zip folder of the KiCad project [*here*](AK_SSS_RevD.zip), and the Zip folder of the Gerber and drill files [*here*](Kumar_Aakash_Team104.zip)