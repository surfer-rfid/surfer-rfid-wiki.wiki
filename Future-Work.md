# Future Work

This page describes future work that we would like to do on the S.U.R.F.E.R. project.
It's unclear whether any of this will get done, but we do have it in mind!

## Post Verilog Testbenches

Testbenches exist for all of the Verilog code, but they are sorely out of date.
These will get posted one way or another at some point.

## Post Matlab/Octave System Design Files and Diagnostic Utilities

Top-level system modeling for the S.U.R.F.E.R. exists in Matlab/Octave along with some diagnostic utilities.
These need to be cleaned up and released at some point soon.

## Bluetooth LE 5

Currently the NRF51822 combo MCU/BLTE radio on the S.U.R.F.E.R. uses Bluetooth LE 4.0.
The packet rate on Bluetooth LE 4.0 is quite slow, especially when connecting to Apple devices.
At an interval of 30ms and (currently) requiring 2 indications per packet, the maximum 
theoretical tag read rate is about 16 tags a second. In reality, we observe about 2-3 tags 
a second although we really haven't tried to debug this and speed it up. Bluetooth LE 5.1
and newer Apple devices can transfer data up to 50kB/s. At 12B per EPC and perhaps another
12B of other information, this means that a BTLE 5.1 link should let us read on the order
of 2000 EPC Gen 2 tags/second, a figure that will most assuredly not be reached due to 
other limitations in the system.

## Nice onboard serial interface

Currently the read rate of the system over BTLE 4.0 is not sufficient for some of our
academic collaborators. In response, they have modified the firmware to run a UART link
through the GPIO that lead to the 4 blue buttons on the reader. In a subsequent revision
of the S.U.R.F.E.R., these buttons will probably be removed and the GPIO attaching to them
will probably be sent to a header.

## Cost down/Size down

- Currently we aren't using all of the lowest-cost package variants of our chips.
In a future iteration, we would like to move to WLCSP chips wherever possible,
but especially in the case of the FPGA.

- We can scrub the list of passive components to ensure that we are using the 
cheapest ones possible. We can even potentially.

- The PA layout was lifted straight from the SKY65111 application note.
With some effort and EM simulation, it's likely the footprint of this circuit
can be reduced.

- Components on both sides of the PCB. This may require a 6- or 8- layer PCB
but the cost may be a wash if we can halve the overall area of the board surface.

- Use a single-chip LDO solution. Currently we have a number of cheap, small LDOs
producing lower-voltage supplies. Finding a low-cost ASIC with all of these LDOs
integrated can also save area.

## New RF Transceiver ASIC

There are some other chips that have come on the market since the S.U.R.F.E.R. project was
initiated which may merit consideration in a revised design.

- SX1250: This component permits TX drive of RX LO and is cheaper than the SX1257.
TX drive of RX LO is an advantageous feature for UHF RFID since it permits cancellation
of TX phase noise leakage. It also sports a high maximum TX output power of +22dBm (1/6th W) 
which may be useful for some RFID applications even if a PA is not used (e.g. when a high 
gain antenna is available). While the data sheet and "User Guide to the LoRa Corecell Gateway 
V1.0" suggest that this part is a half-duplex IQ transceiver, perhaps there is some way that it 
can be forced into full-duplex operation. We just haven't had a chance to look into this deeply.

## Battery Operation

Hooks are in place for LiIon battery operation of the S.U.R.F.E.R. but this has not been tested yet.

## USB A Connector

A USB A connector would allow the S.U.R.F.E.R. to be directly plugged into a wall outlet containing
a USB A charging port for immediate use as a UHF RFID reader.

## Over-the-Air Programming

The last time we checked, the hardware hooks are in place for the S.U.R.F.E.R. to be completely
reflashed over the BTLE interface. Implementing this would be a lot of work for little reward 
unless the S.U.R.F.E.R. were to be mass produced, however.

## Onboard PDOA Reference Tags

How to best do this is still under consideration. There do exist SMT tag ICs that can be assembled 
onto the PCB and coupled into the transmission lines going to the antenna ports, so it seems as if this 
can be easily done.

