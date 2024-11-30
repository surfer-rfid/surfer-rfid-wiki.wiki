# News

This page discusses news related to the S.U.R.F.E.R. project.

- 01-24-2021: Transfer of design materials and documentation to GitHub begins.
Currently, this is a work in progress!
- 07-27-2021: Proof version of IEEE Microwave Magazine Article is uploaded!
- 07-27-2021: Links to source code embedded more frequently in Wiki text.
- 07-30-2021: Documentation of FPGA Blocks is added! Additional information is included in the [Publications](https://github.com/surfer-rfid/surfer-rfid-wiki/wiki/Publications-Whitepapers-Presentations).
- 09-09-2021: Added Verilog testbenches in the FPGA-Test repository, a map of all of the code involved with testing, and additional verilog code in the FPGA repository required for testing. We still need to add MATLAB/Octave test file generation, though.
- 09-18-2021: Added register map here: https://github.com/surfer-rfid/surfer-rfid-wiki/wiki/FPGA-SPI-And-Register-Map. Also uploaded *.dat output files from Matlab/Octave modeling that are required for the Verilog testbenches to run.
- 09-21-2021: Completed upload of MATLAB/Octave modeling and test file generation code to the Matlab-Octave-Test repository.
- 04-08-2024: Set C67 to DNI in Schematics/Layout. This was set to DNI in the BOM but should have also been DNI in the schematics/layout. Setting C67 to DNI or a small value is important for the SX1257 DAC autocalibration routine to successfully complete.
- 11-29-2024: Set C126 to 1nF in Schematics/Layout. This was set to 1nF in the BOM but should have also been 1nF in the schematics/layout. Setting C126 to a small value is important for the SX1257 DAC autocalibration routine to successfully complete. C126 should not be DNI as it does need to filter out noise on the power sensor output line.