# FPGA SPI and Register Map

## FPGA SPI Operation
![SPI General Operation](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/FPGA_SPI_And_Register_Map/SPI_Diagram_091721.png)

The FPGA access for the S.U.R.F.E.R. FPGA is very similar to other SPI interfaces.
However, there are a few quirks that were introduced to reduce FPGA resource consumption.
 * In addition to **W/R**, Address [**A**], and Data [**D**] bits, there are Memory Type [**T**] bits (explained below) at the beginning of the SPI transfer.
 * Writing is not permitted during memory reads. Memory reads follow writes almost immediately.
 * The final bit sent over from MCU to FPGA is "0". That is because this interval is needed to prepare for data transfer from FPGA to MCU.

## Addressing the Different Memories over FPGA SPI Link
![SPI Memory Access](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/FPGA_SPI_And_Register_Map/SPI_Memories_091721.png)

Addressing the different memories over the FPGA SPI Link is done with a modified one-hot scheme in which memories with larger address spaces are identified with higher-positioned one-hot values so as to be able to accommodate their addresses in the 3 bytes available for data transfer from the MCU to the FPGA. The memory spaces are:

 * (1): **Waveform Memory**: This feature is currently disabled but when active it permits the MCU to access about 1ms of raw I/Q data capture from the SX1257. This feature was intended to use the fairly large amount of available SRAM on the 10M02 FPGA to capture raw waveforms for advanced tag localization techniques. Therefore, it has the largest address space of all of the memories on the S.U.R.F.E.R. FPGA.
 * (01): **Radio Memory**: This memory is partitioned into TX and RX spaces. Setting bit A[9]=1 selects the RX RAM. Setting bit A[9]=0 selects the TX RAM.
 * (001): **TX Cancel Memory**: This feature is currently removed, but when active it permits measured data from the tunable microwave network to guide the TX cancellation algorithm.
 * (0001): **User Memory**: Used to effect various actions, change settings, and to access the SPI bridge to the SX1257 I/Q transceiver ASIC.

## FPGA SPI Quirks
<img align="right" src ="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/FPGA_SPI_And_Register_Map/SPI_RXTX_Handover_091721.png" alt="FPGA SPI RX to TX Transition" width=50%>

<br clear="right"/>

## FPGA SPI Radio Memory Map

## FPGA SPI User Memory Register Map

## Accessing SX1257 I/Q Transceiver ASIC over FPGA SPI


