# PCB Editing

Editing the design files for the S.U.R.F.E.R. PCB is fairly straightforward.
Both schematic and layout files are composed in Kicad, a FOSS PCB EDA tool.
One will need to install Kicad on one's computer and open the relevant project file.
The current set of Kicad projects were confirmed to work on Windows 10.
Some mucking around with the Kicad default component libraries may be required to get
the project to show up correctly in the schematic and layout editors, especially if
Kicad is being used on Linux.
The source PCB design files for the S.U.R.F.E.R. project are located [here](https://github.com/surfer-rfid/PCB).

## Step 0: Don't Want to Open Kicad
[<img align="left" src="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/PCB_Editing/Schematics_Top_Level_Front_Page_020221.png" width=20%>](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/pdfs/SURFERKicadSchematics020221.pdf)

Don't want to download and install Kicad, or even read these instructions? Fine.
A pdf of the schematics is available to the left.
These schematics are explained in more detail [here](https://github.com/surfer-rfid/surfer-rfid-wiki/wiki/PCB-Architecture), 
although the schematics have plenty of commentary and annotations on them already.

<br clear="left"/>

---

## Step 1: Start Kicad
![Start Kicad on Windows](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/PCB_Editing/Step1_Kicad.png)
After downloading the PCB design file repository to the computer, open Kicad.
The window shown above should open up. Navigate to File->Open Project.

---

## Step 2: Open Project
![Open Kicad Project](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/PCB_Editing/Step2_Kicad.png)
Navigate to the project *.pro file. In the case of the main PCB, this file is called RFIDr_Open_Top.pro.

---

## Step 3: Project Should be Open
![Open Kicad Project](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/PCB_Editing/Step3_Kicad.png)
Click on the *.kicad_pcb and *.sch icons on the left to open the PCB and schematic editors, respectively.

---