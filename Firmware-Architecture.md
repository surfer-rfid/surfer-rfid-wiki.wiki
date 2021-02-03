# Firmware Architecture

## Top Level Firmware Architecture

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

<img align="right" src ="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/Firmware_Architecture/ReaderInventoryOperation020321.png" alt="S.U.R.F.E.R. Firmware Operation" width=60%>

How the firmware interacts with the complete S.U.R.F.E.R. system can be depicted as in the diagram above.

<br clear="right"/>

---