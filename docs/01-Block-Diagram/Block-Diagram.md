---
title: Individual Block Diagram
---

## Overview

This block diagram shows the blocks of the Arm Motion Control board, how power and signals move between them, and how the board connects to the rest of the team.

* **Microcontroller:** the board runs on a PIC18F57Q43 Curiosity Nano. The Nano is powered from its own USB port and uses 3.3 V logic with a 0–3.3 V analog range.
* **Power:** a 9 V DC wall adapter plugs into a barrel jack.
    * The input goes through a 1 A slow-blow fuse and a 1N5819 reverse-polarity diode.
    * An LM317T, set by R11 = 240 Ω and R12 = 910 Ω, makes the 6.0 V motor rail.
    * An L7805 makes the 5 V logic rail.
    * Motor current never passes through the microcontroller board.
    * In the diagram, the power-supply blocks (adapter, fuse, diode, both regulators and the Nano's USB supply) are grouped in a dashed **POWER SUPPLY** box. The power path is drawn only from the source to the regulators. Blocks that receive power have no supply lines pointing to them; instead the rail each block runs from is written in bold inside it (for example **PVCC +6 V / VCC +5 V** on the H-bridge, **3.3 V** on the LED, button and J4).
* **Actuator:** an onsemi FAN8100N H-bridge drives a 6 V DFRobot FIT0579 DC gearmotor (298:1). The motor has two wires, M+ and M−. RC4 and RC5 (PWM1 outputs 1 and 2, routed with PPS) provide the two PWM inputs.
* **Debug:**
    * A status LED on RE0.
    * A push button on RE1, using the weak pull-up.
    * Expansion header J4, which brings out 3.3 V, GND and the spare pins RA0, RA2, RB2 and RB3.
* **Team connection:** the board connects to the Gripper & Object Handling board through the 8-pin team link: a 2 × 4 pin header (J3) and female-to-female jumper wires, one per signal.
    * **As built:** the lab had no female-to-female jumper wires, so in the final team verification all three boards were wired to a solderless breadboard used only as a wiring bus. The Gripper board runs at 5 V, so its OBJ_HELD output reached this board through a 1.3 kΩ series resistor.
    * It receives SAFE_OK, RUN_REQ, OBJ_HELD and the analog SPEED_SET.
    * It sends GRIP_CMD and ARM_IN_POS.
    * Pin 7 (GRIP_FORCE) is not used on this board and is left open. Pin 8 is GND.
* **Ground:** all grounds are tied together. This includes USB, the 9 V supply, the H-bridge and team-link pin 8.

## Block Diagram

![Arm Motion Control individual block diagram](Arm_Motion_Control_Individual_Block_Diagram.png)
**Figure 1:** Arm Motion Control individual block diagram.

## How Each Block Meets the Product Requirements

The product requirements (PR-01 to PR-18) are defined on the team's [Product Requirements](https://egr304-2026-f-107.github.io/04-Product-Requirements/) page.

| Block | What it does | Product requirements it supports |
|---|---|---|
| 9 V adapter and barrel jack J1 | External supply for the motor side, so no mains wiring is on the board | PR-14, PR-15 |
| Fuse F1 and diode D1 | F1 opens on a sustained short or stall; D1 blocks a reversed adapter | PR-12, PR-14 |
| LM317T, 6.0 V motor rail | Holds the motor voltage at its 6 V rating, so speed depends only on the PWM duty | PR-02, PR-14 |
| L7805, 5 V logic rail | Supplies the FAN8100N logic and the power LED DS1 | PR-14 |
| PIC18F57Q43 Curiosity Nano | Runs the state machine, PWM, ADC and team-link I/O; USB programming lets a student change and reload the code | PR-01, PR-07, PR-15, PR-16 |
| FAN8100N H-bridge | Drives the motor forward and in reverse from two PWM pins; both inputs are pulled low, so the motor is off during reset | PR-01, PR-07, PR-12, PR-14 |
| FIT0579 gearmotor | Moves the arm joint between the pick and place positions | PR-01, PR-02, PR-07 |
| Team-link inputs (SAFE_OK, RUN_REQ, OBJ_HELD) | 10 kΩ pull-downs make a missing wire read 0, which the firmware treats as stop | PR-01, PR-12 |
| Team-link outputs (GRIP_CMD, ARM_IN_POS) | Tell the Gripper board when to close and when the arm is in position | PR-01, PR-03, PR-08 |
| SPEED_SET input (ADC with RC filter) | Lets the user change the arm speed from the User board knob | PR-07, PR-16 |
| Debug LED DS2 and button SW1 | Show the firmware state and run the stand-alone motor and link tests | PR-15, PR-18 |
| Test points TP1–TP3 and test header J5 | Make the rails and the PWM signals easy to measure | PR-14, PR-18 |
| Expansion header J4 | Spare 3.3 V, GND and analog-capable pins for a future position sensor | PR-10, PR-11 |
| Common ground | One reference for USB, the 9 V supply and team-link pin 8 | PR-14 |

## Resources

The block diagram source files (the editable draw.io file and the exported PNG) are available as a [*Zip download*](Arm_Motion_Control_Individual_Block_Diagram_source.zip). The draw.io file can also be opened directly: [*Arm_Motion_Control_Individual_Block_Diagram.drawio*](Arm_Motion_Control_Individual_Block_Diagram.drawio).
