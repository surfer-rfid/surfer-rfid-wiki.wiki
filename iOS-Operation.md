# iOS Operation

This page will document the operation of the iOS app which controls the S.U.R.F.E.R. RFID reader by walking through a series of actions which comprise most of the major reader features.

## The S.U.R.F.E.R. Control App Window

|**Figure 0 - S.U.R.F.E.R. Control App**| Comments |
| --- | --- |
|<img src ="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step0_AppOverview.PNG" alt="S.U.R.F.E.R. App Control Window" width=500/>| The S.U.R.F.E.R. RFID reader is controlled by an iOS app pictured to the left. The app can be partitioned into various segments delineated by the colored blocks shown. <ul><li> Red: Tags Button - Enters separate screen which shows all tags which have recently been read </li><li> Orange: Maintenance Buttons - Perform Maintenance Operations</li></ul><li>Connect/Disconnect: Connects and disconnects</li></ul></ul> |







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

