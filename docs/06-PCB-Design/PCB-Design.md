---
title: PCB Design
---

## Overview

This page shows the printed circuit board for the **Arm Motion Control** subsystem. The board is laid out in KiCad [schematic](../04-Schematic/schematic.md). It is a two-layer through hole board.

* **Size:** 100 mm × 92 mm, inside the 100 mm × 100 mm limit.
* **Layers:** top and bottom copper. The layout was drawn for the class rule of a board with no solder mask or silkscreen. The manufactured board (Figures 3–6) came back with green solder mask and white silkscreen, made from the mask and silkscreen Gerbers in the zip.
* **Copper:** 0.5 oz/ft². Both layers have a ground (GND) pour.

## PCB Layout

![Arm Motion Control PCB, top copper](Arm_Motion_Control_PCB_Top.png)
**Figure 1:** Top copper layer (click to enlarge).

![Arm Motion Control PCB, bottom copper (viewed from the bottom)](Arm_Motion_Control_PCB_Bottom.png)
**Figure 2:** Bottom copper layer, mirrored as seen from the bottom of the board (click to enlarge).

Figures 1 and 2 are exported from KiCad. Photos of the manufactured board follow.

## Manufactured Board

### Bare PCB, before soldering

![Bare PCB, top](PCB_Raw_Top.jpg)
**Figure 3:** Bare PCB from the manufacturer, top side, with the YR initials, TOP TEAM107 marking and the J3 pin legend in copper.

![Bare PCB, bottom](PCB_Raw_Bottom.jpg)
**Figure 4:** Bare PCB, bottom side, with the BOTTOM TEAM107 marking.

### Finished PCB, after soldering and testing

![Assembled PCB, top](PCB_Assembled_Top.jpg)
**Figure 5:** Assembled board, top side, with the Curiosity Nano fitted. This board passed the individual Hardware Verification and the Team System Verification.

![Assembled PCB, bottom](PCB_Assembled_Bottom.jpg)
**Figure 6:** Assembled board, bottom side.

**As-built differences from the KiCad design:**

* **DS2** is a red LED, and J5 was left unpopulated.
* **The VR1 heat sink** was not fitted.
* **J3** is a shrouded 2 × 4 header with the same pinout.

No traces were cut and no jumper wires were needed. Bring-up order:

1. Power section first.
2. Checked the +6 V and +5 V rails at TP1 and TP2 with a multimeter, with the Nano removed (the Hardware Verification power check).
3. Fitted the Nano and ran the motor and team-link tests.

## Layout

* **Microcontroller:** the PIC18F57Q43 Curiosity Nano sits in the left-centre of the board on two 1 × 28 female headers. Its USB connector faces the bottom edge. Only traces run under the Nano; no components or vias are placed there.
* **Power input:** this is the top-right corner. The 9 V jack J1 feeds fuse F1, then diode D1, then the regulators VR1 (LM317T, +6 V) and VR2 (L7805, +5 V).
    * Each regulator's input and output capacitors (C1–C4) sit next to its pins.
    * VR1's heat sink stands at the right edge. The top copper under it is removed, because the LM317T tab and the heat sink are at +6 V and the layout did not rely on solder mask.
* **Motor driver:** U1 (FAN8100N) is at the lower right.
    * C6, C7 and C8 decouple its supply pins.
    * The motor terminal J2 is on the right edge, so the motor leads leave the board directly.
    * The heat-sink fin leads of U1 connect solidly to the GND pour on both layers, so the pour helps cool the driver.
* **Team link:** the J3 2 × 4 header and its resistors R2–R6 are to the right of the Nano. The J3 pin-out is printed in copper at the lower left, so it stays readable even on a board without silkscreen.
* **Debug and test:**
    * Button SW1, debug LED DS2 and expansion header J4 are on the left.
    * Test points TP1 (+6 V), TP2 (+5 V) and TP3 (GND) are next to the regulators.
    * The 0.1 in test header J5 (PWM1, PWM2, SPEED_SET, ARM_IN_POS, GND) is beside the Nano.
* **Mechanical:** there are four M3 mounting holes. A copper outline runs around the board edge.

## Manufacturing Rules

| Rule | Requirement | This board |
|---|---|---|
| Board size | ≤ 100 × 100 mm | 100 × 92 mm |
| Layers | 2 copper, no solder mask or silkscreen | Top and bottom copper. Mask and silkscreen files are included; the manufacturer applied them to the final board |
| Copper | 0.5 oz/ft²; check traces above 500 mA with a trace width calculator | Worst case is 0.65 A, the 9 V input at motor stall. IPC-2221 (external layer, 10 °C rise, 0.5 oz) needs about 13 mil. |
| Power and ground traces | ≥ 40 mil wide, ≥ 6 mil spacing | All power, ground and motor traces are 40 mil (1.016 mm) |
| Signal traces | ≥ 15 mil width and spacing | 15 mil (0.381 mm) width, 15 mil clearance |
| Holes and vias | ≥ 0.5 mm, no blind or buried vias | Smallest hole 0.6 mm (vias, 23.6 mil); four through vias, none under a component |
| Ground plane | Pour on both sides | GND pour on top and bottom; thermal-relief spokes are 40 mil |
| Initials | Large bold text on top copper | "YR", 7 mm bold |
| Output files | Gerber RS-274X, Excellon drill in inches | See Downloads |

The power and ground rules are set as KiCad net classes: Default (15 mil track, 15 mil clearance) and Power (40 mil track). The custom rule file `Arm_Motion_Control.kicad_dru` gives the Nano GND pads and the FAN8100N fin a solid connection to the pour. The design rules check passes with **0 errors and 0 unconnected pads**.

The drill file uses 0.6, 0.8, 0.9, 1.0, 1.1, 1.3 and 1.7 mm holes plus the 3.2 mm mounting holes. The FAN8100N fin leads and the J1 power jack use slotted holes.

## Downloads

* PCB layout, top and bottom copper: [*PDF download*](Arm_Motion_Control_PCB.pdf). It is printed at 1:1 scale, so components can be checked against the printout before fabrication.
* KiCad project, including the schematic, the PCB, the YR_Custom symbol and footprint libraries and the design rules: [*Zip download*](Arm_Motion_Control_KiCad.zip).
* Gerber and drill files: [*Zip download*](YixiangRen107_Gerbers.zip). The zip contains Top.art, Bottom.art, Outline.art, SolderMaskTop.art, SolderMaskBottom.art, SilkscreenTop.art, SilkscreenBottom.art and Drill.drl.
