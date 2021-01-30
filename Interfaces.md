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
- COPI_CAP0_AND_RADIO: Controller Out/Peripheral In to Cap 0 and Radio.
  - Data to the TMN Resonator 1 MSB digitally tunable capacitor (DTC) and to the SX1257.
- COPI_CAP1: Controller Out/Peripheral In to Cap 1.
  - Data to the TMN Resonator 1 LSB digitally tunable capacitor (DTC).
- COPI_CAP2: Controller Out/Peripheral In to Cap 2.
  - Data to the TMN Resonator 2 MSB digitally tunable capacitor (DTC).
- COPI_CAP3:  Controller Out/Peripheral In to Cap 2.
  - Data to the TMN Resonator 2 LSB digitally tunable capacitor (DTC).
- CIPO: Controller In / Peripheral Out.
  - Configuration data from the SX1257 flexible radio IC back to the FPGA.
  - The DTCs don't send data back to the FPGA.
- PCLK: Peripheral clock.
- NPS_DTC: Negative Peripheral Select for the Digitally Tunable Capacitors.
  - An active high signal that goes high during SPI traffic to the DTCs.
  - On second thought maybe this should have been called PPS_DTC. Oh well.
- NPS_RADIO: Negative Peripheral Select for Radio.
  - An active low signal that goes low during SPI traffic to the SX1257.

## FPGA Debug Header

![Reader FPGA Debug Header](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/Interfaces/Step4_FPGA_Debug_Header_012921.png)

The FPGA debug header is used to monitor 36MHz I/Q data to and from the FPGA and the SX1257 flexible radio IC.
In general, these pins need to be buffered if they are to be read by a logic analyzer and to operate properly.
The buffer board to be described shortly provides this function for the SX1257 flexible radio IC I/Q outputs and clock.

- VDD: 3.0V rail for use as a supply to the buffer board.
- FPGA_OUT_Q: TX Q 1-bit sigma-delta shaped baseband data clocked at 36MHz.
- FPGA_OUT_I: TX I 1-bit sigma-delta shaped baseband data clocked at 36MHz.
- SX1257_OUT_CLK: 36MHz clock from SX1257 to FPGA.
- FPGA_IN_Q: RX Q baseband data clocked at 36MHz. Of greatest interest to monitor.
- FPGA_IN_I: RX I baseband data clocked at 36MHz. Of greatest interest to monitor.
- RSSI_DET: Analog output of power detector IC coupled to PA output.
- FPGA_IRQ: IRQ from the FPGA to the MCU.

## FPGA Debug Header Buffer Board

![Reader FPGA Debug Header Buffer Board](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/Interfaces/Step4A_Buffer_Board_012921.png)

The source for the buffer board shown above is contained [here](https://github.com/surfer-rfid/PCB-RX-IQ-Buffer).
This board is implemented on a 2-layer 1" by 1" PCB and can be easily hand-assembled.
This board mates directly onto the FPGA debug header and permits logic analyzer capture of the SX1257 flexible radio IC outputs.

## FPGA JTAG Programming Port

![Reader FPGA JTAG Programming Port](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/Interfaces/Step5_FPGA_JTAG_Header_012921.png)

The JTAG port shown above conforms to the Altera/Intel USB Blaster II 10-pin JTAG interface requirements.
Plug the Altera/Intel USB Blaster II cable to this header to program the FPGA.

## USB Micro-B 5V Port

![Reader USB 5V Port](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/Interfaces/Step6_USB_5V_Port_012921.png)

The port above is used to power the reader. Typically 5V has been applied to this port but lower voltages can work as well.
The power management IC used is the Texas Instruments BQ24073, refer to that part's data sheet for more information on voltage handling.

## MCU Programming and SPI Debug Headers

![MCU and SPI Headers](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/Interfaces/Step7_MCU_Prog_And_SPI_Headers_012921.png)

The two headers above are used to program the MCU and monitor SPI traffic between the MCU and FPGA, respectively.
The 4-pin header is used to program the MCU, as has been discussed elsewhere in this Wiki.
The 8-pin SPI header can be probed with a logic analyzer to determine which commands are being sent to the FPGA.

- SPI_PCLK: SPI Clock for MCU <-> FPGA traffic.
- SPI_NPS: SPI peripheral select for framing traffic to the FPGA.
- SPI_CIPO: SPI data from FPGA to MCU (Controller In, Peripheral Out).
- SPI_COPI: SPI data from MCU to FPGA (Controller Out, Peripheral In).
- VDD: 3.0V - used to inform the JLINK programmer that the MCU logic level is 3.0V.
- (BTLE_)SWDIO: JLINK 2-wire interface data line.
- (BTLE_)SWCLK: JLINK 2-wire interface clock line.
- GND: Ground

## MCU Programming Adapter Board

![MCU Programming Adapter Board](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/Interfaces/Step7A_JLINK_Adapter_Board_012921.png)

If the JLINK programmer being used doesn't have a native 4-pin interface, 
the board described [here](https://github.com/surfer-rfid/PCB-JLINK-Adapter) and shown above can perform the conversion.
Typically, the JLINK programmer will offer a 20-pin header or 9-pin header and will 
need to connect to this adapter board to extract the 2-wire interface to program the S.U.R.F.E.R. MCU.



