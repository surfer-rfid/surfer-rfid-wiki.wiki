# MCU Programming

## Prior to Programming
The following needs to be done on the programming computer prior to developing with the source or flashing the S.U.R.F.E.R. MCU.
In the past, this was done on an Intel NUC running Ubuntu 16.04 LTS.
Note that the MCU Firmware source code for the S.U.R.F.E.R. project is located [here](https://github.com/surfer-rfid/MCU-Firmware).

- Install Eclipse for C/C++. In the past, we have used neon.3 for this purpose.
- Install JLINK drivers. **In the past, we used JLINK version 6.10i.** Newer versions may have errors.
- Follow the Nordic Semiconductor [tutorial](https://devzone.nordicsemi.com/nordic/nordic-blog/b/blog/posts/development-with-gcc-and-eclipse) for setting up Eclipse for Nordic Semiconductor SDK.
- Immediately prior to programming, hook up the S.U.R.F.E.R. to a power supply and the J-Link programmer as described [here](https://github.com/surfer-rfid/surfer-rfid-wiki/wiki/Physical-Operation).

A detail of how the J-Link 10-pin (9-pin in some cases) to 4-pin adapter connects to the S.U.R.F.E.R. PCB is shown below.
Note that in the figure below, the purple wire is "GND".

![Detail of 4-wire MCU Programming Interface Hook-up](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/MCU_Programming/Connecting_Reader_To_JLINK_012421.png)

## Installing GNU ARM Toolchain

![Installing GNU ARM Toolchain](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/MCU_Programming/install-gnu-arm.png)

This section assumes that code development and programming is taking place from a computer running Linux.
We're sure there's a way to do it on Windows, too, but don't have the procedure to write down here.

- First, install the GNU ARM toolchain via repository.
- Follow the instructions [here](https://launchpad.net/~team-gcc-arm-embedded/+archive/ubuntu/ppa) and [here](http://marksolters.com/programming/2016/06/22/arm-toolchain-16-04.html).
  - Read the comments section on the latter link prior to following the instructions on the main page.
  - The instructions at the two links are roughly the same.
- After installation, run the commands in the figure shown above.
- NOTE: **We used gcc-arm-none-eabi version 7.3.1.** Newer versions may result in compilation errors.

## Programming the Nordic SoftDevice onto the MCU.
The Nordic Semiconductor combo Bluetooth LE/MCU requires something called a SoftDevice to be loaded onto the MCU prior to loading the hex image of the compiled application code. For some reason, we were never able to get to get the SoftDevice loaded through Eclipse, so it needs to be done manually.

1. First, connect the reader and power it on as described [here](https://github.com/surfer-rfid/surfer-rfid-wiki/wiki/Physical-Operation).
2. Navigate to the cloned MCU-Firmware repo and go into the components/softdevice/s110/hex folder.
3. At the Linux command prompt, type: `nrfjprog --program ../components/softdevice/s110/hex/s110_nrf51_8.0.0_softdevice.hex -f nrf51 --chiperase`
4. Then type: `nrfjprog --reset`.
5. The softdevice should be loaded onto the MCU at this point and Eclipse can be used to program application code onto this particular MCU from here on out.

## Importing the Project Into Eclipse

![Importing project into Eclipse #1](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/MCU_Programming/eclipse_import_project_1.png)

1. Load the firmware project into Eclipse by navigating from the top menu -> File -> Open Project from File System.
2. The window shown above should pop up.
3. Press the "Directory" button.

![Importing project into Eclipse #1](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/MCU_Programming/eclipse_import_project_2.png)

4. After pressing the "Directory" button, the window above should be displayed.
5. Select the "armgcc" directory in this window.
6. Press "OK" and "Finish" to go back through all of the windows.

## Compiling Code and Flashing the MCU

![Eclipse Debug Perspective](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/MCU_Programming/eclipse_1.png)
- Shown above is the Eclipse window with the Debug perspective open.
- Programming usually starts with the Eclipse window looking like this.
- One should build the project prior to programming to check for errors.

![Enter Eclipse Debug Configuration](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/MCU_Programming/eclipse_2.png)
- To start programming, select Run -> Debug Configurations from the top menu.
- Note: there may be other ways to do the programming, but this is the one that has been used in the past for this project.

![Click Debugger Tab](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/MCU_Programming/eclipse_3_debug1.png)
- The 'Main' tab of the window that opens up should look like this.
- Next, click the 'Debugger' tab.

![Set Debugger Options](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/MCU_Programming/eclipse_3_debug2.png)
- Check to see that the 'Debugger' tab window is filled out as above.
- Then press the 'Debug' button. The project should be rebuilt and the code should be loaded onto the MCU flash memory.

![Within Debug Mode](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/MCU_Programming/eclipse_4.png)
- Build and flash status will show up in the area in the yellow rectangle.
- One should be able to stop the programming procedure by pressing the stop button in the red rectangle.
- However, we've always pressed the play button in the green rectangle here.

![Stopping Debug Mode](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/MCU_Programming/eclipse_5.png)
- This window shows the screen after hitting the play button.
- The code should execute at this point.
- Just stop the code execution by hitting the stop button in the red rectangle if debugging isn't being performed here.

![Flashing and Debug Done](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/MCU_Programming/eclipse_6.png)
- When done, the Eclipse window should look like this (above).
- Power-cycle the reader before attempting to operate it again.
