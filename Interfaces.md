# Interfaces

## Top Level

![Reader Top Level Layout With Interfaces](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/Interfaces/Step1_Top_Level_Layout_012921.png)

The top level of the S.U.R.F.E.R. layout is shown above.
The important external interfaces to the S.U.R.F.E.R. PCB are annotated.
Counterclockwise around the reader, these interfaces are:

- Antenna Port 0: The "main" antenna port. 
  - Typically, the 6" cable and antenna have been connected to this port during development.
- Antenna Port 1: The "alternate" or "diversity" antenna port. 
  - Typically, a 50 Ohm coaxial load has been connected to this port during development.
- TMN Measurement Port: A port available for vector network analyzer characterization of the TMN.
  - TMN stands for Tunable Microwave Network (read the publications for more details).
  - The Tunable Microwave Network is the circuit which permits transmit leakage cancellation.
- TMN Debug Header: A header to connect the TMN control signals to a logic analyzer.
- FPGA Debug Header: A header to connect the high-speed radio/FPGA signals to a logic analyzer.
- FPGA JTAG Programming Header: A header to connect the USB Blaster II FPGA programmer to the S.U.R.F.E.R. PCB.
- USB 5V Micro B Charging/Power Port: Accepts a USB Micro-B connector for powering or charging the S.U.R.F.E.R.
- JST LiPo Battery Connector: Not tested! But in principle permits the S.U.R.F.E.R. to be run from a LiPo battery.
- MCU Programming Header: A 4-pin connector which permits 2-wire programming over a J-Link interface.
- SPI Debug Header: A header for examining SPI traffic between the MCU and FPGA.

## RF Ports

![Reader RF Ports](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/Interfaces/Step2_Antenna_Ports_012921.png)

The RF ports of the S.U.R.F.E.R. platform are shown above.
Antennas can be attached to Port 0, Port 1, or both.
Best results were seen with a 6" run of coaxial cable between the port and antenna.
Any ports that are not connected to an antenna should be terminated with a 50 Ohm coaxial load.
Use two wrenches for connecting cables and terminations to these ports, one being a torque wrench specifically for SMA connectors.

The TMN measurement port is used to make S11 measurements of the tunable microwave network on a vector network analyzer.
In order to measure the tunable microwave network, some components on the PCB must be manually resoldered.

## TMN Debug Header

![Reader TMN Debug Header](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/Interfaces/Step3_TMN_Debug_Header_012921.png)

The TMN debug header is used to monitor traffic from the FPGA SPI controller to the TMN and SX1257 radio ASIC peripherals.
Note that this is NOT the same as the MCU SPI controller.
Real-time information about TMN state and SX1257 internal gain settings can be obtained here via a logic analyzer.
Also, all SPI traffic to the SX1257 can be observed here.

Signals:
- COPI_CAP0_AND_RADIO: Controller Out/Peripheral In - Data to the SX1257 and to the TMN Resonator 1 MSB digitally tunable capacitor (DTC).
- 


