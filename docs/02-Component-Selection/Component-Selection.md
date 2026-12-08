---
title: Component Selection
---

## Overview

This page records how each major part of the **Arm Motion Control** board was chosen. For every function, at least three options were compared, the decision is stated, and the reason is tied to the team's product requirements (PR numbers from the [team report](https://egr304-2026-f-107.github.io/04-Product-Requirements/)). Several choices changed after the first submission; each section says what changed and why.

The same criteria were used for every part:

| Criterion | Why it matters | Related requirements |
|---|---|---|
| Current and voltage ratings above the worst case in this circuit, with margin | Parts must stay inside their limits, including at motor stall | PR-14, Regulation 6.7 |
| Fits the class rules: through-hole (nothing smaller than 0805), not obsolete when ordered, full datasheet, no breakout module without approval | The board must be hand-soldered, prototyped on a breadboard and reviewed | PR-10, PR-14 |
| Uses parts already in hand or stocked in Peralta 109 where possible | Keeps the subsystem inside the team budget | PR-17 |
| Simple interface to the PIC18F57Q43 (few pins, no extra drivers) | Easier firmware and easier for students to follow | PR-07, PR-15, PR-16 |
| Leaves room to add parts later (sockets, spare pins, header) | The arm is meant to be modified and expanded | PR-10, PR-11 |
| Fails safe (protection features, known state when unplugged) | Motion must stop predictably | PR-12, Regulation 6.3 / 6.7 |

## Final Major Components

The table below is the final set of major parts on the manufactured board. Passive parts, connectors, LEDs and the push button are left out; they are listed in the [BOM](../03-BOM/BOM.md). The sections after the table show the options compared for each function and why each part was chosen.

| Function | Final part | Key ratings | Why it was chosen | Requirements |
|---|---|---|---|---|
| Microcontroller | Microchip PIC18F57Q43 Curiosity Nano (DM164150) | 64 MHz, 3.3 V I/O, 12-bit ADC, 16-bit PWM, USB programming and power | Team standard on all three boards; plugs into headers so it can be removed or replaced | PR-07, PR-10, PR-15, PR-16 |
| H-bridge motor driver | onsemi FAN8100N (12-DIPH-300) | Two channels, 1.5 A per channel, accepts 3.3 V logic inputs | Already in hand ($0); two-input forward/reverse interface matches the PWM pins | PR-07, PR-14, PR-17 |
| Joint motor | DFRobot FIT0579 micro metal gearmotor, 298:1 | 6 V, 0.43 A maximum stall | Chosen for budget and efficiency; low stall current keeps the 6 V rail and the fuse well inside their ratings | PR-01, PR-07, PR-17 |
| Motor regulator | STMicroelectronics LM317T, set to 6.0 V | 1.5 A, TO-220, thermal shutdown | No fixed 6 V regulator was orderable; two 1 % resistors set 6.0 V | PR-14 |
| Logic regulator | STMicroelectronics L7805CV | 5 V, 1.5 A, TO-220 | Supplies the FAN8100N logic (VCC) and the power LED | PR-14 |
| Power supply | MEAN WELL GST25A09-P1J wall adapter | 9 V, 2.55 A | Enough headroom over the LM317T dropout; external, so mains wiring stays off the board | PR-14, PR-15 |
| Input protection | Littelfuse 0218001.MXP fuse and onsemi 1N5819 Schottky diode | 1 A slow-blow; 1 A, 40 V | The fuse opens on a sustained fault; the diode blocks a reversed adapter | PR-12, PR-14 |

**Position sensor:** none in the final design. The arm uses timed moves, and spare pins on J4 are kept for a future sensor (see [Hardware V2.0](../08-Hardware-V2/Hardware-V2.md)).

## H-Bridge Motor Driver


1. Pololu DRV8874 single brushed DC motor driver carrier

    <img width="300" height="240" alt="image" src="https://github.com/user-attachments/assets/38b76673-50e1-4af0-a5eb-e566417c6706" />

    * $11.94/each
    * [link to product](https://www.pololu.com/product/4035)

    | Pros                                      | Cons                                                             |
    | ----------------------------------------- | ---------------------------------------------------------------- |
    | PH/EN mode controls speed and direction with one PWM pin plus one GPIO, which matches our pin map. | Most expensive of the three drivers. |
    | Integrated current sensing and regulation (IPROPI, VREF) limits motor current without an external shunt resistor. | Needs PMODE and nSLEEP wired, which adds two connections compared with a two-input driver. |
    | Undervoltage, overcurrent and thermal protection, plus an nFAULT output the firmware can read. |
    | Includes 0.1" breakaway headers, so it can be hand soldered and tested on a breadboard. |

2. Adafruit DRV8871 DC motor driver breakout

    <img width="300" height="240" alt="image" src="https://github.com/user-attachments/assets/9b804e04-1f90-4262-ad4d-f8481fda9566" />


    * $7.50/each
    * [Link to product](https://www.adafruit.com/product/3190)

    | Pros                                                              | Cons                |
    | ----------------------------------------------------------------- | ------------------- |
    | Lower price                                             | Changing the current limit means swapping a resistor, not changing a reference voltage.      |
    | Current limit set by a resistor, so the motor is protected without firmware. | No current-sense output for the firmware to read |
    | Simple two-input interface and well documented by Adafruit. |

3. TB6612FNG Dual Motor Driver Carrier

    <img width="300" height="240" alt="image" src="https://github.com/user-attachments/assets/cc13847f-4e7c-4454-8a69-3a6c4c355763" />


    * $4.95/each
    * [Link to product](https://www.pololu.com/product/713)

    | Pros                                                              | Cons                |
    | ----------------------------------------------------------------- | ------------------- |
    | Lowest price                                            | No current sensing or regulation.      |
    | Two channels, so the second channel could be paralleled for 2 A continuous or kept as a spare. | Three control inputs per channel plus a shared STBY pin, it uses more GPIO than our pin map |
    | 3 A peak current and PWM frequencies up to 100 kHz. |

4. onsemi (Fairchild) FAN8100N low-voltage dual-channel DC motor driver, 12-DIPH-300 with heat-sink fin (**selected**)

    <img width="200" alt="FAN8100N 12-DIPH-300 package (from the FAN8100N datasheet)" src="../fan8100n_12diph.png" />

    * Already in hand (two parts), so $0 to the order
    * [Datasheet](https://datasheet.sic-components.com/FAN8100N%2CMTC.pdf)

    | Pros | Cons |
    | ---- | ---- |
    | Through-hole DIP with a heat-sink fin: fits the breadboard and the PCB directly, no breakout module needed. | Obsolete, so it cannot be reordered; the two parts in hand cover the breadboard and the PCB. |
    | 1.5 A peak output per channel, more than three times the 0.43 A stall current of the FIT0579 motor (and twice the 0.67 A of the original Pololu motor). | No current-sense output for the firmware. |
    | Two logic inputs per channel (forward / reverse), driven directly by the two PWM1 outputs (RC4, RC5). | Bipolar output stage drops about 0.15 V at 0.2 A and up to 0.55 V at 0.4 A, so the motor sees slightly less than 6 V. |
    | Built-in thermal shutdown with hysteresis and built-in clamp ("spark killing") diodes, so no external flyback diodes. | Supply limit is 9 V (10.5 V absolute), so it suits only low-voltage motors. |
    | Separate logic (VCC) and power (PVCC) supplies: 5 V logic, 6 V motor rail. | |

**Choice:** Option 4, onsemi FAN8100N.

**Rationale:** The first submission chose the DRV8874 carrier for a 12 V, 5 A-stall motor. When the design moved to the 6 V micro gearmotor (0.67 A stall), that much driver was no longer needed, and all three earlier options are breakout modules, which the class asks us not to order without approval. The FAN8100N is a bare through-hole IC that is already in hand (PR-17), it is rated above the motor stall current (PR-14), and its thermal shutdown and internal clamp diodes protect the board if the motor stalls (Regulation 6.7). Its forward / reverse inputs map to two PWM outputs, so speed and direction are set with two pins and no extra logic (PR-07, PR-15). It is a through-hole part that can be hand-soldered and replaced (PR-10); it is soldered directly, because its heat-sink fin leads do not fit a DIP socket. Only channel A is used; channel B inputs are tied to ground.

## DC Motor


1. 34:1 Metal Gearmotor 25Dx67L mm HP 12V with 48 CPR Encoder

    <img width="300" height="240" alt="image" src="https://github.com/user-attachments/assets/ffc5b4e5-fdd3-4698-b380-6c9480c22d9c" />

    * $56.95/each
    * [link to product](https://www.pololu.com/product/4844)

    | Pros                                      | Cons                                                             |
    | ----------------------------------------- | ---------------------------------------------------------------- |
    | 11 kg·cm stall torque at 300 rpm no-load speed gives the most torque margin | Most expensive option |
    | Built-in two-channel Hall-effect quadrature encoder | Stall current is 5.0 A, above the driver's continuous rating |
    | Datasheet and dimension drawing are available for the mechanical design | Adds mass to the arm; the weight is not listed on the page and must be checked |
    | 4 mm D-shaft output. | The encoder needs a 3.5 V to 20 V supply and its outputs swing from 0 V to Vcc|

2. Pololu 250:1 Micro Metal Gearmotor MP 6V

    <img width="300" height="240" alt="image" src="https://github.com/user-attachments/assets/ff4376af-aee2-475e-b04b-c97b52344fd0" />

    * $23.95/each
    * [link to product](https://www.pololu.com/product/2370)

    | Pros                                      | Cons                                                             |
    | ----------------------------------------- | ---------------------------------------------------------------- |
    | Very compact with metal gears, saves arm weight. | Stall torque is only 1.6 kg·cm, about one seventh of Option 1 |
    | Low stall current fits any of the three drivers. | Manufacturer warns that stalling can damage the motor or gearbox |
    | The extended motor shaft allows a magnetic encoder to be added later. | No encoder included |
    | Datasheet available |

3. Adafruit DC gearbox "TT" motor, 200 rpm, 3 to 6 VDC

    <img width="320" height="243" alt="image" src="https://github.com/user-attachments/assets/7608b7b7-4eaf-4c45-afb4-52e9af9ec26d" />

    * $2.95/each
    * [link to product](https://www.adafruit.com/product/3777)

    | Pros                                      | Cons                                                             |
    | ----------------------------------------- | ---------------------------------------------------------------- |
    | Lowest price | Stall torque is only 0.8 kg·cm at 6 V, too low for a loaded arm joint. |
    | Light with a 1:48 gearbox and 200 mm leads ending in 0.1" connectors. | Rated 3 V to 6 V, needs a separate lower-voltage rail. |
    | Low current (1.5 A stall at 6 V). | No encoder included; only a basic specification sheet, no full datasheet. |

4. DFRobot FIT0579 Micro Metal DC Geared Motor, 6 V, 50 rpm (298:1)

    <img width="260" height="260" alt="DFRobot FIT0579 micro metal DC geared motor" src="../FIT0579_gearmotor.jpg" />

    * $7.50/each (Mouser 426-FIT0579)
    * [link to product](https://www.mouser.com/ProductDetail/426-FIT0579)

    | Pros                                      | Cons                                                             |
    | ----------------------------------------- | ---------------------------------------------------------------- |
    | $7.50, under a third of the Pololu price, and sold by Mouser, an approved class vendor | No encoder included |
    | 2.2 kg·cm stall torque, more than the Pololu motor's 1.6 kg·cm, from a 298:1 metal gearbox | Slower: 50 rpm no-load at 6 V |
    | Low current: 24 mA no-load, 61 mA at the 250 g·cm rated load, 430 mA maximum at stall | Only a short specification table, no full datasheet with curves |
    | Same micro metal gearmotor size and 6 V rating, so it fits the existing 6 V rail and FAN8100N drive with no circuit change | Stalling for long periods can still damage the gearbox |

**Original choice (first submission and Rev C 2.2):** Option 2, Pololu 250:1 Micro Metal Gearmotor MP 6V.

**Final choice:** Option 4, DFRobot FIT0579, ordered from Mouser (3 pieces, $22.50).

**Rationale (budget and efficiency):** After the parts review with the professor, the motor was changed for two reasons.

* **Budget (PR-17):** Pololu is not a valid ordering site for this class, so the Pololu motor could not be bought. The FIT0579 is on Mouser for $7.50, which keeps the motor under the $10 unit-price target. Three motors cost $22.50 instead of $71.85, and the whole order can go on the single Mouser purchase request.
* **Efficiency (PR-13, PR-14):** At its rated load the FIT0579 draws only 61 mA from the 6 V rail (about 0.37 W), and its worst-case stall current is 430 mA, lower than the Pololu motor's 0.67 A. Less current means less heat in the LM317T regulator and the FAN8100N, and more margin on the 1.5 A ratings of both parts. Its higher gear ratio also gives more torque per amp (2.2 kg·cm at stall), which suits a slow arm joint.

The motor is the same size class and the same 6 V rating as the Pololu part, so the schematic, the FAN8100N drive circuit and the PWM firmware stay the same. The [Power Budget](../05-Power-Budget/Power-Budget.md) was calculated with the Pololu motor's 0.67 A stall current; the FIT0579's 430 mA is lower, so every rail keeps at least the margin shown there. Option 1 is still ruled out by its 5 A stall current, and the TT motor (Option 3) by its 0.8 kg·cm stall torque.

Motor specifications are from the Mouser product page and the DFRobot specification table: [Mouser 426-FIT0579](https://www.mouser.com/ProductDetail/426-FIT0579), [RobotShop specification listing](https://www.robotshop.com/products/dfrobot-micro-metal-dc-geared-motor-6v-50rpm-250gcm).

## Position Sensor


1. Bourns 6639S-1-103, 10 kΩ single-turn conductive plastic precision potentiometer

    <img width="200" height="200" alt="image" src="https://github.com/user-attachments/assets/e34d8ba1-1b92-40b1-bc82-2d9252d5a220" />

    * $24.77/each
    * [link to product](https://www.mouser.com/en/ProductDetail/Bourns/6639S-1-103/?qs=sGAEpiMZZMtygI3JAGOxU%2FcoYPJDRhcE)

    | Pros                                      | Cons                                                             |
    | ----------------------------------------- | ---------------------------------------------------------------- |
    | Single analog output goes straight to RA0, using one pin and no driver code. | Highest price of the three position sensors |
    | The reading is still valid after power loss, so no homing routine is needed. | Mechanical contact wear over time. |
    | Not affected by the magnetic field of the motor. | The wiper can be noisy, so the firmware should average several ADC samples. |
    | Used as a divider between 3.3 V and GND, the ±15% resistance tolerance does not matter because the reading is ratiometric. |

2. Bourns 3590S-2-103L, 10 kΩ 10-turn wirewound precision potentiometer

    <img width="200" height="200" alt="image" src="https://github.com/user-attachments/assets/ca09a138-dd53-4f1d-80ad-9da43b2df136" />


    * $17.78/each
    * [link to product](https://www.newark.com/bourns/3590s-2-103l/potentiometer-10kohm-5-linear/dp/62K3206)

    | Pros                                      | Cons                                                             |
    | ----------------------------------------- | ---------------------------------------------------------------- |
    | Lower price than Option 1 | a joint that moves less than one revolution would use only a small part of the range, which wastes ADC resolution unless it is geared up. |
    | ±0.25% independent linearity, the best of the three. | Wirewound elements change resistance in small steps rather than continuously. |
    | 2 W power rating and a −40 °C to +125 °C operating range.| Larger body and a gear or pulley train would be needed, adding mechanical complexity |

3. Adafruit AS5600 magnetic angle sensor (STEMMA QT)

    <img width="210" height="200" alt="image" src="https://github.com/user-attachments/assets/1b8bd053-27db-4658-8aad-f540fbf11456" />


    * $5.95/each
    * [link to product](https://www.adafruit.com/product/6357)

    | Pros                                      | Cons                                                             |
    | ----------------------------------------- | ---------------------------------------------------------------- |
    | Lowest cost | Needs a diametrically magnetized magnet centered on the shaft axis |
    | Contactless, so there is no wear | The motor's magnets and currents can disturb the magnetic reading |
    | 12-bit absolute angle (4096 steps per revolution) | Whether the analog OUT pin is available on this board must be confirmed |
    | Can be read over I2C or analog voltage. | More design work needed |

**Choice:** No position sensor in the current design (Rev B onward).

**Rationale:** After the first submission the team simplified the arm board, and the position sensor was removed so that the first prototype has fewer parts and less firmware. The arm moves the joint at a set PWM duty for a set time and then raises ARM_IN_POS on the ribbon cable. To keep the option open (PR-11), analog-capable pin RA0 (ANA0) and 3.3 V are brought out on expansion header J4, so Option 1 or Option 3 can be added later without changing the PCB.

## Motor Power Source


1. Mean Well GST60A12-P1J, 12 V 5 A desktop AC adapter

    <img width="300" height="208" alt="image" src="https://github.com/user-attachments/assets/06a5bf69-9a9f-4ab7-9c72-06d2f406a843" />


    * $19.40/each
    * [link to product](https://www.mouser.com/en/ProductDetail/MEAN-WELL/GST60A12-P1J?qs=odmYgEirbwzBCeXKJrW1mg%3D%3D)

    | Pros                                      | Cons                                                             |
    | ----------------------------------------- | ---------------------------------------------------------------- |
    | Regulated 12 V at 5 A with 120 mVp-p ripple, no extra voltage regulator is needed on the motor rail. | The AC inlet is IEC C14, so a power cord must be purchased separately |
    | Overload and over voltage protection. | At the motor's 5 A stall current the supply would be at 100% of its rating, no margin |
    | 2.1 × 5.5 mm barrel plug and 4,059 units in stock | Tethered to a wall outlet, not portable |
    | Full datasheet is available |

2. Adafruit 12 V 5 A switching power supply

    <img width="325" height="243" alt="image" src="https://github.com/user-attachments/assets/6c7829d7-de89-4691-91d4-b94ad93d739d" />


    * $24.95/each
    * [link to product](https://www.adafruit.com/product/352)

    | Pros                                      | Cons                                                             |
    | ----------------------------------------- | ---------------------------------------------------------------- |
    | 12 V at up to 5 A with a 2.1 mm barrel plug on about a 40 inch cable. | The page listed it as out of stock when checked |
    | UL approved and RoHS compliant | More expensive than Option 1 for the same rating |
    | Datasheet | No clear datasheet is provided on the product page |
    
3. Tenergy 12 V 2000 mAh NiMH battery pack (10S1P)

    <img width="330" height="330" alt="image" src="https://github.com/user-attachments/assets/91ac504f-592a-4118-9a8a-83eba4e4619c" />


    * $36.49/each
    * [link to product](https://power.tenergy.com/tenergy-nimh-12v-2000mah-battery-pack-w-bare-leads/)

    | Pros                                      | Cons                                                             |
    | ----------------------------------------- | ---------------------------------------------------------------- |
    | Portable, the arm can run without a wall outlet | Maximum continuous discharge is 2 A, below the motor's stall current |
    | 12 V nominal at 2000 mAh (24 Wh) | Voltage sags as the cells discharge and rises when fully charged |
    | Rechargeable | Highest price |
    | | No separate datasheet and a suitable charger must also be bought |

4. MEAN WELL GST25A09-P1J, 9 V 2.55 A desktop AC adapter (**selected**)

    <img width="260" alt="MEAN WELL GST25A adapter (from the GST25A datasheet)" src="../gst25a.png" />

    * $13.70/each
    * [link to product](https://www.mouser.com/ProductDetail/MEAN-WELL/GST25A09-P1J?qs=drgMNd%252BkGPP0sFLpGSh7oQ%3D%3D)

    | Pros | Cons |
    | ---- | ---- |
    | 9 V is just enough for the LM317T to make 6 V after the reverse-polarity diode (8.55 V available, about 8 V needed). | Needs a separate IEC C13 power cord (also on the BOM). |
    | 2.55 A rating, well above the 647 mA worst-case input current. | Low stock at Mouser (37 when checked), so it should be ordered early. |
    | Lower voltage than a 12 V supply, so VR1 dissipates about 2.4 W instead of about 5 W. | Tethered to a wall outlet, not portable. |
    | Short-circuit, overload and over-voltage protection; full datasheet; 2.1 × 5.5 mm plug. | |

**Choice:** Option 4, MEAN WELL GST25A09-P1J.

**Rationale:** The first submission chose a 12 V 5 A adapter for the 12 V motor. With the 6 V motor, the [Power Budget](../05-Power-Budget/Power-Budget.md) shows a worst-case input current of about 647 mA with the FIT0579 motor, so 5 A is not needed, and a lower input voltage keeps the 6 V linear regulator cool: (8.55 V − 6 V) × 0.63 A ≈ 1.6 W at 9 V, compared with about 3.5 W from 12 V. The 9 V supply still leaves enough headroom for the LM317T dropout. It is a regulated, protected, low-voltage desktop supply (Regulation 6.1), it costs less than the 12 V options (PR-17), and the battery pack was rejected because it cannot deliver stall current and needs a charger.

## Motor Voltage Regulator (6 V rail, VR1)

The board needs a 6 V motor rail and a 5 V logic rail from the 9 V input. The 3.3 V logic rail is made by the MIC5353 regulator on the Curiosity Nano, which runs from USB. This section covers the 6 V rail; the next section covers the 5 V rail.

1. STMicroelectronics L7806CV, fixed 6 V regulator, TO-220

    | Pros | Cons |
    | ---- | ---- |
    | Fixed 6 V output, no external resistors. | L7806CV, L7806ABV and MC7806 are listed as obsolete or not orderable at Mouser, and ordering obsolete parts is a listed common mistake. |
    | Same TO-220 package and pinout family as the L7805CV, with current limit and thermal shutdown. | Needs about 2 V of headroom, the same as the LM317T. |

2. Texas Instruments LM1084IT-ADJ, 5 A adjustable low-dropout regulator, TO-220

    * About $2.37/each
    * [link to product](https://www.mouser.com/c/?q=LM1084IT-ADJ%2FNOPB)

    | Pros | Cons |
    | ---- | ---- |
    | Low dropout (1.5 V maximum at full load, less at the motor's current), so more headroom from the 8.55 V after the diode. | 5 A rating is far more than the 0.43 A stall current; it costs about three times as much as the LM317T. |
    | Same ADJ / OUT / IN pin order as the LM317T, and the same two-resistor output setting. | Needs a larger output capacitor (10 µF tantalum) to stay stable. |
    | Current limit and thermal shutdown. | Still a linear regulator: it wastes the same (V<sub>in</sub> − 6 V) × I as heat. |

3. Texas Instruments LM2596T-ADJ, 3 A adjustable buck (switching) regulator, TO-220-5

    * About $5.29/each
    * [link to product](https://www.mouser.com/c/?q=LM2596T-ADJ%2FNOPB)

    | Pros | Cons |
    | ---- | ---- |
    | Switching regulator: much less heat than a linear regulator, so no heat sink would be needed. | Needs an external 33 µH inductor, a Schottky catch diode and larger capacitors, so more parts and board area. |
    | Through-hole TO-220-5 package; 4.5 V to 40 V input. | 150 kHz switching noise must be kept away from the PIC's analog input (SPEED_SET), which needs careful layout. |
    | 3 A output, current limit and thermal shutdown. | Most expensive of the four options and harder for students to follow. |

4. STMicroelectronics LM317T, adjustable regulator, TO-220 (**selected**)

    <img width="150" alt="TO-220 package (from the LM317 datasheet)" src="../lm317_to220.png" />

    * $0.76/each, [link to product](https://www.mouser.com/ProductDetail/STMicroelectronics/LM317T?qs=swDD%2BF%2Bps7c8uLyY%2B3mJJw%3D%3D)

    | Pros | Cons |
    | ---- | ---- |
    | In stock and cheap; 1.5 A output, current limit, thermal shutdown. | Needs two resistors: R11 = 240 Ω and R12 = 910 Ω give Vout = 1.25 V × (1 + 910 / 240) = 6.0 V. |
    | Output can be trimmed if the motor needs a different voltage. | Needs about 2 V of headroom and a heat sink at full load (2.4 W). |
    | Simple: only two resistors and two capacitors. | Linear regulator, so the voltage difference is lost as heat. |

**Choice:** Option 4, LM317T.

**Rationale:** A fixed 6 V regulator would be simplest, but none was orderable, so the LM317T is set to 6.0 V with two 1 % resistors. It is cheap and in stock (PR-17), its current limit and thermal shutdown protect the board at motor stall (PR-14, Regulation 6.7), and it needs only four extra parts. The LM1084 gives more headroom but costs three times as much for current the motor never draws. The LM2596 buck regulator would run cooler, but it adds an inductor, a diode and switching noise next to the analog SPEED_SET input; it is kept as an idea for [Hardware V2.0](../08-Hardware-V2/Hardware-V2.md). The power budget sets the heat sink for VR1.

## Logic Voltage Regulator (5 V rail, VR2)

The 5 V rail supplies only the FAN8100N logic input (VCC) and the power LED, about 14 mA in total.

1. Texas Instruments LM2940CT-5.0, 1 A low-dropout 5 V regulator, TO-220

    * About $1.94/each
    * [link to product](https://www.mouser.com/c/?q=LM2940CT-5.0%2FNOPB)

    | Pros | Cons |
    | ---- | ---- |
    | Low dropout (about 0.5 V), so it would keep working even if the input dropped well below 9 V. | About three times the price of the L7805CV. |
    | Reverse-battery and overvoltage protection built in. | Needs a 22 µF output capacitor with a limited ESR range to stay stable. |
    | Current limit and thermal shutdown. | 1 A rating is much more than the 14 mA load. |

2. Microchip MCP1702-5002E/TO, 250 mA low-dropout 5 V regulator, TO-92

    * About $0.52/each
    * [link to product](https://www.mouser.com/c/?q=MCP1702-5002E%2FTO)

    | Pros | Cons |
    | ---- | ---- |
    | Very low quiescent current (2 µA) and low dropout. | Maximum input is 13.2 V, so a wrong 15 V or higher adapter would destroy it. |
    | Small TO-92 package; stable with 1 µF ceramic capacitors. | TO-92 package can dissipate only a little heat, which limits extra 5 V loads. |
    | Cheap and made by Microchip, like the PIC. | 250 mA limit leaves less room for future 5 V loads. |

3. STMicroelectronics L78L05ACZ, 100 mA 5 V regulator, TO-92

    * About $0.23/each
    * [link to product](https://www.mouser.com/c/?q=L78L05ACZ)

    | Pros | Cons |
    | ---- | ---- |
    | Cheapest option; same 78xx family as the L7805CV, so the circuit is identical. | 100 mA limit leaves little room for 5 V loads added later. |
    | Up to 30 V input, current limit and thermal shutdown. | Needs about 1.7 V to 2 V of headroom, like the L7805CV. |
    | Small TO-92 package. | Higher quiescent current (about 6 mA) than the MCP1702. |

4. STMicroelectronics L7805CV, fixed 5 V regulator, TO-220 (**selected**)

    <img width="130" alt="TO-220 package (from the L78 datasheet)" src="../l7805_to220.png" />

    * $0.60/each, [link to product](https://www.mouser.com/ProductDetail/STMicroelectronics/L7805CV?qs=9NrABl3fj%2FqplZAHiYUxWg%3D%3D)

    | Pros | Cons |
    | ---- | ---- |
    | Fixed 5 V, 1.5 A, current limit and thermal shutdown; only 0.33 µF in and 0.1 µF out. | Linear regulator wastes power as heat, which is negligible at about 14 mA (0.08 W). |
    | Up to 35 V input, so it survives a wrong adapter. | Larger than the TO-92 options. |
    | Same TO-220 package as VR1, and plenty of current for 5 V loads added later. | |

**Choice:** Option 4, L7805CV.

**Rationale:** The 5 V load is small, so any of the four would work. The L7805CV was chosen because it is cheap and in stock (PR-17), it has built-in current limiting and thermal shutdown (PR-14, Regulation 6.7), its 35 V input rating survives a wrong adapter, and its 1.5 A rating leaves room for 5 V parts added later (PR-11). Keeping the motor rail and the logic rail on separate regulators stops motor current spikes from disturbing the FAN8100N logic supply. The power budget confirms that VR2 needs no heat sink.

## Input Fuse (F1)

The fuse protects the board and the adapter if a short or a stalled motor draws too much current. The [Power Budget](../05-Power-Budget/Power-Budget.md) gives a worst-case input current of about 647 mA.

1. Littelfuse RXEF110, resettable PTC fuse, 1.1 A hold / 2.2 A trip, radial

    * $0.49/each
    * [link to product](https://www.mouser.com/c/?q=RXEF110)

    | Pros | Cons |
    | ---- | ---- |
    | Resets itself after the fault is removed, so nothing has to be replaced. | Trips slowly (seconds, not milliseconds) at moderate overloads. |
    | Cheap and solders straight into the board, no holder needed. | About 0.15 Ω resistance, which drops about 0.1 V at full load and reduces the LM317T headroom. |
    | 72 V rating, far above 9 V. | Its hold current changes with temperature, and it still passes a small current after it trips. |

2. Littelfuse 37211000411, TR5 1 A time-lag fuse, radial

    * About $1.01/each
    * [link to product](https://www.mouser.com/c/?q=37211000411)

    | Pros | Cons |
    | ---- | ---- |
    | Small radial body that solders straight into the board, no clips needed. | Replacing a blown fuse means desoldering it. |
    | Time-lag, so it ignores the short current surge at power-up and motor start. | More expensive than a glass 5 × 20 mm fuse. |
    | 1 A, 250 V rating with a full datasheet. | |

3. Littelfuse 0235001.MXP, 1 A fast-acting 5 × 20 mm glass fuse

    * About $0.20/each
    * [link to product](https://www.mouser.com/c/?q=0235001.MXP)

    | Pros | Cons |
    | ---- | ---- |
    | Cheapest; fits the same 5 × 20 mm clips as the selected fuse. | Fast-acting, so it can blow on the surge that charges the input capacitors or starts the motor. |
    | Opens quickly on a hard short. | Glass body can break if handled roughly. |
    | Easy to swap without soldering. | |

4. Littelfuse 0218001.MXP, 1 A slow-blow (time-lag) 5 × 20 mm glass fuse, in Keystone 3517 clips (**selected**)

    * Listed without cost in the [BOM](../03-BOM/BOM.md); clips $0.33/each
    * [link to product](https://www.mouser.com/en/ProductDetail/Littelfuse/0218001.MXP?qs=RpX4E3T4PRboybtLF01bxg%3D%3D)

    | Pros | Cons |
    | ---- | ---- |
    | Time-lag, so power-up and motor-start surges do not blow it. | The two clips take more board space than a radial fuse. |
    | Can be replaced in seconds without soldering, which suits a teaching board. | Glass body can break if handled roughly. |
    | 1 A rating is above the 647 mA worst case but well below the 2.55 A adapter limit. | Must be replaced after it blows. |

**Choice:** Option 4, 0218001.MXP slow-blow fuse in clips.

**Rationale:** A slow-blow fuse rated 1 A stays intact during normal surges but opens on a sustained fault, well before the adapter's 2.55 A limit (PR-12, PR-14). Using clips means a student can replace a blown fuse without a soldering iron (PR-10). The resettable PTC was not chosen because it trips slowly and its resistance takes away some of the LM317T's headroom; the fast-acting fuse could blow on start-up surges.

## Reverse-Polarity Protection (D1)

The diode in series with the 9 V input blocks current if an adapter with the wrong polarity is plugged in. Every volt it drops is taken from the LM317T's headroom: the LM317T needs about 8 V in to make 6 V.

1. onsemi 1N4001G, 1 A 50 V standard rectifier diode, DO-41

    * About $0.08/each
    * [link to product](https://www.mouser.com/c/?q=1N4001G)

    | Pros | Cons |
    | ---- | ---- |
    | Cheapest and stocked in the lab. | Forward drop of about 0.9 V to 1.1 V leaves only about 8 V, with almost no headroom for the LM317T. |
    | Same DO-41 package as the 1N5819. | Wastes about 0.6 W at full load. |
    | 50 V reverse rating. | |

2. onsemi 1N5822RLG, 3 A 40 V Schottky diode, DO-201AD

    * About $0.45/each
    * [link to product](https://www.mouser.com/c/?q=1N5822RLG)

    | Pros | Cons |
    | ---- | ---- |
    | Lower forward drop than the 1N5819 at the same current because of its larger die. | Larger DO-201AD body with thick leads, which need bigger holes and pads. |
    | 3 A rating gives a large margin. | More current rating than the board needs. |
    | 40 V reverse rating. | |

3. Infineon IRF9Z34NPBF, P-channel MOSFET used as an "ideal diode", TO-220

    * About $2.59/each
    * [link to product](https://www.mouser.com/c/?q=IRF9Z34NPBF)

    | Pros | Cons |
    | ---- | ---- |
    | About 0.1 Ω on-resistance, so it drops only about 0.07 V at full load and gives the LM317T the most headroom. | Most expensive, and the largest package. |
    | Almost no heat. | Needs a gate resistor (and a Zener for higher input voltages), so more parts. |
    | 55 V rating. | The circuit is less obvious to students than a single diode. |

4. onsemi 1N5819RLG, 1 A 40 V Schottky diode, DO-41 (**selected**)

    * $0.55/each
    * [link to product](https://www.mouser.com/en/ProductDetail/onsemi/1N5819RLG?qs=y2kkmE52mdN7fhfvNgYV6A%3D%3D)

    | Pros | Cons |
    | ---- | ---- |
    | Schottky drop of about 0.45 V at the board's current leaves 8.55 V, enough for the LM317T. | 1 A rating has less margin than the 1N5822 (still above the 647 mA worst case). |
    | Small DO-41 package; one part, no extra circuit. | Drops more voltage than the MOSFET option. |
    | Cheap and in stock. | |

**Choice:** Option 4, 1N5819.

**Rationale:** The 1N5819 is the simplest part that leaves enough headroom for the LM317T to make 6 V from a 9 V adapter (PR-14). The 1N4001 drops too much voltage, the 1N5822 is larger than needed, and the P-MOSFET adds parts and cost; the P-MOSFET is listed as an improvement in [Hardware V2.0](../08-Hardware-V2/Hardware-V2.md).

## Microcontroller and MCC Configuration

The team uses the **Microchip PIC18F57Q43 Curiosity Nano** (DM164150) on every board. This was a team decision made at the start of the project so that all three boards share one toolchain and one set of code, so other microcontrollers are not compared here. It is powered and programmed over USB, runs at 3.3 V, and plugs into female headers so it can be removed (PR-10). The table below is the MCC configuration for this board: every peripheral and pin the Arm Motion Control firmware uses.

| Function | MCC module | Pin | Direction | Settings |
|---|---|---|---|---|
| System clock | Clock Control | — | — | HFINTOSC, 64 MHz, divider 1 |
| Configuration bits | Configuration Bits | — | — | External oscillator off; reset oscillator HFINTOSC 64 MHz; WDT disabled; low-voltage programming enabled (needed by the Nano's debugger); brown-out reset enabled |
| Motor forward PWM (MOT_FWD → FAN8100N FORWARDA) | PWM1_16BIT, output 1 (PWM1OUT1), routed with PPS | RC4 | Output | FOSC clock, no prescale, left-aligned, 1 kHz; duty cycle sets speed, 0 % at start-up; R8 100 kΩ pull-down holds the input low during reset |
| Motor reverse PWM (MOT_REV → FAN8100N REVERSEA) | PWM1_16BIT, output 2 (PWM1OUT2), routed with PPS | RC5 | Output | Only one of RC4 / RC5 is active at a time; R9 100 kΩ pull-down |
| SPEED_SET (team-link pin 6) | ADCC | RA1 (ANA1) | Analog input | Basic mode, 12-bit right-aligned, VDD / VSS reference, ADCRC clock (TAD = 1.67 µs), acquisition count 10 (16.7 µs); 1 kΩ / 0.1 µF RC filter on the board |
| SAFE_OK (team-link pin 1) | Pin Manager (GPIO) | RD0 | Digital input | External 10 kΩ pull-down, weak pull-up off |
| RUN_REQ (team-link pin 2) | Pin Manager (GPIO) | RD1 | Digital input | External 10 kΩ pull-down, weak pull-up off |
| GRIP_CMD (team-link pin 3) | Pin Manager (GPIO) | RD2 | Digital output | 330 Ω series resistor, starts low |
| OBJ_HELD (team-link pin 4) | Pin Manager (GPIO) | RD3 | Digital input | External 10 kΩ pull-down, weak pull-up off |
| ARM_IN_POS (team-link pin 5) | Pin Manager (GPIO) | RD4 | Digital output | 330 Ω series resistor, starts low |
| Debug LED DS2 | Pin Manager (GPIO) | RE0 | Digital output | 330 Ω to the LED, about 3.6 mA |
| Debug button SW1 | Pin Manager (GPIO) | RE1 | Digital input | Weak pull-up on (WPUE1 = 1), pressed = 0, debounced in firmware |
| Expansion header J4 | — | RA0, RA2, RB2, RB3 | Not used yet | Left as inputs; RA0 / RA2 are analog-capable for a future sensor |
| Debug serial port (to the PC through the Nano's debugger) | UART1 | RF0 (TX1), RF1 (RX1) | Output / input | 115200 baud, 8 data bits, no parity, 1 stop bit; RF0 / RF1 are wired to the debugger's virtual COM port on the Nano |
| Team-link pin 7 (GRIP_FORCE) | — | — | Not connected | Not used on this board |

**Why RC4 / RC5 for the motor PWM:** on the PIC18F57Q43 the PPS can route the 16-bit PWM1 outputs only to PORTC and PORTF (checked in the MCC Pin Grid; CCP1 / CCP2 cannot reach PORTB either). RC4 and RC5 were chosen because RC0 / RC1 are reserved for the Nano's optional 32 kHz crystal, RF0 / RF1 carry the debugger's virtual serial port and RF3 drives the Nano's on-board LED. The schematic was changed to match in revision 2.2.

The three team-link inputs read 0 when a wire is unplugged, which the firmware treats as "stop", and both motor PWM outputs start at 0 % on reset, so the motor cannot move until SAFE_OK and RUN_REQ are high (PR-12).

**Final firmware (1.3):**

* UART1 is still configured in MCC, but the final firmware does not use it. All debugging is done with SW1 and DS2, so the board can be tested without a PC terminal.
* TMR0 is not an MCC module. The firmware sets it up directly as a free-running 1 ms time base.
* Details are on the [Microcontroller Code](../07-Microcontroller-Code/Microcontroller-Code.md) page.

### MCC Screenshots

The screenshots below are from the MPLAB X project for this board (MCC Melody). They show every module and pin listed in the table above. The generated code matches them: `pins.c` sets RC4 / RC5 → PWM1 outputs and RF0 → UART1 TX1 through PPS, makes RA1 the only analog input in use, and enables the weak pull-up only on RE1.

![MCC Application Builder](MCC_00_Application_Builder.png)
**Figure 1:** MCC Application Builder. The project uses PWM1_16BIT, ADC (ADCC) and UART1, plus the Clock Control, Configuration Bits, Interrupt Manager and Pins system modules.

![MCC Pin Grid View](MCC_01_Pin_Grid.png)
**Figure 2:** Pin Grid View. Locked pins: PWM1OUT1 → RC4, PWM1OUT2 → RC5, ADC ANx → RA1, UART1 TX1 → RF0 and RX1 → RF1, MCLR on RE3. The GPIO pins RD0–RD4, RE0 and RE1 are set in the Pins module.

![MCC Pins table](MCC_02_Pins.png)
**Figure 2b:** Pins table. Custom names for every pin; RA1 (SPEED_SET) is analog, all digital pins have Analog off; weak pull-up only on RE1 (BTN_DBG); no output starts high; UART1 TX1 on RF0 and RX1 on RF1.

![MCC Clock Control](MCC_03_Clock.png)
**Figure 3:** Clock Control. HFINTOSC at 64 MHz with a divider of 1.

![MCC Configuration Bits, CONFIG1 to CONFIG3](MCC_04a_Config_Bits.png)
**Figure 4:** Configuration Bits, CONFIG1 to CONFIG3. External oscillator off, reset oscillator HFINTOSC 64 MHz, brown-out reset enabled.

![MCC Configuration Bits, CONFIG3 to CONFIG6](MCC_04b_Config_Bits.png)
**Figure 5:** Configuration Bits, CONFIG3 to CONFIG6. Low-voltage programming enabled and the watchdog timer disabled.

![MCC PWM1_16BIT](MCC_05_PWM.png)
**Figure 6:** PWM1_16BIT. FOSC clock with no prescaler, left-aligned mode at 1 kHz; both outputs start at 0 % duty cycle.

![MCC ADCC hardware settings](MCC_06a_ADCC.png)
**Figure 7:** ADCC hardware settings. Positive input ANA1 (SPEED_SET), right-aligned result, VDD / VSS references, basic mode.

![MCC ADCC clock settings](MCC_06b_ADCC_Clock.png)
**Figure 8:** ADCC clock settings. ADCRC clock (600 kHz, TAD = 1.667 µs), acquisition count 10.

![MCC UART1](MCC_07_UART.png)
**Figure 9:** UART1. 115200 baud, 8N1, no flow control, for debug messages over the Nano's virtual COM port.

**Project files:** the MPLAB X project with the generated MCC code is available as a [*Zip download*](Arm_Control_MPLABX.zip), and the MCC configuration file on its own as [*Arm_Control.mc3*](Arm_Control.mc3).
