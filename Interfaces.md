# Interfaces

## Top Level

![Reader Top Level Layout With Interfaces](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/Interfaces/Step1_Top_Level_Layout_012921.png)

The top level of the S.U.R.F.E.R. layout is shown above.
The important external interfaces to the S.U.R.F.E.R. PCB are annotated.
Counterclockwise around the reader, these interfaces are:

- Antenna Port 0: The "main" antenna port. Typically, the 6" cable and antenna have been connected to this port during development.
- Antenna Port 1: The "alternate" antenna port. Typically, a 50 Ohm coaxial load has been connected to this port during development.
- TMN Measurement Port: A port available for vector network analyzer characterization of the Tunable Microwave Network.
  - The Tunable Microwave Network is the circuit which permits transmit leakage cancellation.
- TMN Debug Header: A header to connect the TMN control signals to a logic analyzer.
- FPGA Debug Header: A header to connect the high-speed radio/FPGA signals to a logic analyzer.
- FPGA JTAG Programming Header: A header to connect the USB Blaster II FPGA programmer to the S.U.R.F.E.R. PCB.
- USB 5V Micro B Charging/Power Port: Accepts a USB Micro-B connector for powering or charging the S.U.R.F.E.R.
- JST LiPo Battery Connector: Not tested! But in prinicple permits the S.U.R.F.E.R. to be run from a LiPo battery.
- MCU Programming Header: A 4-pin connector which permits 2-wire programming over a J-Link interface.
- SPI Debug Header: A header for examining SPI traffic between the MCU and FPGA.