# iOS Operation

This page will document the operation of the iOS app which controls the S.U.R.F.E.R. RFID reader by walking through a series of actions which comprise most of the major reader features.

## The S.U.R.F.E.R. Control App Window

<img align="right" src ="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step0_AppOverview.PNG" alt="S.U.R.F.E.R. App Control Window" width=30%> 

The S.U.R.F.E.R. control app appears as to the right. The major functional groupings of the interface are enclosed in rectangles of different color.
- Red: Tags Button 
  - This button leads to another view in which all recently read tags are displayed.
- Orange: Administrative Actions - These buttons administer the reader.
  - Connect/Disconnect: Makes a Bluetooth LE connection between the iOS device and the S.U.R.F.E.R. reader.
  - Initialize: Configures the reader after a reset. This button is greyed out when the reader is configured.
  - Test DTC: Enters a test mode in which the tunable microwave network can be tested.
  - Reset: Performs a software reset of the SX1257 radio IC and FPGA. This button is greyed out when the reader is unconfigured.
  - Clear: Clears the console window.
  - App. Spec'd/Last Inv'd: Performs a UHF RFID operation on either the app specified target EPC or on the last EPC that was inventoried.
  - Get Wave: Retrieves raw I/Q data capture from onboard FPGA memory. Currently this does nothing.
- Yellow: Console Window 
  - Displays log messages.
- Light Green: Target EPC Text Field
  - Will accept an EPC of any length for use as a mask in the EPC Gen 2 Select Command.
  - The EPC entered here will appear red until a push back from the reader is received on this value, at which point it will turn green.
- Dark Green: Send Target EPC Button
  - Pushes the Target EPC to the reader.
  - The reader should push the EPC right back, turning the text field text green.
- Light Blue: New EPC Text Field
  - Is used for programming a new EPC onto a tag.
  - Only 12-byte EPC values are accepted. Shorter EPC values will be zero-padded.
  - The EPC entered here will appear red until a push back from the reader is received on this value, at which point it will turn green.
- Dark Blue: Send New EPC Button
  - Pushes the New EPC to the reader.
  - The reader should push the EPC right back, turning the text field text green.
- Purple: UHF RFID Action Buttons
  - Search: Attempts to read a single tag with a Query Q=0 command.
    - Phase difference of arrival (PDOA) ranging is attempted for this function.
  - Inventory: Attempts to read all tags in range whose EPC matches the Target EPC mask.
  - Program: Programs a new EPC onto the tag whose EPC matches the Target EPC mask.
  - Track: Continually polls all tags in range whose EPC matches the Target EPC mask.
    - Phase difference of arrival (PDOA) ranging is attempted for this function.
  - Kill Tag: Kills the tag whose EPC matches the Target EPC mask.
  - Prog. TKP: Programs the kill password to the tag whose EPC matches the Target EPC mask.

<br clear="right"/>

---

## State Reference
The S.U.R.F.E.R. firmware operates off of a state machine with numbered states.
State transitions are visible in the console window of the app. The states are as follows:

0. IDLE_UNCONFIGURED: Reader isn't doing anything and has not been initialized.
1. IDLE_CONFIGURED: Reader isn't doing anything and has been initialized.
2. INITIALIZING: Reader is in the process of configuring itself.
3. SEARCHING_APP_SPECD_TAG: Reader is searching for a particular tag with EPC specified in the Target EPC text field.
4. SEARCHING_LAST_INV_TAG: Reader is searching for the last inventoried tag.
5. INVENTORYING: Reader is performing inventory for tags matching the Target EPC mask.
6. TESTING_DTC: A test state where the reader permits testing of its tunable microwave network. Press the relevant button again to exit the state.
7. PROGRAMMING_APP_SPECD_TAG: Reader attempts to program the tag with EPC specified in the Target EPC text field with the New EPC.
8. PROGRAMMING_LAST_INV_TAG: Reader attempts to program the last inventoried tag with the New EPC.
9. RECOVERING_WAVEFORM_MEMORY: Pulls raw I/Q data capture from FPGA memory. Currently disabled.
10. RESET_SX1257_AND_FPGA: Resets the radio IC and the FPGA.
11. KILL_TAG: Reader attempts to kill the tag with EPC specified in the Target EPC text field.
12. PROGRAMMING_KILL_PASSWD: Reader attempts to program a kill password to the tag with EPC specified in the Target EPC text field.
13. TRACK_APP_SPECD_TAG: Reader performs a continuous tracking operation on a set of tags. Press the relevant button again to exit the state.
14. TRACK_LAST_INV_TAG: Reader performs a continuous tracking operation on a set of tags. Press the relevant button again to exit the state.

## Reference Tag

Currently to enable the phase difference of arrival (PDOA) ranging feature, a dummy EPC Gen 2 UHF RFID reference tag near the reader antenna is required.
The EPC of this tag needs to be manually specified in the "m_dummytag_epc" variable in [rfidr_txradio.c in the MCU Firmware repository](https://github.com/surfer-rfid/MCU-Firmware/blob/main/rfidr_txradio.c). Currently this value is set to 0123456789abcdef89abcd16 and this will be seen in some of the following figures on this page. If one does not have an EPC Gen 2 tag with this EPC, one can change the m_dummytag_epc variable in rfidr_txradio.c or use the S.U.R.F.E.R. to program a new EPC Gen 2 tag with this EPC. Distance calibration of this tag is handled manually in the class [RFIDTagList.m in the iOS App repository](https://github.com/surfer-rfid/iOS-App/blob/main/SURFERControl/RFIDTagList.m)

## Starting up

### Powering on the Reader

<img align="right" src="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step1_PowerOn.JPG" alt="Power on S.U.R.F.E.R. reader" width=30%>

Connect the reader to a power supply as described [here](https://github.com/surfer-rfid/surfer-rfid-wiki/wiki/Physical-Operation) and ensure that 50-60mA of current is being drawn from the 5V supply. One should also see an orange and yellow LED turn on when power is applied to the S.U.R.F.E.R., as shown in the picture to the right. Program the reader [FPGA](https://github.com/surfer-rfid/surfer-rfid-wiki/wiki/FPGA-Programming) and [MCU](https://github.com/surfer-rfid/surfer-rfid-wiki/wiki/MCU-Programming) if this has not been done already.

<br clear="right"/>

---

### Starting and Connecting the S.U.R.F.E.R. Control App

<img align="right" src="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step2_StartApp.PNG" alt="Start S.U.R.F.E.R. control app" width=30%>

Compile and install the S.U.R.F.E.R. control app to one's iOS device as described [here](https://github.com/surfer-rfid/surfer-rfid-wiki/wiki/iOS-Programming) if one has not done so already. Start the app. The app should appear as to the right. Press the "Connect" button in the red rectangle to perform a Bluetooth LE pairing between the iOS device and the S.U.R.F.E.R.

<br clear="right"/>

---

## Initializing the Reader

### Starting the Initialization

<img align="right" src="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step3_PostConnect.PNG" alt="App after connecting" width=30%>

After pairing the S.U.R.F.E.R. and the iOS device, the app window should appear at to the right. Upon power-on reset, all-zero dummy EPC values are loaded into the reader. The app forces the reader to push these values back to the app, resulting in these all-zero values showing up in the EPC text fields in a green color (green indicates they are valid values on the S.U.R.F.E.R. itself). The console will report that it has received a state of 0 (meaning the S.U.R.F.E.R. is in the IDLE_UNCONFIGURED state) and is exiting the "Unknown" state. The app attempts to mirror the state of the S.U.R.F.E.R. MCU but when it cannot do this, it reverts to the "Unknown" state that is exclusive to the app. In order to configure the S.U.R.F.E.R., press the "Initialize" button in the red rectangle.

<br clear="right"/>

---

### After Initialization and Modifying EPC Values

<img align="right" src="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step4_PostInitialize.PNG" alt="App after initializing" width=30%>

<img align="right" src="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step4A_PostInitPower.JPG" alt="Power draw after initializing" width=30%>

After initialization/configuration, the app window should appear as to the right. One will see a message saying that state 2 has been entered (INITIALIZATION) then at the end of the operation, state 1 will have been entered (IDLE_CONFIGURED). During initialization, the TX I/Q DAC leakage autocalibration routine will run and produce a debug message. The "O" result should be around 60. This calibration routine ensures that the transmit modulation depth is as large as possible and is not related to the TX leakage cancellation handled elsewhere in the system. After initialization, the power supply should indicate a current draw of between 150-170mA, and two red LED should be active on the PCB, as shown in the photo to the right.

The next step is to change the Target EPC. To do this, click on the Target EPC text field indicated by the red rectangle in the figure to the right and a character entry keypad should pop up. Delete all of the characters in the upper left field of this keypad and then click outside of the keypad to dismiss the keypad.

<br clear="right"/>

---

## Performing Inventory

### Sending a Blank EPC to the Reader

<img align="right" src="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step5_DeleteEPC.PNG" alt="Delete the Target EPC" width=30%>

Once the previous operation has been completed, ensure that the Target EPC field is blank and press the "Send Target EPC" button highlighted in an orange rectangle. Sending a blank Target EPC to the reader indicates to the reader that it should apply no EPC mask during its Select packet and hence all readers in range will reply to EPC Gen 2 Queries.

<br clear="right"/>

---

### Returning a Blank EPC from the Reader and Running Inventory

<img align="right" src="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step6_PostSendBlankEPC.PNG" alt="Reader returns Empty EPC" width=30%>

After the "Send Target EPC" button is pressed, the reader pushes the blank EPC back to the app. To promote clarity, the app displays a "Blank EPC" in the text field in this case. Once this has happened, press the "Inventory" button highlighted with an orange rectangle.

<br clear="right"/>

---

### After Inventory

<img align="right" src="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step7_PostInventory.PNG" alt="App after performing inventory" width=30%>

After 

<br clear="right"/>

---

### After Inventory - Tags View

<img align="right" src="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step8_PostInventoryTags.PNG" alt="Tags View after performing inventory" width=30%>

<br clear="right"/>

---

## Programming Tags

### Writing the New EPC

<img align="right" src="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step9_PreProgramWriteEPC.PNG" alt="App prior to sending New EPC" width=30%>

<br clear="right"/>
---

### Sending the New EPC to the Reader

<img align="right" src="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step10_PreProgramSentEPC.PNG" alt="App after connecting" width=30%>

<br clear="right"/>

---

### After Programming

<img align="right" src="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step11_PostProgram.PNG" alt="App after connecting" width=30%>

<br clear="right"/>

---

### After Programming - Inventory Check

<img align="right" src="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step12_PostProgramTags.PNG" alt="App after connecting" width=30%>

<br clear="right"/>

---

## Search

### After Searching

<img align="right" src="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step13_PostSearch.PNG" alt="App after connecting" width=30%>

<br clear="right"/>

---

### After Searching - Tags View

<img align="right" src="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step14_PostSearchTags.PNG" alt="App after connecting" width=30%>

<br clear="right"/>

---

## Killing Tags

### Programming the Kill Password

<img align="right" src="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step15_PostProgramTKP.PNG" alt="App after connecting" width=30%>

<br clear="right"/>

---

### Killing the Tag

<img align="right" src="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step16_PostKill.PNG" alt="App after connecting" width=30%>

<br clear="right"/>

---

### Killing the Tag- Inventory Check #1

<img align="right" src="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step17_PostKillInventory.PNG" alt="App after connecting" width=30%>

<br clear="right"/>

---

### Killing the Tag- Inventory Check #2

<img align="right" src="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step18_PostKillInventory2.PNG" alt="App after connecting" width=30%>

<br clear="right"/>
---

## Resetting the Reader

### Reader Reset

<img align="right" src="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step19_PostReset.PNG" alt="App after connecting" width=30%>

<br clear="right"/>

---

### Reader Re-Initialize

<img align="right" src="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step20_PostResetInit.PNG" alt="App after connecting" width=30%>

<br clear="right"/>

---

## Tracking

### Start of Tracking

<img align="right" src="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step21_Tracking.PNG" alt="App after connecting" width=30%>

<br clear="right"/>

---

### End of Tracking

<img align="right" src="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step22_Tracking2.PNG" alt="App after connecting" width=30%>

<br clear="right"/>

---

### Tracking - Tags View

<img align="right" src="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step23_TrackingTags.PNG" alt="App after connecting" width=30%>

<br clear="right"/>

