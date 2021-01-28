# iOS Operation

This page will document the operation of the iOS app which controls the S.U.R.F.E.R. RFID reader by walking through a series of actions which comprise most of the major reader features.

## The S.U.R.F.E.R. Control App Window

<img align="left" src ="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step0_AppOverview.PNG" alt="S.U.R.F.E.R. App Control Window" width=30%> 

The S.U.R.F.E.R. control app appears as to the left. The major functional groupings of the interface are enclosed in rectangles of different color.
- Red: Tags Button - This button leads to another view in which all recently red tags are displayed.
- Orange: Administrative Actions - These buttons administer the reader.
    - Connect/Disconnect: Makes a Bluetooth LE connection between the iOS device and the S.U.R.F.E.R. reader.
    - Initialize: Configures the reader after a reset. This button is greyed out when the reader is configured.


<br clear="left"/>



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

