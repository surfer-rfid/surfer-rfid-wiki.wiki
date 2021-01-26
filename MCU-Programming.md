# MCU Programming

## Prior to Programming
The following needs to be done on the programming computer prior to developing with the source or flashing the S.U.R.F.E.R. MCU.
In the past, this was done on an Intel NUC running Ubuntu 16.04 LTS.

- Install Eclipse for C/C++. In the past, we have used neon.3 for this purpose.
- Install JLINK drivers.
- Follow the Nordic Semiconductor [tutorial](https://devzone.nordicsemi.com/nordic/nordic-blog/b/blog/posts/development-with-gcc-and-eclipse) for setting up Eclipse for Nordic Semiconductor SDK.
- Immediately prior to programming, hook up the S.U.R.F.E.R. to a power supply and the J-Link programmer as described [here](https://github.com/surfer-rfid/surfer-rfid-wiki/wiki/Physical-Operation).

A detail of how the J-Link 10-pin (9-pin in some cases) to 4-pin adapter connects to the S.U.R.F.E.R. PCB is shown below.
Note that in the figure below, the purple wire is "GND".

![Detail of 4-wire MCU Programming Interface Hook-up](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/MCU_Programming/Connecting_Reader_To_JLINK_012421.png)