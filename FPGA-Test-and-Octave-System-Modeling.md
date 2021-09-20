# FPGA Test and MATLAB/Octave System Modeling
This page discusses the FPGA Verilog Test Code and the MATLAB/Octave system modeling that are used to ensure proper operation of the S.U.R.F.E.R. RFID reader prior to real-world testing. 
The relationships between all of the files in the test suite are shown in the diagram below.
Further discussion of the test suite continues in the diagram below.

Please note that minor changes were made to the FPGA source code during the course of debugging and feature addition that did not require going back to the simulation testbenches in order to obtain confidence about the changes.
Unfortunately at the moment, we don't have time to update the testbenches to be fully compliant with the FPGA source code as it exists now.
However, we are providing these testbenches and simulation modeling files in the hopes that they will be helpful to those who choose to continue this project in earnest.

<img align="right" src ="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/FPGA_Testing/TestHierarchyVertical082821-Temp.png" alt="Verilog Testing and MATLAB Modeling File Relationships" width=100%>


<br clear="right"/>

---

## FPGA Test Files
The FPGA Test files are located in the [FPGA-Test](https://github.com/surfer-rfid/FPGA-Test) repository.
There are 5 subfolders of the repository:
  * modelsim_do_files: Each one of these Mentor ModelSim *.do files corresponds to a particular test. The top level verilog file for each test is of the same name but with a *.v extension. These files, along with their corresponding *.v files, are listed in the black-bordered boxes in the "VERILOG SIMULATION FILES" column of the above diagram.
  * verilog_test_modules: The top level Verilog test modules for simulation. Each one corresponds to a *.do file in the "modelsim_do_files" folder.
  * test_rfid_top_subtasks: Contains subtasks related to loading the FPGA SRAMs over SPI and bus function models (BFMs) of system elements not included in the FPGA, such as the SX1257 I/Q transceiver receiver and transmitter, the tunable microwave network, and the RFID tag.
  * test_tx_gen_checker_subtasks: Contains a set of subtasks involved with checking the correct output of the TX GEN block.
  * test_tx_gen_substasks: Contains a set of subtasks involved with loading the radio SRAM directly (i.e. not over SPI).

---

## A Note about Relative File Paths in the Verilog Testbenches

The relative file names in all of the repositories should be consistent provided that the repositories are all pulled to local folders on one's machine at the same level of the file hierarchy. One will need to ensure that the Mentor ModelSim software considers its home simulation directory to be three levels below the level of the file hierarchy at which the repository folders sit. If this all sounds confusing, how to position the ModelSIm simulation directory should be self-evident after examining the FPGA-Test files.


