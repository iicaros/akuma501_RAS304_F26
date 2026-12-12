---
title: Hardware V2.0
---

## Overview

The Rev D board works. It powers up from the 9V battery, reads the LIS3DH accelerometer over I2C, detects slips, and reports them to the main hub over UART. Building and testing it showed several things that a Version 2.0 should do better. The changes below are grouped by subsystem and refer to the Rev D schematic in Figure 1.

![Rev D schematic](../04-Schematic/Screenshot.png)

**Figure 1:** Rev D schematic that the Version 2.0 changes are based on.

## Power Supply

**Replace the L7805 linear regulator with a buck converter.** In Rev D, U1 (L7805) drops about 8.2V down to 5V and turns the difference into heat. At the worst-case 125 mA that is about 0.4 W wasted, which is more than the whole 5V rail uses. A small switching regulator (or a drop-in switching module in a TO-220 footprint, such as the R-78E5.0-0.5) is about 90% efficient, so the battery current would fall by roughly a third. Battery life is the main limit found in the power budget (about 4 hours worst case), so this is the single biggest improvement.

**Use a lower-current 3.3V regulator.** U2 (LD1117V33) can supply 800 mA, but the only load on the 3.3V rail is the LIS3DH at about 2 mA. The LD1117's own quiescent current (5 - 10 mA) is several times larger than its load. A small LDO such as the MCP1700-3302E (250 mA, about 2 µA quiescent) is more than enough and costs less.

## Logic Levels

**Run the microcontroller and the accelerometer at the same voltage.** In Rev D, the Curiosity Nano runs at 5V (JP2 connects +5V to VTG) but the LIS3DH runs at 3.3V. This causes two problems:

* The I2C lines (SCL, SDA) are pulled up to 3.3V by the breakout, so the 5V microcontroller is reading 3.3V logic. It works because the PIC's I2C pins are open-drain, but it leaves little margin.
* The LIS3DH INT1 output only swings to 3.3V, but RA0 is set to Schmitt-trigger input levels, which need about 0.8 x 5V = 4V to read high. INT1 may not be read reliably, which is one reason the current firmware does not use it yet.

Version 2.0 should either run the Curiosity Nano at 3.3V (it supports 1.8V - 5.5V, so the whole board could use one 3.3V rail) or add a proper level shifter (for example, BSS138 MOSFET shifters) on SCL, SDA, and INT1. If the board stays at 5V, a quick firmware fix is to set RA0 to TTL input levels (a high is about 2V), but a hardware fix is more robust.

## Sensor Placement

**Move the accelerometer off the main board.** In Rev D, the LIS3DH breakout (U3) plugs into headers on the PCB, so it senses the vibration of the PCB and not the vibration of the object in the gripper. Slip is best detected at the gripper fingers. Version 2.0 should connect the sensor through a short cable and a keyed connector (for example, a 4-pin JST connector carrying 3.3V, GND, SCL, and SDA, like SparkFun's Qwiic system) so it can be mounted right on the finger.

## Team Connector

**Use the unused J2 pins.** Pins 5, 6, and 7 are not connected. They should carry extra grounds between the UART and ESTOP signals, which gives a better return path and less noise on the cable between boards.

**Add protection on the inter-board signals.** UART_RX, ESTOP, and SLIP_INT go straight from J2 to the microcontroller pins. Small series resistors (about 100 - 330 ohms) would protect the pins if two boards drive the same line or if another board is powered at a different voltage. ESTOP currently depends on the PIC's internal weak pull-up. A 10k pull-up on the board would make the default state certain even while the microcontroller is being reprogrammed.

## User Interface

**Use less LED current.** The debug LEDs (D3, D4) use 220-ohm resistors, which gives about 13.6 mA each. Modern LEDs are clearly visible at 2 - 5 mA, so 1k resistors would save about 20 mA when both LEDs are on. The always-on power LED (D1) could also be removed or given a larger resistor, since it uses battery power the whole time the board is on.

**Debounce the push button in hardware.** SW1 has a 10k pull-up (R2) but no capacitor. A 0.1 µF capacitor across the switch would remove contact bounce. R2 could also be removed by using the PIC's internal weak pull-up on RA4.

## Firmware and Board Layout

* Connect SLIP_INT (RA1), INT1 (RA0), and the push button (RA4) in firmware. These are wired on the Rev D board but not yet used. Using INT1 would let the LIS3DH detect motion on its own and wake the microcontroller only when needed, which also saves power.
* Add a ground test point loop near the power section so a scope probe ground clip can be attached easily.
* With experience from this board, switching some passive parts to surface-mount (0805) would make the board smaller. The Curiosity Nano could stay on headers so it can still be removed for programming.

## Summary

| Area | Rev D | Version 2.0 | Why |
| --- | --- | --- | --- |
| 5V regulator | L7805 linear | Buck converter | Longer battery life, less heat |
| 3.3V regulator | LD1117V33 (800 mA, 5 - 10 mA quiescent) | MCP1700 (250 mA, 2 µA quiescent) | Load is only 2 mA |
| Logic levels | PIC at 5V, sensor at 3.3V | Single 3.3V rail or level shifter | Reliable I2C and INT1 |
| Sensor | On the PCB | Remote, on the gripper finger | Senses the object, not the board |
| J2 connector | Pins 5 - 7 unused | Extra grounds on pins 5 - 7, series resistors on signals | Less noise, protected pins |
| LEDs | 220 ohm (13.6 mA) | 1k (about 3 mA) | Saves power |
| Push button | Pull-up only | Pull-up plus debounce capacitor | Clean button presses |
