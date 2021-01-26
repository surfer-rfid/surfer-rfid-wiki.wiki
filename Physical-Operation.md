# Physical Operation

Once all of the required materials are gathered for the S.U.R.F.E.R. project, perform the following steps in order.
While it may not be strictly necessary to follow these steps in the precise order given below, this procedure has 
been successfully followed for quite some time without having damaged the S.U.R.F.E.R. reader.

The instructions below assume the use of a benchtop power supply. 
At the end of these instructions, some notes on how to operate the reader with a 5V wall wart are included.

<b>1. Bench Top Power Supply (do nothing for the 5V wall wart at the moment).</b>
  - Connect the negative terminal to the earth ground with a small wire if it isn't connected already, internally or otherwise.
  - The S.U.R.F.E.R. developers prefer placing a large electrolytic capacitor across the power supply terminals to remove low frequency noise.
  - Have it connected to the same power strip that the host computer that you will use for programming so that very large ground loops do not form.
  - If the bench top power supply, turn it on, set the output voltage to 5V, the current limit to 2A, and then disable the output.

<b>2. Assemble the Banana-BNC adapter and the USB-BNC adapter and plug the resulting assembly into the Power Supply.</b>
  - Make sure that the "GND" terminal of the two-pin Banana adapter is plugged into the power supply negative terminal.
  - Temporarily enable the power supply output and check that 5V is on the USB 5V pin. Then disable the power supply output.

<b>3. Assemble the 6" Coaxial Cable, SMA F-F adapter, and antenna.</b>
  - In addition to the torque wrench, you may need another fixed wrench to hold the SMA F-F adapter in place while torqueing the coaxial cable to it.

<b>4. Torque the other end of the 6" Coaxial Cable to a S.U.R.F.E.R. Antenna Port.</b>
  - In addition to the torque wrench, you may need another fixed wrench to hold the Antenna Port SMA connector in place while torqueing the coaxial cable to it.
  - Make sure that if a dipole antenna is used, it is in line with the expected orientation of the RFID tags to be used.

<b>5. If one of the Antenna Ports is not to be used, torque a 50 Ohm load onto it.</b>

<b>6. Plug the USB Micro-B connector into the reader USB Micro-B receptacle.</b>
  - The power supply output should still be disabled at this point.

<b>7. Connect the J-Link programmer and the 4-wire cable to the J-Link adapter board.</b>
  - The J-Link should not be connected to the computer yet.

<b>8. Connect the 4-wire cable to the reader 4-wire MCU Programming Port.</b>
  - MAKE SURE THAT POWER/GROUND PINS ARE CORRECTLY CONNECTED.

<b>9. Connect the Altera/Intel USB Blaster II to the FPGA JTAG Programming Port.</b>

<b>10. Plug the J-Link programmer and USB Blaster II into the host computer.</b>
  - Make sure that the host computer is plugged into the same power strip as the benchtop power supply.

<b>11. Double check everything.</b>

<b>12. Enable the benchtop power supply output.</b>
 - You should see something like the picture below in which an orange and yellow LED on the reader light up.
 - Power supply reports a 50-60mA draw.

![Power Supply after reader Power On Reset.](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/Physical_Operation/After_PowerOnReset.JPG)

## Operation with a 5V USB Micro-B Wall Wart

The S.U.R.F.E.R. reader has in the past been demonstrated with a 5V USB Micro-B Wall Wart.
The wall wart needs to be able to supply more than 2A of current.
Instructions similar to the above should be followed, but we would recommend connecting the
wall wart to the S.U.R.F.E.R. first and connect the wall wart to the wall electrical outlet after
everything else is done. Whatever one does, we would recommend plugging the wall wart
into the same outlet being used by the programming computer into which the J-Link and USB Blaster
are plugged.

The S.U.R.F.E.R. has not been tested with a wall wart and programming peripherals before.


