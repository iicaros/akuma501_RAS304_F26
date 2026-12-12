---
title: Power Budget
---

## Overview

The power budget for the Slip Detection Subsystem checks that the battery and both regulators can supply every part on the final (Rev D) schematic without going over their ratings. Power flows through the board like this:

**9V battery → barrel jack (J1) → 1A fuse (F1) → 1N4007 diode (D2) → L7805 (5V rail) → LD1117V33 (3.3V rail)**

* The **5V rail** (L7805) powers the PIC18F57Q43 Curiosity Nano through its VTG pin, the green power LED (D1), the two debug LEDs (D3, D4), the push button pull-up, and the LD1117V33.
* The **3.3V rail** (LD1117V33) powers only the SparkFun LIS3DH accelerometer breakout and its I2C pull-ups.

The budget follows the class template: (A) major components, (B) loads on each power rail, (C) regulator choice for each rail, (D) the external power source, and (E) battery life.

![budget](budget.png){style width:"350" height:"300;"}

**Figure 1:** Power budget spreadsheet (template format).

## Power Budget Tables

*Table 1: 3.3V rail (LD1117V33).*

| Component | Part Number | Supply Range | Qty | Max Current (mA) | Total (mA) |
| --- | --- | --- | --- | --- | --- |
| Accelerometer breakout | SparkFun SEN-20659 (LIS3DH) | 1.71V - 3.6V | 1 | 2.00 | 2.00 |
| **Subtotal** | | | | | **2.00** |
| Safety margin (25%) | | | | | 0.50 |
| **Total required on 3.3V rail** | | | | | **2.50** |
| LD1117V33 rating | LD1117V33 | 4.3V - 15V in | 1 | 800 | 800 |
| **Remaining on 3.3V rail** | | | | | **797.50** |

*Table 2: 5V rail (L7805).*

| Component | Part Number | Supply Range | Qty | Max Current (mA) | Total (mA) |
| --- | --- | --- | --- | --- | --- |
| Microcontroller (Curiosity Nano) | PIC18F57Q43 | 1.8V - 5.5V | 1 | 50.00 | 50.00 |
| Power LED (D1 + R1 1k) | Green LED | 5V | 1 | 3.00 | 3.00 |
| Debug LEDs (D3, D4 + 220 ohm) | Green / Red LED | 5V (GPIO) | 2 | 13.64 | 27.27 |
| Push button pull-up (R2 10k) | 10k resistor | 5V | 1 | 0.50 | 0.50 |
| 3.3V rail load | LD1117V33 | 4.3V - 15V | 1 | 2.50 | 2.50 |
| LD1117V33 quiescent current | LD1117V33 | 4.3V - 15V | 1 | 10.00 | 10.00 |
| **Subtotal** | | | | | **93.27** |
| Safety margin (25%) | | | | | 23.32 |
| **Total required on 5V rail** | | | | | **116.59** |
| L7805 rating | L7805 | 7V - 35V in | 1 | 1000 | 1000 |
| **Remaining on 5V rail** | | | | | **883.41** |

*Table 3: External power source and battery life.*

| Item | Part Number | Current (mA) |
| --- | --- | --- |
| 5V rail load (from Table 2) | L7805 | 116.59 |
| L7805 quiescent current | L7805 | 8.00 |
| **Total drawn from battery** | | **124.59** |
| Battery rating (9V alkaline, derated) | Energizer EN22 | 500 |
| **Remaining at the battery** | | **375.41** |
| **Worst-case battery life** | 500 mAh / 124.59 mA | **4.01 hours** |

## How the Power Budget Was Used

1. **Listed every load from the schematic.** Each part that draws current was taken from the Rev D schematic and placed on the rail it connects to. Passive parts that draw no steady current (decoupling capacitors, test points, jumpers) were left out.
2. **Used worst-case currents.** Each load was given its maximum current, not its typical current:
    * The PIC18F57Q43 was given 50 mA to cover the core running at 64 MHz plus current sourced from its I/O pins.
    * LED currents were calculated with Ohm's law, assuming about 2V across each LED: debug LEDs (5V - 2V) / 220 ohm = 13.64 mA each, power LED (5V - 2V) / 1k = 3 mA.
    * The push button pull-up draws 5V / 10k = 0.5 mA only while pressed, but was counted as always on.
    * The LIS3DH itself draws well under 1 mA. It was given 2 mA to also cover the breakout's I2C pull-up resistors while the bus is low.
3. **Counted the regulators' own current.** A linear regulator draws quiescent current from its input even with no load. The LD1117V33 (10 mA max) is a load on the 5V rail, and the L7805 (8 mA max) is a load on the battery. The whole 3.3V rail (2.50 mA) is also a load on the 5V rail, because the LD1117V33 is fed from 5V.
4. **Added a 25% safety margin** to each rail to cover part tolerances and any small loads added later through the J3 debug header.
5. **Compared each rail to its source.** Each rail total was compared to its regulator's current rating, and the total battery current was compared to the battery's capacity to estimate battery life.

## Conclusions

**Both regulators are far from their limits.** The 3.3V rail needs only 2.50 mA of the LD1117V33's 800 mA (797.50 mA left), and the 5V rail needs 116.59 mA of the L7805's 1000 mA (883.41 mA left). The LD1117V33 is much larger than the accelerometer needs, but it was kept because it is through-hole, easy to solder, and leaves plenty of room for 3.3V parts added through J3.

**The regulators do not need heat sinks.** After the 1N4007 diode drop (about 0.8V), the L7805 sees about 8.2V in. At the worst-case 124.59 mA it turns about (8.2V - 5V) x 0.125 A = 0.40 W into heat. With the TO-220's thermal resistance of about 50 °C/W with no heat sink, that is a temperature rise of about 20 °C, which is well below its limit. The LD1117V33 drops only 1.7V at a few milliamps and stays cool.

**Battery life is the main limit.** In the worst case (microcontroller at 50 mA and both debug LEDs always on), the 9V battery lasts about **4 hours**. The battery is budgeted at 500 mAh instead of the EN22's rated capacity of about 600 mAh, because an alkaline battery delivers less capacity at around 100 mA than at the light loads it is rated at. In normal operation only the green LED is on, the red LED is on only during a slip, and the microcontroller draws closer to 10 mA, so the real current is closer to 40 mA. That gives an estimated **10 - 13 hours** of run time, which is enough for several lab sessions and the final demo.

**The L7805 dropout sets when the battery is "empty".** The L7805 needs about 2V of headroom, so it needs about 7V at its input, or about 7.8V at the battery once the diode drop is added. A 9V alkaline battery falls below 7.8V before it is fully drained, so the board will stop regulating before the battery is completely used. The battery should be replaced when the 5V test point (TP1) starts reading low. In a future revision, using a Schottky diode for D2 (about 0.3V drop) or a low-dropout 5V regulator would let the board use more of the battery.

**Conclusion:** The selected 9V battery, L7805, and LD1117V33 can safely power every part in the final design with a large margin on both rails. The only trade-off is battery life, which is acceptable for testing and demonstrations because the battery is cheap and easy to swap.

## Resources

The power budget as a PDF download is available [*here*](ak_powerbudget.pdf), and a Microsoft Excel Sheet [*here*](ak_pb_304.xlsx).
