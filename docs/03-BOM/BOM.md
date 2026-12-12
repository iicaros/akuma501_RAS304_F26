---
title: Bill of Materials
hide:
  - navigation
  - toc
tags:
- tag1
- tag2
---

## Overview

This Bill of Materials covers every component on my slip-detection subsystem schematic: the LIS3DH accelerometer breakout (I2C), power regulation, debug LEDs and push button, test points, and the Curiosity Nano interface headers. Parts are grouped by supplier:

* **DigiKey**: parts ordered for this board. Quantities follow the class rule of one for the breadboard, one for the PCB, and 1-2 spares, rounded up to a price break where that was cheaper.
* **TECH 162**: parts taken from the lab inventory or the course kit (capacitors, headers, barrel jack, fuse and fuse holder). These are not ordered.
* **On hand**: parts I already own (LEDs, resistors, tactile switch, jumper shunts and the 1N4007 diode). These are not ordered.

This is the final BOM for the Rev D board, laid out in the class BOM template. All DigiKey parts were ordered on 11/16/2026 and all were received. Unit production cost is the DigiKey unit price at a higher quantity price break, which shows what the board would cost in volume. Surplus is the number received minus the number needed per board.

All parts are through-hole. The accelerometer is a SparkFun LIS3DH breakout with 0.1 in headers (approved by the instructor), which plugs directly into the PCB. The Curiosity Nano board is not included because it is supplied separately.

## Bill of Materials

*Table 1: Bill of Materials for the slip-detection subsystem.*

<div class="bom-table" markdown="1">

| **Part Name/Description** | **Unit Quantity** | **Unit Prototype Cost** | **Total Prototype Cost** | **Unit Production Cost** | **Total Production Cost** | **Manufacturer** | **Manufacturer Part #** | **Vendor Link** | **Datasheet Link** | **Supplier** | **Supplier Part #** | **# Ordered** | **Date Ordered** | **# Received** | **Surplus** | **Schematic Reference Designators** |
|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|
| SparkFun LIS3DH 3-axis accelerometer breakout with headers, I2C, 3.3 V, 0.1 in pins | 1 | $7.70 | $7.70 | $7.70 | $7.70 | SparkFun Electronics | SEN-20659 | [DigiKey](https://www.digikey.com/en/products/detail/sparkfun-electronics/20659/21703932) | [Datasheet](https://www.st.com/resource/en/datasheet/lis3dh.pdf) | DigiKey | 1568-20659-ND | 2 | 11/16/2026 | 2 | 1 | U3 |
| PC test point, miniature, red, through-hole | 11 | $0.20 | $2.23 | $0.19 | $2.09 | Keystone Electronics | 5000 | [DigiKey](https://www.digikey.com/en/products/detail/keystone-electronics/5000/255326) | [Datasheet](https://www.keyelco.com/userAssets/file/M65p84.pdf) | DigiKey | 36-5000-ND | 13 | 11/16/2026 | 13 | 2 | TP1-TP11 |
| 5 V linear regulator, 1.5 A, TO-220 | 1 | $1.14 | $1.14 | $0.83 | $0.83 | STMicroelectronics | L7805CV | [DigiKey](https://www.digikey.com/en/products/detail/stmicroelectronics/L7805CV/585964) | [Datasheet](https://www.st.com/resource/en/datasheet/l78.pdf) | DigiKey | 497-1443-5-ND | 3 | 11/16/2026 | 3 | 2 | U1 |
| 3.3 V LDO regulator, 800 mA, TO-220 | 1 | $0.80 | $0.80 | $0.71 | $0.71 | STMicroelectronics | LD1117V33 | [DigiKey](https://www.digikey.com/en/products/detail/stmicroelectronics/LD1117V33/586012) | [Datasheet](https://www.st.com/resource/en/datasheet/ld1117.pdf) | DigiKey | 497-1491-5-ND | 3 | 11/16/2026 | 3 | 2 | U2 |
| Female socket header, 1x40, 2.54 mm, through-hole (cut to two 1x28 for Curiosity Nano and two 1x6 for LIS3DH breakout) | 2 | $0.00 | $0.00 | $0.00 | $0.00 | Generic (lab stock) | 1x40 female header, 2.54 mm | [DigiKey](https://www.digikey.com/en/products/result?keywords=1x40%20female%20header%202.54mm) | N/A | TECH 162 | Lab stock | 0 | N/A | 2 | 0 | U3, U4 (sockets) |
| Male pin header, 1x40, 2.54 mm, through-hole, breakaway (cut to 2x4, 2x8 and two 1x2) | 1 | $0.00 | $0.00 | $0.00 | $0.00 | Sullins Connector Solutions | PREC040SABN-RC | [DigiKey](https://www.digikey.com/en/products/detail/sullins-connector-solutions/PREC040SABN-RC/2775014) | [Datasheet](https://www.digikey.com/en/products/detail/sullins-connector-solutions/PREC040SABN-RC/2775014) | TECH 162 | Lab stock | 0 | N/A | 1 | 0 | J2, J3, JP1, JP2 |
| DC barrel jack, 2.1 x 5.5 mm, through-hole | 1 | $0.00 | $0.00 | $0.00 | $0.00 | Same Sky (CUI Devices) | PJ-102AH | [DigiKey](https://www.digikey.com/en/products/detail/same-sky-formerly-cui-devices/PJ-102AH/408448) | [Datasheet](https://www.sameskydevices.com/product/resource/pj-102ah.pdf) | TECH 162 | Lab stock | 0 | N/A | 1 | 0 | J1 |
| Fuse holder, 5 x 20 mm cartridge, PCB through-hole | 1 | $0.00 | $0.00 | $0.00 | $0.00 | Keystone Electronics | 4628 | [DigiKey](https://www.digikey.com/en/products/detail/keystone-electronics/4628/2137316) | [Datasheet](https://www.digikey.com/en/products/detail/keystone-electronics/4628/2137316) | TECH 162 | Lab stock | 0 | N/A | 1 | 0 | F1 (holder) |
| Fuse, 1 A, 5 x 20 mm cartridge | 1 | $0.00 | $0.00 | $0.00 | $0.00 | Eaton Bussmann | BK1-S500-1-R | [DigiKey](https://www.digikey.com/en/products/detail/eaton-electronics-division/BK1-S500-1-R/5420003) | [Datasheet](https://www.digikey.com/en/products/detail/eaton-electronics-division/BK1-S500-1-R/5420003) | TECH 162 | Lab stock | 0 | N/A | 1 | 0 | F1 |
| 10 uF aluminum electrolytic capacitor, 50 V, radial, 4 mm dia, 2 mm lead spacing | 3 | $0.00 | $0.00 | $0.00 | $0.00 | Generic (lab capacitor assortment) | 10uF 50V 4mm radial | [DigiKey](https://www.digikey.com/en/products/result?keywords=10uF%2050V%20radial%204mm) | N/A | TECH 162 | Lab stock / kit | 0 | N/A | 3 | 0 | C1, C2, C3 |
| 0.1 uF ceramic capacitor, +/-10%, X7R, 50 V, radial | 3 | $0.00 | $0.00 | $0.00 | $0.00 | Vishay BC Components | K104K10X7RF5UH5 | [DigiKey](https://www.digikey.com/en/products/detail/vishay-beyschlag-draloric-bc-components/K104K10X7RF5UH5/2356879) | [Datasheet](https://www.vishay.com/docs/45171/kseries.pdf) | TECH 162 | Lab stock | 0 | N/A | 3 | 0 | C4, C5, C6 |
| Rectifier diode, 1000 V, 1 A, DO-41, axial | 1 | $0.00 | $0.00 | $0.00 | $0.00 | Diodes Incorporated (or equivalent) | 1N4007 | [DigiKey](https://www.digikey.com/en/products/result?keywords=1N4007) | [Datasheet](https://www.diodes.com/assets/Datasheets/ds28002.pdf) | On hand | Own stock | 0 | N/A | 1 | 0 | D2 |
| Tactile switch, SPST-NO, 6 x 6 mm, 50 mA 24 V, through-hole | 1 | $0.00 | $0.00 | $0.00 | $0.00 | TE Connectivity | 1825910-6 | [DigiKey](https://www.digikey.com/en/products/detail/te-connectivity-alcoswitch-switches/1825910-6/1632536) | [Datasheet](https://www.digikey.com/en/products/detail/te-connectivity-alcoswitch-switches/1825910-6/1632536) | On hand | Own stock | 0 | N/A | 1 | 0 | SW1 |
| Jumper shunt, 2-position, 2.54 mm | 2 | $0.00 | $0.00 | $0.00 | $0.00 | Generic | 2.54 mm jumper shunt | [DigiKey](https://www.digikey.com/en/products/result?keywords=jumper%20shunt%202.54mm) | N/A | On hand | Own stock | 0 | N/A | 2 | 0 | JP1, JP2 (shunts) |
| LED, green 569 nm, 3 mm (T-1), diffused, through-hole | 2 | $0.00 | $0.00 | $0.00 | $0.00 | Lite-On | LTL-4231N | [DigiKey](https://www.digikey.com/en/products/detail/lite-on-inc/LTL-4231N/214440) | [Datasheet](https://www.digikey.com/en/products/detail/lite-on-inc/LTL-4231N/214440) | On hand | Own stock | 0 | N/A | 2 | 0 | D1, D3 |
| LED, red 625 nm, 3 mm (T-1), diffused, through-hole | 1 | $0.00 | $0.00 | $0.00 | $0.00 | Lite-On | LTL-4221N | [DigiKey](https://www.digikey.com/en/products/detail/lite-on-inc/LTL-4221N/214530) | [Datasheet](https://www.digikey.com/en/products/detail/lite-on-inc/LTL-4221N/214530) | On hand | Own stock | 0 | N/A | 1 | 0 | D4 |
| Resistor 1 kOhm, 5%, 1/4 W, carbon film, axial | 1 | $0.00 | $0.00 | $0.00 | $0.00 | Stackpole Electronics | CF14JT1K00 | [DigiKey](https://www.digikey.com/en/products/detail/stackpole-electronics-inc/CF14JT1K00/1830350) | [Datasheet](https://www.seielect.com/catalog/sei-cf_cfm.pdf) | On hand | Own stock | 0 | N/A | 1 | 0 | R1 |
| Resistor 10 kOhm, 5%, 1/4 W, carbon film, axial | 1 | $0.00 | $0.00 | $0.00 | $0.00 | Stackpole Electronics | CF14JT10K0 | [DigiKey](https://www.digikey.com/en/products/result?keywords=CF14JT10K0) | [Datasheet](https://www.seielect.com/catalog/sei-cf_cfm.pdf) | On hand | Own stock | 0 | N/A | 1 | 0 | R2 |
| Resistor 220 Ohm, 5%, 1/4 W, carbon film, axial | 2 | $0.00 | $0.00 | $0.00 | $0.00 | Stackpole Electronics | CF14JT220R | [DigiKey](https://www.digikey.com/en/products/result?keywords=CF14JT220R) | [Datasheet](https://www.seielect.com/catalog/sei-cf_cfm.pdf) | On hand | Own stock | 0 | N/A | 2 | 0 | R3, R4 |
| **Total cost per board** | | | **$11.87** | | **$11.32** | | | | | | | | | | | |

</div>

**Prototype cost per board:** $11.87

**Production cost per board:** $11.32

*Per-board costs do not include the Curiosity Nano or the 9V battery.*

**DigiKey order total (before tax and shipping): $23.86**

*Total Prototype and Production Cost = Unit Quantity x Unit Cost. The DigiKey order total uses # Ordered x Unit Prototype Cost. TECH 162 and on-hand parts are listed at $0.00 because they are not purchased.*

Prices were taken from DigiKey on 11/12/2026 and 11/15/2026 at the quantity tier being ordered.

The spreadsheet version is available [here](ak_bom_304.xlsx).