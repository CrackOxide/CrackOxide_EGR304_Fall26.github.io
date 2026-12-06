---
title: Hardware V2.0
---

## Overview

Version 1 of the Arm Motion Control board did its job. It was manufactured, assembled with no trace cuts or jumper wires, passed the individual Hardware Verification, and ran the full pick-and-place handshake in the Team System Verification. Building it and connecting it to the other two boards also showed what a second version should change.

The biggest lessons came from the team link, not from this board alone:

* **No cable could be used.** The three boards did not share one connector and cable plan, so the link had to be built from loose jumper wires on a breadboard, and the signals were not always stable.
* **Logic levels did not match.** One board ran its PIC at 5 V and the others at 3.3 V, so a resistor had to be added in the wiring.

Other changes come from the board itself: timed moves instead of position feedback, a linear regulator that needs a heat sink, and no motor current sensing.

The changes below refer to the rev 2.5 schematic in Figure 1. The reference designators (J3, R2, VR1 and so on) are the ones on that schematic.

![Arm Motion Control schematic, rev 2.5](Arm_Motion_Control_Schematic_rev2.5.png)
**Figure 1:** Rev 2.5 schematic, as manufactured (click to enlarge). The changes proposed on this page are made against this drawing.

## Proposed Changes

### 1. One keyed connector and one cable for the whole team

**Problem:**

* J3 is a 2 × 4 header, but the team never agreed on one connector, orientation and cable for all three boards.
* In the final verification there were no female-to-female jumper wires, and no ribbon cable fitted all three boards. Every signal had to go through a breadboard on loose wires.
* Wires came loose while the boards were handled, and the team-link signals were not always stable during testing.

**Change:**

* Fit the same **keyed 2 × 4 IDC box header** on all three boards: same pin 1 corner, same pinout, same position near the board edge.
* Connect the boards with **one 8-wire ribbon cable with three IDC connectors** crimped on it.
* Keep the copper pin legend next to J3.

**Why:** the key makes it impossible to plug the cable in backwards. Crimped connectors do not work loose. One cable also makes the system quick to set up for a student (PR-09, PR-10, PR-15).

### 2. Level-safe team-link inputs and a defined SPEED_SET

**Problem:**

* The Gripper board powers its PIC from 5 V, so its OBJ_HELD output is a 5 V signal.
* This board's inputs (RD0, RD1, RD3) go straight to a 3.3 V PIC, with only the 10 kΩ pull-downs R2, R3 and R5. A 5 V signal on RD3 is above the pin's VDD + 0.3 V limit, so a 1.3 kΩ resistor had to be added in the breadboard wiring.
* SPEED_SET (RA1) has an RC filter, R7 and C5, but no pull-down. When pin 6 is unplugged it floats, and the speed reads at random.

**Change:**

* Add a **1 kΩ series resistor on each of the three digital inputs**, between J3 and the PIC.
    * If a 5 V signal arrives, the resistor limits the current into the pin's protection diode to about 1 mA, well inside the 20 mA clamp-current rating.
    * A 3.3 V signal still reads high: the drop across 1 kΩ into the 10 kΩ pull-down is about 0.3 V.
* Add a **100 kΩ pull-down on SPEED_SET**, so an unplugged wire reads 0 V, the slowest speed.
* For the team: write "all team-link signals are 0 / 3.3 V" into the interface definition before anyone lays out a board.

**Why:** a wiring mistake or a teammate's design choice should not be able to damage this board, and an unplugged wire should always give a known, safe state (PR-12, PR-14).

### 3. Joint position feedback on J4

**Problem:**

* The arm moves for a fixed time; there is no position sensor.
* The firmware scales the move time with the duty cycle and makes the place move as long as the pick move, but the motor runs a little differently with and without a load. Over many cycles the pick and place positions drift.
* A drifting position also makes calibration (PR-05, PR-06) and repeatability (PR-02, PR-04) hard to show.

**Change:**

* Mount a **potentiometer on the joint** and wire it to J4, which already has 3.3 V, GND and the analog-capable pin RA0.
* Add an RC filter on the board, as on SPEED_SET.
* Change the firmware to stop each move at an ADC target instead of after a fixed time.

**Why:**

* Closed-loop positions remove the drift.
* Calibration becomes as simple as storing two ADC values.
* The rest of the state machine stays the same.

The spare pins on J4 were kept for exactly this purpose (PR-02, PR-04, PR-05, PR-11).

### 4. A cooler, more efficient motor supply

**Problem:**

* VR1, the LM317T, drops 9 V − 0.45 V (D1) − 6 V ≈ 2.5 V. At motor stall that is about 1.6 W, which needs the heat sink from the power budget.
* The heat sink was not fitted on the final board. That was fine because the demo motor ran unloaded, but a loaded arm can stall.
* The LM317T tab is at +6 V, so the heat sink is live, and the top copper under it had to be removed.

**Change:**

* Replace VR1 with a **small step-down (buck) regulator set to 6 V**, either a through-hole module or a design built from discrete parts.
* Replace D1 with a **P-channel MOSFET** for reverse-polarity protection, which drops almost no voltage.
* If the linear regulator is kept, fit the heat sink with an insulating pad, so it is not at +6 V.

**Why:** a buck regulator wastes very little power, needs no heat sink, and leaves more headroom for a stronger motor (PR-14).

### 5. Motor current sensing

**Problem:**

* The FAN8100N has no current-sense output, so the firmware cannot tell when the motor has stalled against a hard stop or an obstacle.
* Only F1 protects the motor, and a 1 A slow-blow fuse takes a long time to open at a 0.43 A stall.

**Change:**

* Add a **0.5 Ω sense resistor** between the FAN8100N ground return and GND.
* Feed its voltage through an op-amp gain stage, using a spare channel like the team's MCP6004, into a spare ADC pin.
* Alternatively, use a driver with a built-in current-sense output, such as the DRV8874 that was compared in Component Selection.

**Why:**

* The firmware can stop the motor within milliseconds of a stall, which protects the gearbox, the driver and the user (PR-12, PR-14).
* A stall against a mechanical stop can also serve as a homing reference.

### 6. Smaller build and debug fixes

* **BOM matches the build:** list the LED color that is actually fitted (DS2 is red on the final board).
* **Fit J5** with a right-angle header, so a scope probe can clip on without reaching across the Nano.
* **Add a second debug LED**, so STOP and FAULT are shown by a color instead of a blink rate.
* **Strain relief for the motor wires** at J2: the leads are thin and the terminal block is at the board edge.

## Summary

| # | Change | Observed in V1 | Effort | Priority |
|---|---|---|---|---|
| 1 | Keyed IDC header and one ribbon cable for all boards | Flying wires on a breadboard, unstable signals | Low (part swap and team agreement) | High |
| 2 | Series resistors on team-link inputs, SPEED_SET pull-down | 5 V OBJ_HELD needed an added resistor; floating SPEED_SET | Low (4 resistors) | High |
| 3 | Joint potentiometer on J4 and closed-loop moves | Timed moves drift over many cycles | Medium (mechanics and firmware) | High |
| 4 | Buck regulator and MOSFET reverse protection | Heat sink needed and left unfitted; live tab | Medium | Medium |
| 5 | Motor current sensing | No stall detection | Medium | Medium |
| 6 | BOM, J5, second LED, strain relief | Small build and debug issues | Low | Low |

Items 1 and 2 are cheap and would have saved the most time in the team integration, so they come first. Item 3 is the change that would most improve how the arm itself performs.
