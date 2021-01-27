# FPGA Programming

## Getting Started
- Programming the S.U.R.F.E.R. reader FPGA has in the past been done with a circa-2016 Altera USB Blaster II with a 10-pin connector.
- Install Intel Quartus Prime Lite (we used v18.1), including the Programmer on the computer to be used for programming.

## Hardware Hookup
![FPGA Programmer Hookup](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/FPGA_Programming/Connecting_USB_Blaster.png)
The attachment of the FPGA programmer to the 10-pin header on the S.U.R.F.E.R. PCB should appear as above.

## Opening Project in Quartus
To open the project in Quartus, from the top menu, select File -> ...

## Compiling Project





## Programming FPGA
The compiled project outputs are not included in the Github repo for this project.
After generating them through compilation, as described above, one can program the FPGA.
The compilation process generates both a *.sof (SRAM object file) and a *.pof (programmer object file).
The *.sof file lives in SRAM rather than flash, so it is erased when the reader is powered down.
Therefore, we will focus on programming the *.pof file into the reader FPGA.

![Quartus Open Programmer](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/FPGA_Programming/Quartus_open_programmer.png)
- If one is using Quartus Prime Lite, open the Programmer via the tools menu as shown above.

![Quartus Opened Programmer](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/FPGA_Programming/Quartus_opened_programmer.png)
- The Programmer tool appears as in the window above.
- It probably won't have the file shown in the figure above, however.
- First, perform Hardware Setup by clicking said button in the upper left of the window above.

![Quartus Programmer HW Setup 1](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/FPGA_Programming/Quartus_programmer_hw_setup.png)
- The Hardware Setup window should open as shown above.
- One should see the USB Blaster II in "Available Hardware Items".
- Double click "USB Blaster II". Do not click the "Add Hardware" button. 

![Quartus Programmer HW Setup 2](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/FPGA_Programming/Quartus_programmer_hw_setup_after_2x_click_usbb.png)
- After double clicking, one should see USB Blaster II shown in "Currently Selected Hardware" as shown above.
- Close the Hardware Setup window.

![Quartus Programmer After HW Setup](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/FPGA_Programming/Quartus_programmer_after_hw_setup.png)
- USB Blaster II should now be shown in the panel near the top of the Programmer window as shown above.
- Next, one will press the "Add File" button.

![Quartus Programmer Add File](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/FPGA_Programming/Quartus_programmer_add_file.png)
- In the "Select Programming File" window, select the *.pof file of interest.
- This file should be in the automatically generated "output_files" directory in the "quartus_project" directory downloaded from the repo.
- Do not select any *.sof files.
- Click the "Open" button.

![Quartus Delete SOF](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/FPGA_Programming/Quartus_programmer_after_add_file_delete_sof.png)
- If any undesired files show up or are present in the programmer window, delete them as shown above.
- One can also do this before adding the *.pof file.

![Quartus Set POF Options](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/FPGA_Programming/Quartus_programmer_after_add_file_sel_pof_options.png)
- Make sure that the correct *.pof file is shown in the file listing.
- There are lots of boxes that can be checked.
- Make sure that the Program/Configure and Verify actions are checked for all memory regions as shown above.

![Quartus Press Start](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/FPGA_Programming/Quartus_programmer_after_add_file_press_start.png)
- One should be ready to program the FPGA flash memory now.
- Press the "Start" button near the upper left of the Programmer window.

![Quartus Programmer Success](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/FPGA_Programming/Quartus_programmer_success.png)
- If everything is set up correctly, the FPGA should program.
- One will see a 100% Success indicator in the upper right of the window, as shown above.
- <b>Power-on reset the reader after this and before trying to use it.</b>


