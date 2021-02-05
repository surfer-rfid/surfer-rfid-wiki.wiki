# Features

This page contains a brief list of features supported by the S.U.R.F.E.R. reader as of 01/25/2021.

- Search.
    - Searches for a single UHF RFID tag (e.g. with Query Q = 0) for a user iDevice-specified EPC mask.

- Inventory.
    - Inventories all tags in reader range meeting a user iDevice-specified EPC mask.

- Program.
    - Robustly programs tags with a user iDevice-specified EPC mask with another user iDevice-specified EPC mask.
This feature is more robust than previous demonstrations with a hardware retry feature.

- Kill.
    - Kills tags. Also programs the tag kill password prior to killing tags.

- Track.
    - Repeatedly queries a group of up to 16 tags using a user iDevice-specified EPC mask.

- App. Specified / Last Inventoried
    - Sets the target tag mask to either the one that's application specified or to the last inventoried tag.
This can save time entering a new tag EPC by hand if there is only one tag in the reader's range and one
just wants to inventory it and track, program, or kill it.

- RSSI Computation.
    - Shows the returned RF backscatter power from the tag.

- PDOA (Phase Difference of Arrival).
    - This function is implemented but hasn't been shown to work reliably. More debugging is required.
    - Currently, an external calibration tag is required for this feature to work.
    - PDOA results are reported for "Search" and "Track" operations.

- Autocalibration of TX DACs.
    - The radio transceiver I/Q DACs need to be calibrated in order to meet UHF RFID EPC Gen 2 
requirements. Previously this was done by programming calibration values into the FPGA by hand.
Now this is done automatically using the onboard power detector at the power amplifier (PA)
output and a host of other firmware and FPGA changes to the design.

- Frequency Hopping
    - Frequency hopping is now enabled, although this degrades performance somewhat, as the 
transmit leakage calibration needs to reconverge on each frequency hop.

- Antenna diversity
    - Two antenna ports to which antennas can be connected.

- Read rate
    - While tag EPC read rate over Bluetooth LE is about 2.5 tags/second, the S.U.R.F.E.R. platform has been
shown to read tags at a rate up to 75 reads/second if only one tag is being tracked at a given time.

