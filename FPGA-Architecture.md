# FPGA Architecture

This page will document the high-level architecture of the FPGA and relate it to the Verilog codebase hierarchy.
Since the source codebase appears as just a flat list of filenames, some documentation on its structure is required to facilitate understanding.
In the coming weeks (as of 2/3/2021), documentation on the Verilog sub-blocks will also be added.

## FPGA Top Level Architecture

<img src ="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/FPGA_Architecture/FPGATopLevel020221.png" alt="S.U.R.F.E.R. FPGA Image Top Level">

A conceptual view of the FPGA image is shown above. The top level of the design is denoted (1), which corresponds to the top level Verilog file. The interface to the Semtech SX1257 flexible radio IC (we call it "SDR" in the figure above) is on the left, while the SPI interfaces to the radio (SDR IC and digitally tunable capacitor (DTC) set) and MCU are shown at the top and bottom of the right, respectively. Radio receive signal flow is from left to right, while radio transmit signal flow  is from right to left.

### Receive (RX) Circuitry Overview

- Block (2): CIC (Cascaded Integrator-Comb Filter) plus decimation-by-8. 
  - Performs a low-resource count initial filtering and decimation of the incoming 1-b bitstream.
- Block (3): IIR Very Low-Pass Filter plus decimation-by-8.



---

## FPGA Verilog Codebase Hierarchy

<img align="right" src ="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/FPGA_Architecture/FPGAHierarchyVertical020221.png" alt="S.U.R.F.E.R. FPGA Verilog Codebase Hierarchy" width=50%> 

<br clear="right"/>

---