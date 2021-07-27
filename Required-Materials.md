# Required Materials

This page discusses the materials required to operate the S.U.R.F.E.R. reader, aside from the reader itself, of course.
A short list of these items is presented below, with additional details following. Links will not be provided for 
recommended materials due to the general fragility of links, only product numbers.

- ESD Protection.
- SMA 0.45N-m Torque Wrench.
- 6 inch (or thereabouts) F-F SMA Coaxial Cable.
- 5 3/16" Hex 2-56 Standoffs.
- 5 2-56 Screws.
- 5V USB Micro-B Power Adapter.
 - Either a wall wart adapter or a benchtop power supply.
 - Benchtop power supply also requires:
   - Banana Plug to Male BNC Adapter.
   - Female BNC to Test Lead Cable.
   - Test Lead to USB Micro B Breakout Board.
- J-LINK MCU Programmer.
- [J-Link Adapter Board Exposing VDD, GND, SWDIO, and SWCLK Pins](https://github.com/surfer-rfid/PCB-JLINK-Adapter).
- Quad Hook-up Cable.
- Altera (Intel) USB Blaster II FPGA Programmer.
- SMA F-F adapter.
- 50 Ohm Antenna.
- iOS device such as an iPhone or iPad.
- [S.U.R.F.E.R. reader](https://github.com/surfer-rfid/surfer-rfid-wiki/wiki).
- (Optional) [Buffer board for high-speed digital signal buffering](https://github.com/surfer-rfid/PCB-RX-IQ-Buffer).
- (Optional) Logic analyzer.
- Computer capable of running and installed with Eclipse IDE, Altera/Intel Quartus Lite, and logic analyzer software.
    - An Intel NUC running Ubuntu 16.04 has been used for this purpose for the S.U.R.F.E.R. project.
- Apple computer capable of running the latest version of Xcode.

Shown below is a figure of the assembled S.U.R.F.E.R. setup ready for programming and operation.
IMPORTANT NOTE: There is a particular order to hook things up, which will be described on the
[Physical Operation](https://github.com/surfer-rfid/surfer-rfid-wiki/wiki/Physical-Operation) page.
Keep the J-Link and the USB Blaster II disconnected from the computer until the S.U.R.F.E.R. is
connected to the power supply.

![Assembled S.U.R.F.E.R. setup in lab for programming.](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/Required_Materials/Final_Hardware_Setup_012521.png)

## Safety and ESD protection
Always use safe ESD protection while handling the reader when it is not in an enclosure.
Typically, this means using a wrist grounding strap and ESD mat on which to place the S.U.R.F.E.R.
Do not handle the bare S.U.R.F.E.R. PCB while it is powered.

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
- A Banana plug-to-Male BNC adapter.
- A Pomona 4969 Female BNC-to-Test Leads cable seated in the aforementioned adapter.
- The test leads of the above soldered into a Sparkfun BOB-10031 USB Micro-B breakout board.
- Note that the negative power supply terminal is connected to earth ground.
- IMPORTANT: Use a multimeter to ensure that the 5V pin of the Micro-B connector is indeed at 5V
when the benchtop power supply is enabled before plugging it into the S.U.R.F.E.R.

Note that in the picture included on this page, a different BNC-to-USB Micro B is utilized.
We heartily recommend the Sparkfun 10031-based solution instead.

Also note that while hot-plugging the S.U.R.F.E.R. should work fine, this has not been tested extensively.

## J-Link Programmer
A J-Link programmer is required to program the S.U.R.F.E.R. ARM MCU.
During S.U.R.F.E.R. development, a J-Link Lite which came with a Nordic Semiconductor
development kit was used. In principle, any J-Link programmer can be used.
Student versions of J-Link programmers are in general available to those students on a budget.

## J-Link Programmer Adapter Board
The S.U.R.F.E.R. board only exposes the 4 pins required to operate the J-Link 
two-wire interface: VDD, SWDIO, SWCLK, and GND. If the J-Link programmer that one
has does not natively expose this two-wire interface, an adapter board is required.
The adapter board used during S.U.R.F.E.R. development is a custom board whose source
is located [here](https://github.com/surfer-rfid/PCB-JLINK-Adapter).

## J-Link 10-Pin Programmer Cable
In the case of the S.U.R.F.E.R. setup, this cable goes between the J-Link Lite and the 
Programmer Adapter Board. If one does not have such a cable and one needs one, we 
recommend the Samtec FFSD-05-D-02.00-01-N.

## Quad Hook-up Cable
A quad hook-up cable between the J-Link Programmer Adapter Board and the S.U.R.F.E.R.
PCB is required. We recommend the Seeed Technology Ltd. 110990080.

## Altera (Intel) USB Blaster II FPGA Programmer
These are still available after being around for many years and about $225 at major online electronic distributors.

## SMA F-F adapter

This will be needed to connect the male coaxial cable to the male antenna.
If you haven't used one of these already, do yourself a favor and get an F-F adapter
that is designed for bulkheads (as shown in the picture) otherwise it can be a
nightmare to find a place to nicely grip the adapter with a wrench when unmating. 

## Antenna
A 50 Ohm antenna with S11 < -10dB in the 860-960MHz range is required to operate the S.U.R.F.E.R.
The dipole antenna used for testing the S.U.R.F.E.R. is the Linx Ant-916-CW-HWR.
The patch antenna used for testing the S.U.R.F.E.R. was an rfw-ant-1018 from RF Wireless USA.
Both of these antennas only operate over the U.S. 902-928MHz license-free band.
If one desires to operate the S.U.R.F.E.R. outside of the United States, one will need a different
antenna in addition to populating the S.U.R.F.E.R. design with a different BOM.

## iOS Device
The user interface to the S.U.R.F.E.R. is an iOS app running on an iPhone or iPad.
One will need an iPhone or iPad to control the S.U.R.F.E.R.

## S.U.R.F.E.R. Reader
Of course, one will need the S.U.R.F.E.R. reader itself. Currently this device is not publicly
available, but can be manufactured using the source materials [here](https://github.com/surfer-rfid/PCB).

## Buffer Board (optional)
Very high impedance buffers are used on a small PCB to buffer the I/Q RX and CLK signals to capture
data being received by the flexible transceiver ASIC. The design of this PCB is located [here](https://github.com/surfer-rfid/PCB-RX-IQ-Buffer).

## Logic Analyzer (optional)
Use of a logic analyzer is indispensable for debugging operation of the S.U.R.F.E.R.
In the past, we've used the Saleae Logic Pro 16. The leads of the logic analyzer can 
be connected to the two 2x8 headers on the bottom of the S.U.R.F.E.R. PCB.

## Computer for Programming S.U.R.F.E.R.
The J-Link ARM MCU programmer and Altera/Intel FPGA programmer come with USB cables that
need to be plugged into a computer running the proper IDE software. For this project,
the Eclipse IDE and Alter/Intel Quartus Lite software were run on an Intel NUC running
Ubuntu 16.04 LTS.

## Apple Computer for Programming iOS Device
An Apple computer is required in order to compile the iOS app and load it into an iOS device.
In addition, an Apple Developer account is required to perform the compilation and loading operations.





