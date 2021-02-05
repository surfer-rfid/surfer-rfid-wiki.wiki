# iOS Architecture

<img align="right" src ="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/iOS_Architecture/iOS_Software_High_Level_020421.png" alt="S.U.R.F.E.R. iOS Software Architecture" width=50%>

The iOS software repository can be conceptually visualized as to the right. Aside from the boilerplate files of AppDelegate.m and main.m, the iOS code can be thought of as a 3x3 matrix with the leftmost column as the iOS views that actually appear on the screen of the iOS device, the middle column as the iOS view controllers, and the rightmost column as classes that correspond to physical objects. Rows of the matrix correspond to getting closer and closer to single UHF RFID tags.

The iOS views in the left column exist in the Main.storyboard file 

<br clear="right"/>

---