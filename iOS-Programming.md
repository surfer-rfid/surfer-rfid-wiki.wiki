# iOS Programming
This section details the steps required to program the S.U.R.F.E.R. control app onto an iOS device.
In the past, we have used an iPhone 11 for this purpose.
Note that the iOS App source code is located [here](https://github.com/surfer-rfid/iOS-App).

## Prerequisites
Prior to compiling the iOS app for the S.U.R.F.E.R. control and installing it on a device running iOS, one must have the following:
- An Apple computer. We used a circa-2014 Mac Mini for this purpose.
- An iOS device. We used an iPhone 11 for this purpose.
  - The visual aspects of the app are tied to the iPhone 11 and have not been tested on other platforms.
  - Some resizing or modification may be required in order to get the app to look nice on other platforms.
- The latest version of Xcode running on the Apple computer.
- An Apple Developer account.
  - This needs to be renewed on a yearly basis.
  - Xcode needs to know about this developer account.
- An Apple Developer Provisioning Profile.
  - This is required to build the app and install it onto the iOS device.

## Step 1: Start Xcode
![Start Xcode on Mac](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Programming/Step1_StartXcode.png)
After downloading the iOS code repository to the Apple computer, open Xcode.
The window shown above should open up. Navigate to and click on "Open a project or file".

## Step 2: Open Project
![Start Xcode on Mac](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Programming/Step2_OpenProject.png)
After pressing "Open a project or file", Xcode opens a window where one can navigate the directory hierarchy on the computer.
Navigate to "SURFERControl.xcodeproj" and press the "Open" button, as shown above.

## Steps 3-5: Select Provisioning Profile
![Start Xcode on Mac](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Programming/Step3_WaitForXcode.png)
After opening the project for the first time, Xcode will spend some time parsing the project, as shown above.

![Start Xcode on Mac](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Programming/Step4_SelectProvProfile.png)
After Xcode parses the project, click the project icon (in the red rectangle in the picture above).
In the main Xcode window, a menu bar will appear with several options. Select "Signing & Capabilities".
At the moment, in the project files, a dummy provisioning profile is listed. One will need to replace this with their real provisioning profile.
If Xcode has been properly configured with an active Apple Developer account with a Provisioning Profile, that Provisioning Profile should be available in the pull-down menu in the green rectangle above.

![Start Xcode on Mac](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Programming/Step5_ProvProfileDone.png)
Once a valid Provisioning Profile is loaded, the "Signing & Capabilities" window should appear as above.
One should be able to build the project and load it onto an iOS device.

# Steps 6-9: Building and Installing the App
![Start Xcode on Mac](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Programming/Step6_Build.png)
To build the app, go to the menu at the top of the computer screen and select Product->Build, as shown above.

![Start Xcode on Mac](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Programming/Step7_BuildSuccess.png)
After building the app, Xcode should report success, as shown above. 
At this point, go ahead and connect one's iOS device to the Apple computer and wait a bit for the device to be recognized.
If the device is locked, unlock it. After a bit, click the area in the orange rectangle above and select the device that was plugged in.

![Start Xcode on Mac](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Programming/Step8_SelectTargetDevice.png)
As shown above, select the device that was plugged in in the menu that pops up.
Once this is done, press the "play" triangle to rebuild and install the app on the iOS device.

![Start Xcode on Mac](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Programming/Step9_RunningOnTarget.png)
As shown above, a success message should be generated at the top of the Xcode window.
While running the app in this fashion (being "played" through Xcode), one has access to a debugging console in Xcode.
However, at this point, the iOS device may be disconnected from the computer and used in a standalone fashion.