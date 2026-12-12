---
title: Component Selection
tags:
- tag1
- tag2
---

## Overview

Sensor: A SparkFun LIS3DH 3-axis accelerometer breakout (with headers) captures motion and vibration data when an object starts to slip. It talks to the PIC18F57Q43 over I2C (RB1 = SCL, RB2 = SDA), and its INT1 pin (RA0) can alert the microcontroller the moment a motion threshold is crossed. The original plan used an analog ADXL335BCPZ with op-amp filters and peak detectors; that design was dropped because the ADXL335BCPZ only comes in a surface-mount package (see below).

Power Source: A 9V battery feeds the barrel jack (J1), a 1A fuse (F1), and a 1N4007 reverse-polarity diode (D2) into an onboard L7805 regulator, which provides 5V for the Curiosity Nano, LEDs, and push button. The Curiosity Nano is powered from this 5V rail through its VTG pin (jumper JP2), and jumper JP1 ties VOFF to ground so the Nano's own regulator is turned off. An LD1117V33 steps the 5V rail down to 3.3V for the accelerometer breakout and its I2C bus.

Team Connections: The 2x4 interboard connector (J2) runs to our main hub (Sakiya: Board 1). Pin 1 receives UART data from the hub, Pin 2 sends UART data to the hub, Pin 3 carries the shared ESTOP signal, Pin 4 sends the SLIP_INT alert, and Pin 8 is ground. Pins 5, 6, and 7 are not connected.

Debugging: A 2x8 GPIO header (J3) breaks out 11 spare microcontroller pins (EH1-EH11), the I2C bus, +5V, 3.3V, and ground so signals can be probed or new hardware added without changing the PCB.

---

## Final Major Components Summary

The table below lists the major components in the final design (Rev D schematic). Passive components, connectors, LEDs, test points, and pushbuttons are not included.

*Table 1: Final major components for the slip detection subsystem.*

| Image | Component | Part Number | Role in the Design | Key Specs | Cost |
| --- | --- | --- | --- | --- | --- |
| ![dm164150-curiosity-nano](images/dm164150-curiosity-nano.png){ width="70" } | PIC18F57Q43 Curiosity Nano (U4) | DM164150 | Reads the accelerometer, detects slips, reports to the main hub | 64 MHz, 5 UARTs, I2C, 1.8V - 5.5V | Course kit |
| ![lis3dh-sen20659](images/lis3dh-sen20659.png){ width="70" } | SparkFun LIS3DH Breakout (U3) | SEN-20659 | Senses vibration when an object slips | 3-axis, ±2 g to ±16 g, I2C, 3.3V, through-hole pins | $7.70 |
| ![l7805cv](images/l7805cv.png){ width="70" } | L7805 5V Regulator (U1) | L7805CV | 9V battery to 5V rail | 1.5A, 7V - 35V in, TO-220 | $1.14 |
| ![ld1117v33](images/ld1117v33.png){ width="70" } | LD1117V33 3.3V Regulator (U2) | LD1117V33 | 5V rail to 3.3V for the accelerometer | 800 mA, 4.3V - 15V in, TO-220 | $0.80 |
| ![en22](images/en22.png){ width="70" } | Energizer 9V Alkaline Battery | EN22 | Portable power through the barrel jack (J1) | 9V, about 500 - 600 mAh | $2.75 |

*Unit costs are taken from the [Bill of Materials](../03-BOM/BOM.md) at the quantity ordered.*

---

## Changes Since the Initial Submission

| Change | Reason |
| --- | --- |
| `ADXL335BCPZ` analog accelerometer replaced with the SparkFun LIS3DH breakout (`SEN-20659`) | The ADXL335BCPZ only comes in a surface-mount LFCSP package and the PCB must be through-hole. The breakout was approved by the instructor. |
| TLV9062 op-amp high-pass filters and peak detectors removed | The LIS3DH outputs digital data over I2C, so filtering and peak detection are now done in firmware. This removed several parts and the analog-to-digital conversion step. |
| ADC inputs (RA0, RA5, RA6) replaced with I2C1 (RB1, RB2) and an INT1 input (RA0) | Matches the new digital sensor. |
| Power changed from the Curiosity Nano 5V line to a 9V battery, barrel jack, fuse, diode, and onboard L7805 | Each team board needs its own power so all five boards are not tied to wall outlets or one USB port. |
| Interboard connector set to 2x4 (J2) with UART RX/TX, ESTOP, SLIP_INT, and ground | Agreed with the team so the main hub can receive slip alerts and send a shared emergency stop. |
| 2x8 GPIO debug header (J3), test points, push button, and debug LEDs added | Teaching team feedback to make the board easier to test and debug. |

---

## Major Component Selections

### **3-Axis Accelerometer (Slip Detection Subsystem)**

1. Analog Devices `ADXL335BCPZ` 3-Axis Analog Accelerometer

    * $8.88/each
    * [DigiKey Product Page](https://www.digikey.com/en/products/detail/analog-devices-inc/ADXL335BCPZ/1999326)

    ![adxl335bcpz](images/adxl335bcpz.png){ width="150" }

    | Pros | Cons |
    | --- | --- |
    | Small size fits directly on the PCB without needing a separate daughterboard | Very small pins make it harder to solder by hand |
    | Outputs analog signals for X, Y, and Z axes to go straight into the filters | Needs extra capacitors on the board to set the filter frequency |
    | Good sensitivity for picking up small slip vibrations and in stock on DigiKey | Only runs on 3.3V, so it needs a voltage regulator |

1. NXP `MMA7361LCR1` 3-Axis Analog Accelerometer

    * $(no info)/each
    * [DigiKey Product Page](https://www.digikey.com/en/products/detail/nxp-usa-inc/MMA7361LCR1/2508910)

    ![mma7361lcr1](images/mma7361lcr1.png){ width="150" }

    | Pros | Cons |
    | --- | --- |
    | Can switch between two sensitivity modes | Discontinued part with no pricing or stock available on DigiKey |
    | Outputs analog signals that work with the filter design | Pads are hidden underneath the chip, making it hard to check solder joints |
    | Uses very little power while running | Can max out too easily if the gripper moves fast |

1. ROHM `KXTC9-2050-FR` 3-Axis Analog Accelerometer

    * $19.54/each
    * [WinSource Electronics Product Page](https://www.win-source.net/products/detail/kionix-inc/kxtc9-2050-fr.html)

    ![kxtc9-2050](images/kxtc9-2050.png){ width="150" }

    | Pros | Cons |
    | --- | --- |
    | Direct X, Y, and Z analog outputs that work with the filter stages | Most expensive option at $19.54 and only available through a third-party broker (WinSource) |
    | Uses very low power (240 uA) | Tiny 3mm x 3mm package is very difficult to place and solder |
    | Filter bandwidth can be adjusted with external capacitors | More signal noise at lower vibration speeds and requires a 3.3V line |

1. Analog Devices `ADXL345BCCZ` 3-Axis Digital Accelerometer

    * $8.01/each
    * [DigiKey Product Page](https://www.digikey.com/en/products/detail/analog-devices-inc/ADXL345BCCZ/2034829)

    ![adxl345bccz](images/adxl345bccz.png){ width="150" }

    | Pros | Cons |
    | --- | --- |
    | Least expensive in-stock accelerometer on DigiKey ($8.01) | Outputs digital signals, so it will not work with the analog high-pass filters and peak detectors |
    | Has built-in tap and motion detection | Requires writing extra code to read data over SPI or I2C |
    | Mounts directly to the PCB with fewer extra parts | Hidden pads underneath the package are hard to inspect after soldering |

1. SparkFun `SEN-20659` Triple Axis Accelerometer Breakout - LIS3DH (with Headers)

    * $7.70/each
    * [DigiKey Product Page](https://www.digikey.com/en/products/detail/sparkfun-electronics/20659/21703932)

    ![lis3dh-sen20659](images/lis3dh-sen20659.png){ width="150" }

    | Pros | Cons |
    | --- | --- |
    | Comes with 0.1" through-hole headers, so it plugs into female sockets on the PCB with no surface-mount soldering | Breakout board takes up more PCB space and height than a bare chip |
    | Digital I2C output removes the need for the high-pass filters, peak detectors, and op-amps | Requires writing I2C code to configure the sensor and read data |
    | Built-in motion and free-fall interrupts (INT1) can flag a slip immediately; has its own I2C pull-ups and decoupling | Limited DigiKey stock (22 at time of ordering) and must run on 3.3V (1.71V - 3.6V) |

**Original Choice:** Option 1: Analog Devices `ADXL335BCPZ`

**Original Rationale:** The original design needed an analog accelerometer that mounts directly onto the PCB and sends X, Y, and Z signals into the high-pass filters and peak detectors. Unlike the `MMA7361L` (which is discontinued with no pricing) and the `KXTC9-2050` (which costs $19.54 from a third-party broker), the `ADXL335BCPZ` is reasonably priced ($8.88) and directly available on DigiKey. It also picks up small vibrations well without maxing out when the gripper moves, and is easier to check for bad solder joints.

**Final Choice:** Option 5: SparkFun `SEN-20659` LIS3DH Breakout (with Headers)

**Rationale for the Change:** After the schematic review, the `ADXL335BCPZ` could not be used on this board. It only comes in a 4 mm x 4 mm surface-mount LFCSP package, and this PCB has to use through-hole parts. None of the other analog options solve this, since they are also small surface-mount packages. With instructor approval, an accelerometer breakout board was used instead. The SparkFun LIS3DH breakout (with headers) was chosen because its 0.1" through-hole pins plug directly into two 1x6 female headers on the PCB, it runs off the existing 3.3V regulator, and it costs less than the `ADXL335BCPZ` ($7.70 vs. $8.88). Because it outputs digital data over I2C, the op-amp high-pass filters and peak detectors were removed from the design, which cut the parts count and cost.

---

### **3.3V Voltage Regulator (Power Supply Subsystem)**

1. STMicroelectronics `LD1117V33` 3.3V Linear Regulator

    * $1.27/each
    * [DigiKey Product Page](https://www.digikey.com/en/products/detail/stmicroelectronics/LD1117V33/586012)

    ![ld1117v33](images/ld1117v33.png){ width="150" }

    | Pros | Cons |
    | --- | --- |
    | Outputs a steady 3.3V and provides way more current (800 mA) than the accelerometer needs | Most expensive regulator option ($1.27 each) and uses up to 10 mA just to stay on |
    | Can step 5V down to 3.3V without any issues | Takes up more space on the PCB than smaller regulators |
    | Large through-hole package is easy to solder and has built-in overheat protection | |

1. Microchip `MCP1700-3302E/TO` 3.3V Linear Regulator

    * $0.50/each
    * [DigiKey Product Page](https://www.digikey.com/en/products/detail/microchip-technology/MCP1700-3302E-TO/652680)

    ![mcp1700](images/mcp1700.png){ width="150" }

    | Pros | Cons |
    | --- | --- |
    | Least expensive regulator option ($0.50 each) and wastes almost no power | Will burn out if connected to anything over 6V |
    | Small through-hole size saves space on the board | Only supplies up to 250 mA and cannot handle as much heat |
    | Works with standard 1 uF ceramic capacitors | |

1. STMicroelectronics `LM317T` Adjustable Regulator

    * $1.13/each
    * [DigiKey Product Page](https://www.digikey.com/en/products/detail/stmicroelectronics/LM317T/591677)

    ![lm317t](images/lm317t.png){ width="150" }

    | Pros | Cons |
    | --- | --- |
    | Can handle high current (1.5A) and wide input voltages | Needs at least 5.3V input to make 3.3V, so it will not work properly off the 5V line |
    | Rugged through-hole package | Almost as expensive as the `LD1117V33` ($1.13) plus needs two extra resistors to set the voltage |

**Choice:** Option 1: STMicroelectronics `LD1117V33`

**Rationale:** Since the accelerometer needs 3.3V and the board's main rail is 5V (from the onboard L7805 regulator), a regulator is needed that can drop 5V down to 3.3V. The `LD1117V33` does this reliably without needing extra resistors like the `LM317T`, and its rugged TO-220 package is much harder to accidentally damage during testing than the smaller `MCP1700`.

---

### **External Power Source (Power Supply Subsystem)**

1. CUI Inc `SWI12-9-N-P5` Regulated Wall Supply (via Main Hub / Curiosity Nano 5V Line)

    * $17.71/each
    * [DigiKey Product Page](https://www.digikey.com/en/products/detail/cui-inc./SWI12-9-N-P5/102-3428-ND/5287237)

    | Pros | Cons |
    | --- | --- |
    | Gives steady power (up to 1300 mA) without dying during testing | Highest upfront cost ($17.71) out of the power options |
    | Easily powers the Curiosity Nano, accelerometer, and 3.3V regulator | Keeps the gripper plugged into a wall outlet and is not portable |

1. Tenergy 9V 600mAh Rechargeable Li-Ion Battery (`30003`)

    * $11.99/each
    * [DigiKey Product Page](https://www.digikey.com/en/products/detail/tenergy-corporation/30003/16634139)

    ![tenergy-30003](images/tenergy-30003.png){ width="150" }

    | Pros | Cons |
    | --- | --- |
    | Allows testing the board without wall cords and costs less than the wall adapter ($11.99) | Needs an extra 5V regulator before going into the board |
    | Can be recharged instead of buying new batteries | Needs a separate battery charger |

1. Energizer `EN22` 9V Alkaline Battery

    * $2.75/each
    * [DigiKey Product Page](https://www.digikey.com/en/products/detail/energizer-battery-company/EN22/706980)

    ![en22](images/en22.png){ width="150" }

    | Pros | Cons |
    | --- | --- |
    | Lowest upfront cost ($2.75) and easy to swap in for quick testing | Runs out after about 4 hours at the worst-case current draw (see the Power Budget) and cannot be recharged |
    | Small and easy to clip onto a test board | Needs a 5V regulator and turns extra voltage into heat |

**Choice:** Option 3: 9V Alkaline Battery through the barrel jack

**Rationale:** Having all five team boards plugged into wall outlets at the same time would be difficult to manage, so each board runs from its own 9V battery through a barrel jack. The onboard L7805 regulator turns the 9V into a steady 5V for the Curiosity Nano, LEDs, and push button, and the LD1117V33 then supplies 3.3V to the accelerometer breakout. The battery is inexpensive, easy to swap, and keeps the gripper portable.


## MCC Configuration (PIC18F57Q43)

The microcontroller was configured in MPLAB X with MCC Melody. The settings below are taken from the generated project (`RAS304-Slip-Subsystem.X`) and match the Rev D schematic.

*Table 2: MCC Melody subsystem configuration.*

| Subsystem | MCC Setting | Pins | Purpose |
| --- | --- | --- | --- |
| System clock | HFINTOSC 64 MHz, WDT off | - | CPU clock; baud rates derive from it |
| I2C1 (Host) | 100 kHz, interrupt driven | SCL = RB1, SDA = RB2 | Reads the LIS3DH at 100 Hz |
| UART3 | 115200 baud, 8N1 | TX = RA2 | Slip messages to main hub (J2 pin 2) |
| UART1 | 115200 baud, 8N1 | RX = RC4 | Data from main hub (J2 pin 1) |
| UART5 | 115200 baud, 8N1, printf | TX = RF0, RX = RF1 | USB serial to PC for testing |
| Interrupts | Global interrupts on | - | Needed by the I2C1 driver |
| Pin Manager (GPIO) | See Table 3 | GPIO | Interrupt, slip alert, button, E-STOP, LEDs |

*Table 3: Microcontroller pins used.*

| MCU Pin (Nano Pin) | Function | Dir. | Connected To | Description |
| --- | --- | --- | --- | --- |
| `RB1` (10) | I2C1 SCL | Out (open-drain) | LIS3DH SCL, J3-5 | I2C clock (3.3V pull-up on breakout) |
| `RB2` (9) | I2C1 SDA | In/Out (open-drain) | LIS3DH SDA, J3-6 | I2C data (3.3V pull-up on breakout) |
| `RA2` (45) | UART3 TX | Out | J2-2 (UART_TX) | Serial data to main hub |
| `RC4` (11) | UART1 RX | In | J2-1 (UART_RX) | Serial data from main hub |
| `RB0` (46) | GPIO, weak pull-up | In | J2-3 (ESTOP) | Emergency stop, active low |
| `RA1` (44) | GPIO | Out | J2-4 (SLIP_INT) | Slip alert line to main hub |
| `RA0` (43) | GPIO (IOC) | In | LIS3DH INT1 | Motion interrupt from accelerometer |
| `RA4` (17) | GPIO | In | SW1 (10k pull-up) | Test / clear slip alert, low when pressed |
| `RD0` (20) | GPIO | Out | D3 green LED | On = accelerometer running |
| `RD1` (21) | GPIO | Out | D4 red LED | On = slip; blinking = sensor missing or E-STOP |
| `RF0` / `RF1` | UART5 TX / RX | Out / In | Nano debugger | USB serial to PC |
| `RF3` | GPIO | Out | Nano LED0 | Blinks while main loop runs |
| `RA3, RA7, RB3, RB5, RC0-RC3, RC5, RD3, RD4` | GPIO | Unused | J3 (EH1-EH11) | Spare pins for debugging |

*Table 4: J3 GPIO debug header pinout.*

| J3 Pin | Signal | MCU Pin | J3 Pin | Signal | MCU Pin |
| --- | --- | --- | --- | --- | --- |
| 1 | +5V | - | 2 | GND | - |
| 3 | EH1 | RA3 | 4 | EH2 | RA7 |
| 5 | I2C_SCL | RB1 | 6 | I2C_SDA | RB2 |
| 7 | EH3 | RB3 | 8 | EH4 | RB5 |
| 9 | EH5 | RC0 | 10 | EH6 | RC1 |
| 11 | EH7 | RC2 | 12 | EH8 | RC3 |
| 13 | EH9 | RC5 | 14 | EH10 | RD3 |
| 15 | EH11 | RD4 | 16 | 3.3V | - |

**Note:** The current firmware reports slips to the hub as a UART3 message. RA0 (INT1), RA1 (SLIP_INT), and RA4 (push button) are wired on the PCB and left as digital inputs in MCC, so the hardware interrupt and slip-alert line can be enabled in firmware without any board changes.

> ## Component Selection Rationale Overview

To meet the requirements of creating this PCB Node, I selected a SparkFun LIS3DH accelerometer breakout, an LD1117V33 3.3V regulator, and a 9V alkaline battery with a barrel jack connector.
The ADXL335BCPZ was originally chosen because it was the most reasonably priced and readily available analog accelerometer, but it only comes in a surface-mount package, which the through-hole PCB cannot use. With instructor approval, it was replaced by the SparkFun LIS3DH breakout, which plugs into female headers on the PCB and sends its data digitally over I2C. This removed the need for op-amp filters and peak detectors.
While a wall adapter is an option, having all five of our team members' boards plugged into the wall at the same time would be difficult to manage.
Instead, a 9V battery with a barrel jack connector feeds into the onboard L7805 regulator to provide a steady 5V for the system while allowing mobility.
From this 5V rail, a dedicated LD1117V33 voltage regulator steps the power down to safely supply 3.3V to the accelerometer breakout.