# PCB Architecture

## PCB Top Level
The source PCB schematics for the S.U.R.F.E.R. project are located [here](https://github.com/surfer-rfid/PCB).

<img src ="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/PCB_Architecture/Reader_Top_Level_Schematics_020221.png" alt="S.U.R.F.E.R. PCB Top Level Conceptual" width=75%>

Conceptually, the top level of the reader PCB can be depicted as above. We will use the number/color scheme in the above figure to relate the functional areas of the PCB design to specific schematics.

- Section 1: Power Management Unit
  - This section takes power from a battery or 5V USB Micro-B Connector and generates a series of voltage rails used to power other circuits on the PCB.
- Section 2: MCU and BTLE (Microcontroller Unit and Bluetooth Low Energy)
  - This section is centered around the MCU/BTLE combo ASIC used as the main "intelligence" on the board.
  - In addition, this functional area contains the BTLE antenna, some switches, buffer opamps, and other miscellaneous circuits.
- Section 3: FPGA
  - This section is centered around the FPGA which conducts high-speed digital baseband operations.
  - This section consists of the FPGA, programming headers, decoupling capacitors, and a programming multiplexer.
- Section 4: SDR
  - This section contains the SX1257 flexible radio IC that is needed to make a software-defined radio.
  - This section also contains oscillators, crystals, decoupling components, and other circuits.
- Section 5: Power Amplifier
  - This section centers around the 1W power amplifier (PA) required to maximize the reader range.
  - It also contains an enable switch to the PA and an output power detector.
- Section 6: Tunable Microwave Network (TMN)
  - This section contains the TMN, which is the centerpiece of the transmit leakage cancellation system.
  - The TMN is comprised of 4 digitally tunable capacitors (DTC) plus other passive circuit elements which provide impedance transformations.
- Section 7: Antenna Access
  - This section contains the directional coupler used as a circulator and the antenna diversity switches.
  - It also contains the receive (RX) filter, attenuator, and antenna SMA connectors.

---

## Actual PCB

<img src ="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/PCB_Architecture/PCBTopLevelNoNames020121.png" alt="S.U.R.F.E.R. PCB Top Level">

The actual PCB without annotation appears as above.

<img src ="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/PCB_Architecture/PCBTopLevelSchemNames020121.png" alt="S.U.R.F.E.R. PCB Top Level Annotated">

The PCB with the same seven areas highlighted as in the conceptual diagram at the top of this page is shown above.
For the most part, these areas correspond to specific schematics in the schematic hierarchy.
Subschematics are represented in the annotated picture above with lighter colors and an "a" or "b" after the number.

The complete bundle of schematics is included as a *.pdf file below.

---

## Schematics

[<img align="right" src ="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/PCB_Editing/Schematics_Top_Level_Front_Page_020221.png" alt="S.U.R.F.E.R. PCB Schematics Front Page" width=40%>](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/pdfs/SURFERKicadSchematics040824.pdf)

A *.pdf file containing all of the schematics to the S.U.R.F.E.R. PCB is linked to from the picture on the right.

- Sch.  1/17: RFIDr_Open_Top.sch: **Corresponds to Entire PCB**
- Sch.  2/17: RFIDr_Open_DigBB.sch: **Corresponds to Areas 2 and 3**
- Sch.  3/17: RFIDr_Open_MCU.sch: **Corresponds to Area 2**
- Sch.  4/17: RFIDr_Open_BTLE_ANT.sch: **Corresponds to Area 2a**
- Sch.  5/17: RFIDr_Open_PA_BIAS_CTRL.sch: **Corresponds to Area 2b**
- Sch.  6/17: RFIDr_Open_FPGA.sch: **Corresponds to Area 3**
- Sch.  7/17: RFIDr_Open_FPGA_CORE.sch: **Corresponds to just the FPGA**
- Sch.  8/17: RFIDr_Open_JTAG_MUX.sch: **Corresponds to Area 3a**
- Sch.  9/17: RFIDr_Open_PMU.sch: **Corresponds to Area 1**
- Sch. 10/17: RFIDr_Open_LDOs_QPUMP.sch: **Corresponds to Area 1b**
- Sch. 11/17: RFIDr_Open_PMU_Core.sch: **Corresponds to Area 1a**
- Sch. 12/17: RFIDr_Open_Radio: **Corresponds to Areas 4,5,6, and 7**
- Sch. 13/17: RFIDr_Open_ReflNW: **Corresponds to Area 6**
- Sch. 14/17: RF_VIAS: **Corresponds to RF stitching/shielding vias**
- Sch. 15/17: RFIDr_Open_TRX: **Corresponds to Area 4**
- Sch. 16/17: RFIDr_Open_PA: **Corresponds to Area 5**
- Sch. 17/17: RFIDr_Open_ANT_ACCESS: **Corresponds to Area 7**

<br clear="right"/>

---
