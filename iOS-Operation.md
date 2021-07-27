# iOS Operation

This page will document the operation of the iOS app which controls the S.U.R.F.E.R. RFID reader by walking through a series of actions which comprise most of the major reader features. These tests were performed with a dipole antenna attached to the reader in a heavy multipath environment. Note that the iOS app code is located [here](https://github.com/surfer-rfid/iOS-App).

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
The EPC of this tag needs to be manually specified in the "m_dummytag_epc" variable in [rfidr_txradio.c in the MCU Firmware repository](https://github.com/surfer-rfid/MCU-Firmware/blob/main/rfidr_txradio.c). Currently this value is set to 0123456789abcdef89abcd16 and this will be seen in some of the following figures on this page. If one does not have an EPC Gen 2 tag with this EPC, one can change the m_dummytag_epc variable in rfidr_txradio.c or use the S.U.R.F.E.R. to program a new EPC Gen 2 tag with this EPC. Distance calibration of this tag is handled manually in the class [RFIDTagList.m in the iOS App repository](https://github.com/surfer-rfid/iOS-App/blob/main/SURFERControl/RFIDTagList.m).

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

After performing inventory, the S.U.R.F.E.R. app appears as to the right. In this case, two tags were found during inventory, the reference tag for PDOA and another tag being held up about 1.5m from the reader. In order to get more information about the tags that were read, press the "Tags" button in the upper left of the window that is highlighted by a red rectangle.

<br clear="right"/>

---

### After Inventory - Tags View

<img align="right" src="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step8_PostInventoryTags.PNG" alt="Tags View after performing inventory" width=30%>

Pressing the "Tags" button opens the Tags View Controller which displays a list of all of the tags the S.U.R.F.E.R. has recently read. This view can be cleared using the "Clear" button in the upper left, or dismissed using the "Done" button in the upper right. Even more information about each tag can be obtained by pressing on each table view entry. Note that the tag ranges are "Invalid". Tag range information is only computed during a "Search" or "Track" operation. Note again that the tag used for PDOA calibration appears in this list. At some point soon, we will fix this issue and exclude this tag from inventory operations. Dismiss this view by pressing the "Done" button.

<br clear="right"/>

---

## Programming Tags

### Writing the New EPC

<img align="right" src="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step9_PreProgramWriteEPC.PNG" alt="App prior to sending New EPC" width=30%>

Next, we will program the tag ad5718014c71297f7f9000f6 from the last inventory operation. Since it was the last tag to be inventoried, it can be accessed using the "Last Inv." option. We invoke this option by pressing the "App. Spec'd/Last Inv'd." button in the app window. When this happens, the "App. Spec'd/Last Inv'd." button will turn red, as well as the operations that are affected by this change. After pressing this button, edit the New EPC field to read "ABCDEFABCDEFABCDEFABCDEF". This text will be red until the "Send New EPC" button is pressed to send this information over to the S.U.R.F.E.R. reader and the confirmation is pushed back to the app.

<br clear="right"/>

---

### Sending the New EPC to the Reader

<img align="right" src="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step10_PreProgramSentEPC.PNG" alt="App after connecting" width=30%>

Once the New EPC confirmation is pushed back to the app from the S.U.R.F.E.R., the new EPC text will turn green, as shown to the right in the red rectangle. Once this has happened, press the "Program" button in the orange rectangle.

<br clear="right"/>

---

### After Programming

<img align="right" src="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step11_PostProgram.PNG" alt="App after connecting" width=30%>

After the programming operation completes, the app window should appear as to the right. In this case, the first search for the tag to be programmed failed. This can occasionally happen if the environment around the reader changes over time or a frequency hop occurs and TX cancellation convergence takes too long. In any event, the next program trial is successful. While the EPC readback from the newly programmed tag failed, this is not indicative of programming failure. One will also note that the console window displays a transition into state 8, "PROGRAMMING_LAST_INV_TAG". In order to confirm that the programming was successful, we next perform an Inventory by pressing the "Inventory" button to see if a tag with the new EPC can be read.

<br clear="right"/>

---

### After Programming - Inventory Check

<img align="right" src="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step12_PostProgramTags.PNG" alt="App after connecting" width=30%>

As shown in the figure to the right, the new tag EPC is read during the inventory. Note the new inventory time of 12:24:57AM in the orange rectangles. Also note that the old tag EPC is present but has not been updated. This means it was not read in the new inventory and is probably not present (in reality, it is not). This old tag EPC will remain in the tag list until the tag list is cleared.

<br clear="right"/>

---

## Search

The "Search" operation is a targeted operation that was originally intended for use in a home/personal application in which the user is searching for a particular tag. The intent in this operation is to supply a unique 12B EPC in the "Target EPC" field so that only the targeted tag will reply to queries. Then during EPC Gen 2 UHF RFID operations, the Query Q will be set to 0 so this tag will respond to the reader immediately when queried. In this case, we perform the "Search" operation on the newly programmed tag by entering the new EPC into the "Target EPC" field and pushing it to the reader then by pressing "Search"

### After Searching

<img align="right" src="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step13_PostSearch.PNG" alt="App after connecting" width=30%>

The results of the successful "Search" operation are shown to the right. As one can see, state 3, "SEARCHING_APP_SPECD_TAG" is entered. The console displays quite a bit of diagnostic information pertaining to the frequencies being hopped to and received complex signal levels. During search, both the calibration tag and tag to be searched are interrogated. The calibration tag is used as a ranging reference for the PDOA ranging technique. In order to see more results from the search, press the "Tags" button in the upper left corner of the app in the orange rectangle.

<br clear="right"/>

---

### After Searching - Tags View

<img align="right" src="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step14_PostSearchTags.PNG" alt="App after connecting" width=30%>

As shown in the figure to the right, the searched-for tag has been interrogated again at 12:25AM. This time, however, a PDOA range of 2.7m is computed. While this range is in the right ballpark of the actual range, right now we are seeing typical errors of +/-1m on the PDOA ranging.

<br clear="right"/>

---

## Killing Tags

An important feature of UHF RFID readers is the ability to kill tags. For example, this is useful in a retail setting in which tags attached to a purchased item should be permanently disabled. In this exercise, we will kill the tag with EPC "ABCDEFABCDEFABCDEFABCDEF" that we were working with previously.

### Programming the Kill Password

<img align="right" src="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step15_PostProgramTKP.PNG" alt="App after connecting" width=30%>

Prior to killing the tag, the tag kill password must be set.  This is done as shown to the right by entering the EPC of the tag to be killed in the "Target EPC" text field and pressing the "Prog. TKP" button. In this case, state 12 is entered and successfully exited. To kill the tag, press the "Kill Tag" button in the blue rectangle.

<br clear="right"/>

---

### Killing the Tag

<img align="right" src="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step16_PostKill.PNG" alt="App after connecting" width=30%>

After pressing the kill button, the tag is killed, as shown to the right. Note that "Prog. Pass" is displayed in the console window since the kill operation uses a core function common to other programming options. Also note that state 11 is entered, which corresponds to the kill state. After killing the tag, we need to run an inventory operation to confirm that the tag was indeed killed. To do this, press the inventory button with the Target EPC unchanged. If the tag was killed or our of range, no tags should be detected during this next inventory.

<br clear="right"/>

---

### Killing the Tag- Inventory Check #1

<img align="right" src="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step17_PostKillInventory.PNG" alt="App after connecting" width=30%>

As shown in the figure to the right, an inventory searching for the tag of interest indeed yields zero tags. To be super sure, though, we're going to enter in the Empty EPC into the Target EPC and ensure that the only tag we can find is the calibration reference tag.

<br clear="right"/>

---

### Killing the Tag- Inventory Check #2

<img align="right" src="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step18_PostKillInventory2.PNG" alt="App after connecting" width=30%>

In the figure to the right, we perform another inventory with the Empty EPC and, as expected, only find the one calibration reference tag. This is further proof that we have indeed killed the tag that we were intending to.

<br clear="right"/>

---

## Resetting the Reader

### Reader Reset

<img align="right" src="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step19_PostReset.PNG" alt="App after connecting" width=30%>

The SX1257 radio transceiver ASIC and FPGA can be reset by pressing the "Reset" button in the top right of the app window. This results in the MCU asserting the active low reset signal on the pins of the SX1257 chip and the FPGA. As one can see on the right, state 10 (RESET) is entered and state 0 (IDLE_UNCONFIGURED) is exited to. One can note that most operations typically available in the app are greyed out and unavailable.

<br clear="right"/>

---

### Reader Re-Initialize

<img align="right" src="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step20_PostResetInit.PNG" alt="App after connecting" width=30%>

To make all of the reader operations available again, it must be re-initialized. This is done by pressing the "Initialize" button, with the result shown to the right.

<br clear="right"/>

---

## Tracking

Tracking is a new operation added to the S.U.R.F.E.R. and is probably the most complicated one. As such, it will probably get some fine tuning as more users experiment with this feature. The purpose of tracking is to read a set of tags as quickly as possible to get updated RSSI and PDOA information which can then be used to infer where and how the tags are being used. For each frequency hop, the tracking routine interrogates the calibration reference tags, then uses this reference to compute the PDOA ranging result on all of the tags being tracked.

### Start of Tracking

<img align="right" src="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step21_Tracking.PNG" alt="App after connecting" width=30%>

For the exercise, as shown to the right, we target a partial EPC mask that is 6B long as shown in the red rectangle. After the EPC mask is entered, one can press the "Track" button to start the tracking routine. For this particular experiment, the tags to be tracked exist on a piece of cardboard about 1.5m away from the reader. There are 25 tags matching the mask in question and 25 tags not matching this mask on the cardboard. Prior to the main tracking loop being entered, an inventory is performed to get an idea of how many tags to be tracked are in the area. The tracking routine then uses this information to try to set the parameters of the the tracking loop in an optimal fashion. Often, inventory misses a tag or two in a heavy multipath environment, which is why only 24 out of 25 tags are found. For the purposes of tracking, however, missing this one tag does not preclude the tag being caught by the tracking operation later. In the window to the right, one can see a number of fails all in a row. This happens at a few frequencies during PDOA ranging calibration and we haven't had a chance to dig into this further at the moment. This fail-at-a-frequency despite the calibration tag being so close may be due to a multipath null at that frequency. However, as seen at the bottom of the window to the right, the routine recovers despite these failures.

<br clear="right"/>

---

### End of Tracking

<img align="right" src="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step22_Tracking2.PNG" alt="App after connecting" width=30%>

The tracking routine continues until the "Track" button is pressed again. When this happens, the tracking routine concludes, as shown to the right. As we can see, we see no more calibration failures, and 233 successful tag reads were computed over the course of 8 loops. The tracking state is successfully exited back to state 1, "IDLE_CONFIGURED". During or after tracking, the "Tags" view can be opened to see the tag information update in real time.

<br clear="right"/>

---

### Tracking - Tags View

<img align="right" src="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Operation/Step23_TrackingTags.PNG" alt="Tracking - Tags View" width=30%>

The "Tags" view after the tracking operation is shut down appears as to the right. One can see that all of the tags that were read match the prescribed mask. PDOA ranging produces acceptable results for some of the tags. Some of the tag results show an excessively large range. This is due to the fact that for a given frequency hop, only some range values from 0m to, in our case, 24.9m can be resolved. Any computed ranges outside of this window will alias back into this window. Here, the computed ranges of tags 0, 6, and 12 are actually negative but alias to the larger value. Debugging this behavior is an ongoing concern.

<br clear="right"/>

