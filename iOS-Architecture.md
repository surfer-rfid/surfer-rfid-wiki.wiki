# iOS Architecture

<img align="right" src ="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Architecture/iOS_Software_High_Level_020421.png" alt="S.U.R.F.E.R. iOS Software Architecture" width=50%>

## Overview

The iOS software repository located [here](https://github.com/surfer-rfid/iOS-App) can be conceptually visualized as to the right. Aside from the boilerplate files of AppDelegate.m and main.m, the iOS code can be thought of as a 3x3 matrix with the leftmost column as the iOS views that actually appear on the screen of the iOS device, the middle column as the iOS view controllers, and the rightmost column as classes that correspond to physical objects. Rows of the matrix correspond to getting closer and closer to single UHF RFID tags.

## Views (Left Column)

The iOS views in the left column exist in the Main.storyboard file and can be edited graphically there within the Xcode software. These views segue to one another. The Table View at the top left is the first view shown after starting the iOS app. This is the main view for the app and is where the S.U.R.F.E.R. reader is controlled. The Tag List View at the center left appears when the "Tags" button at the top left of the Table View is pressed. The Tag List View displays all of the tags with unique EPCs that have been read and had their information passed back to the iOS app since the last time the Tag List was cleared. The Tag Info View at the bottom left appears when one of the rows in the Tag List View is pressed. More information about the selected tag is contained in the Tag Info View than in the Tag List View. 

## View Controllers (Middle Column)

- TableViewController.m/.h manages the main view of the app, but also functions as the principal controller of the reader hardware.
- TagListViewController.m/.h serves as an interface between the Tag List view and the Tag List singleton (i.e. there is only one tag list).
- TagInfoViewController.m/.h just displays various data fields of a Tag object in various rows of the view.

## Classes (Right Column)

- SURFERPeripheral.m/.h can be thought of as creating an object to represent the physical reader.
- RFIDTagList.m/.h creates and manages an object to store a list of tags. Only one of these objects can be created by design.
  - This class also contains methods to compute tag RSSI, phase, and PDOA-derived range.
- RFIDTag.m/.h is a class which just contains various data fields to hold information about each RFID tag.

<br clear="right"/>

---