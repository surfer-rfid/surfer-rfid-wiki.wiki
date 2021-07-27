# Firmware Architecture

## Top Level Firmware Architecture

The MCU firmware for the S.U.R.F.E.R. project is located [here](https://github.com/surfer-rfid/MCU-Firmware).

<img src ="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/Firmware_Architecture/FirmwareCombined020121.png" alt="S.U.R.F.E.R. Firmware Top Level">

The architecture of the firmware whose image resides on the MCU can be conceptualized as in the above diagram.
The heart of the firmware is a state machine function "run_rfidr_state_machine()" which executes a set of 
high-level UHF RFID operations in response to a prompt from the BTLE Central (the iDevice), as depicted in the
center of the diagram above. The main.c file, depicted on the left of the diagram above, initializes several 
aspects of the MCU, including the Bluetooth Low Energy communications stack, and then goes to sleep until a 
prompt from the BTLE central. Several function libraries, depicted on the right of the diagram above, exist 
to implement drivers of varying abstraction. The function libraries are built on the Nordic Semiconductor SDK
v8.0, the necessary components of which are kept in the /components directory of the firmware repository.

---

## Operation of Firmware

<img align="right" src ="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/Firmware_Architecture/ReaderInventoryOperation020321.png" alt="S.U.R.F.E.R. Firmware Operation" width=40%>

How the firmware interacts with the complete S.U.R.F.E.R. system can be depicted as in the diagram to the right.
This figure appears in our 2018 paper "A Low-Cost Software-Defined UHF RFID Reader with Active Transmit Leakage
Cancellation" with the following description: "For a given operation, the MCU loads the Radio SRAM (in the FPGA)
with the packet information required for transmit operations. Once this is done, the MCU kicks off one of several 
RFID EPC Gen 2 operations by selecting the appropriate operation then by sending the "RADIO GO" command via SPI
write to the FPGA. After a transaction is complete, the MCU may read out its results from the Radio SRAM via SPI.
An example inventory operation depicting protocol signaling throughout the software/hardware stack is shown in
[the figure to the right]. In this implementation, EPC information is pulled from the reader to the smartphone at
every successful tag PC+EPC extraction in the inventory. Due to the long delay involved with the Bluetooth transfer,
the Radio FSM must issue a dummy Query Rep in order to flip the tag's inventory flag prior to handing off control 
back to the MCU.

<br clear="right"/>

---