# iOS Operation

This page will document the operation of the iOS app which controls the S.U.R.F.E.R. RFID reader by walking through a series of actions which comprise most of the major reader features.

## The S.U.R.F.E.R. Control App Window

The S.U.R.F.E.R. control app appears as to the right. The major functional groupings of the interface are enclosed in rectangles of different color.
- Red: Tags Button - This button leads to another view in which all recently read tags are displayed.
- Orange: Administrative Actions - These buttons administer the reader.
  - Connect/Disconnect: Makes a Bluetooth LE connection between the iOS device and the S.U.R.F.E.R. reader.
  - Initialize: Configures the reader after a reset. This button is greyed out when the reader is configured.
  - Test DTC: Enters a test mode in which the tunable microwave network can be tested.
  - Reset: Performs a software reset of the MCU and FPGA. This button is greyed out when the reader is unconfigured.
  - Clear: Clears the console window.
  - App. Spec'd/Last Inv'd: Performs a UHF RFID operation on either the app specified target EPC or on the last EPC that was inventoried.
  - Get Wave: Retrieves raw I/Q data capture from onboard FPGA memory. Currently this does nothing.
- Yellow: Console Window - Displays log messages.
- Light Green: Target EPC Text Field
  - Will accept an EPC of any length for use as a mask in the EPC Gen 2 Select Command.
  - The EPC entered here will appear red until a push back from the reader is received on this value, at which point it will turn green.
- Dark Green: Send Target EPC Button
  - 

<img align="right" src ="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step0_AppOverview.PNG" alt="S.U.R.F.E.R. App Control Window" width=30%> 

<br clear="right"/>



## State Reference
The S.U.R.F.E.R. firmware operates off of a state machine with numbered states.
State transitions are visible in the console window of the app. The states are as follows:

0. IDLE_UNCONFIGURED: Reader isn't doing anything and has not been initialized.
1. IDLE_CONFIGURED: Reader isn't doing anything and has been initialized.
2. INITIALIZING: Reader is in the process of configuring itself.
3. SEARCHING_APP_SPECD_TAG: Reader is searching for a particular tag with EPC specified in the 

## Starting up

### Powering on the Reader

![Power on S.U.R.F.E.R. reader](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step1_PowerOn.PNG)

![Start S.U.R.F.E.R. control app](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step2_StartApp.PNG)

![App after connecting](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step3_PostConnect.PNG)

