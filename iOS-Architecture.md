# iOS Architecture

<img align="right" src ="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Architecture/iOS_Software_High_Level_020421.png" alt="S.U.R.F.E.R. iOS Software Architecture" width=50%>

## Overview

The iOS software repository can be conceptually visualized as to the right. Aside from the boilerplate files of AppDelegate.m and main.m, the iOS code can be thought of as a 3x3 matrix with the leftmost column as the iOS views that actually appear on the screen of the iOS device, the middle column as the iOS view controllers, and the rightmost column as classes that correspond to physical objects. Rows of the matrix correspond to getting closer and closer to single UHF RFID tags.

## Views (Left Column)

The iOS views in the left column exist in the Main.storyboard file and can be edited graphically. These views segue to one another. The Table View at the top left is the first view shown after starting the iOS app. This is the main view for the app and is where the S.U.R.F.E.R. reader is controlled. The Tag List View at the center left appears when the "Tags" button at the top left of the Table View is pressed. The Tag List View displays all of the tags with unique EPCs that have been read since the last time the Tag List was cleared. The Tag Info View at the bottom left appears when one of the rows in the Tag List View is pressed. More information about the tag is contained in the Tag Info View than in the Tag List View. 

## View Controllers (Middle Column)

- TableViewController.m/.h manages the main view of the app, but also functions as the principal controller of the reader hardware.
- TagListViewController.m/.h

## Classes (Right Column)

<br clear="right"/>

---