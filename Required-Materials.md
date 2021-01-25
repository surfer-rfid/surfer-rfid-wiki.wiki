# Required Materials

This page discusses the materials required to operate the S.U.R.F.E.R. reader, aside from the reader itself, of course.
A short list of these items is presented below, with additional details following.

- ESD Protection.
- SMA 0.45N-m Torque Wrench.
- 6 inch (or thereabouts) F-F SMA Coaxial Cable.
- 5 3/16" Hex 2-56 Standoffs.
- 5 2-56 Screws.
- 5V USB Micro-B Power Adapter.
- J-LINK MCU Programmer.
- Quad Hook-up Cable
- Altera (Intel) USB Blaster II FPGA Programmer.
- Antenna.
- J-Link Adapter Board Exposing VDD, GND, SWDIO, and SWCLK Pins.

## ESD protection
Always use ESD protection while handling the reader when it is not in an enclosure.
This means using a wrist or ankle strap connected to earth ground.

## Torque Wrench
Use a torque wrench with a snapover value of 0.45 N-m to make any SMA connections.
The one used successfully in the past for the S.U.R.F.E.R. is the Huber-Suhner Type 74 Z-0-0-79.

## Coaxial Cable
In the past, the S.U.R.F.E.R. has been tested with a 6" coaxial cable between the antenna and
reader in order to reduce coupling from the antenna to traces on the reader.
The cable model used is the Mini-Circuits 086-6SM+.
Longer stretches of coaxial cable will degrade the performance of the S.U.R.F.E.R.
The reason for this is because a longer cable will result in a longer time delay T between
the transmit leakage reflection from the antenna and the transmit canceller, resulting
in a noticeable high-pass transfer function being applied to the cancelled transmit phase noise
as opposed to achieving broadband phase noise cancellation.

## Standoffs and Screws
There are 5 mounting holes on the S.U.R.F.E.R. in which it is recommended standoffs and screws
be mounted for non-enclosed operation. The mounting holes accommodate 2-56 screws and keepout
areas around the mounting holes accommodate 3/16" hex standoffs.

## Power Adapter
The S.U.R.F.E.R. needs a 5V source capable of sourcing about 2A through a USB Micro-B connector.
This has been done in the past with a sufficiently-rated off-the-shelf USB Micro-B wall wart power
adapter. To be safe, most of the time the S.U.R.F.E.R. has been operated from a Circuit Specialists 
3644A benchtop power supply which provides real-time current monitoring and current limiting.
The S.U.R.F.E.R. interfaces with the power supply using:
- A Sparkfun 10031 USB Micro-B breakout board.
- The above, soldered to Pomona 4969: Female BNC to Test Leads.
- The Pomona 4969 Female BNC to a Banana-to-BNC adapter seated in the power supply.
- Note that the negative power supply terminal is connected to earth ground.

## J-Link Programmer
A J-Link programmer is required to program the S.U.R.F.E.R. MCU.
During S.U.R.F.E.R. development, a J-Link Lite which came with a Nordic Semiconductor
development kit was used. In principle, any J-Link programmer can be used.

## J-Link Programmer Adapter Board
The S.U.R.F.E.R. board only exposes the 4 pins required to operate the J-Link 
two-wire interface: VDD, SWDIO, SWCLK, and GND. If the J-Link programmer that one
has does not natively expose this two-wire interface, an adapter board is required.
The adapter board used during S.U.R.F.E.R. development is a custom board whose source
is located here (NOTE: NEED TO ADD LINK AND UPLOAD FILES).

## Quad Hook-up Cable
A quad hook-up cable 

