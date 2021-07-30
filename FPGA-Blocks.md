# FPGA Blocks
This page discusses some of the digital circuit blocks (blocks as in blocks of a block diagram) found in the FPGA.  
This page won't cover every digital circuit block, but is intended to provide enough information for a knowledgeable
digital signal processing (DSP) practitioner to navigate the Verilog source files substantially more quickly than otherwise.
More information regarding these blocks can be found in the [Publications](https://github.com/surfer-rfid/surfer-rfid-wiki/wiki/Publications-Whitepapers-Presentations) section of this wiki.
Note that the Verilog FPGA source code for the S.U.R.F.E.R. project is located [here](https://github.com/surfer-rfid/FPGA).

## Transmit Leakage Cancellation

### Algorithm
<img align="right" src ="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/FPGA_Blocks/TXAlgorithmFlowchartFolded032018.png" alt="TX Cancellation Algorithm" width=50%> 

The transmit leakage cancellation algorithm is a modified gradient descent algorithm. Its goal is to minimize transmit (TX) leakage at the RX input of the I/Q radio transceiver RF ASIC. However, it only has access to digital baseband signals in the FPGA. Fortunately, since in UHF RFID the TX leakage is at the same frequency as the RX downconverter LO frequency, the receiver downconverts the TX leakage directly to DC baseband. Since the UHF RFID backscatter signal of interest is centered around 187.5kHz, it can readily be separated from the TX leakage using the filters in blocks (3) and (4) [here](https://github.com/surfer-rfid/surfer-rfid-wiki/wiki/FPGA-Architecture). The magnitude of the error signal is estimated using the technique described [here](https://dspguru.com/dsp/tricks/magnitude-estimator/). The modified gradient descent algorithm is run separately on each of the two capacitors of the tunable matching network described [here](https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/pdfs/TMN_RFID2018_ONLINE.pdf) in order to save hardware. The diagram to the right largely depicts the portion of the algorithm run on one of these capacitors.  
 
In order to save FPGA hardware, the exact algorithm used doesn't run a true gradient descent. Rather, what it does is takes a delta step proportional to the current error (transmit leakage magnitude) and if that step reduces the error, it is retained. If it does not, a step of the opposite sign is taken instead. If that step reduces the error, it is retained. Otherwise, no step is retained. In this fashion, the algorithm finds the sign of each gradient component separately. Instead of the step magnitude consisting of the error gradient, it just consists of the error. In this fashion, as the error is driven to zero, so is the step size for both capacitors. Furthermore, the algorithm takes larger steps when the error is large and is hence further away from the solution and takes smaller steps when the error is small and hence closer to the solution. In this fashion, the algorithm converges relatively quickly.

This algorithm has a few features beyond the algorithm described above that allow it to function properly in a practical, nonideal radio system.  

 * Automatically adjusts RF ASIC LNA gain as a function of downconverted transmit leakage.
 * Automatically adjusts representation of received TX leakage as a function of LNA gain.
 * Performs only minimal algorithmic steps at the highest gain setting to prevent large steps from potentially saturating the receiver.
 * Turns off steps if TX leakage is below a given threshold to avoid noisy chatter.
 * Runs a "fail counter" in which the algorithmic step will be doubled if the system thinks it finds itself in a local minimum.
    * This happens when the error magnitude is large but the error gradient is near-zero.

<br clear="right"/>

---

### Hardware Implementation
<img align="right" src ="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/FPGA_Blocks/TXCancelHW031718.png" alt="TX Cancellation Hardware Depiction" width=50%> 

A diagram showing the FPGA resource implementation of the Transmit Leakage Cancellation is to the right. Note that despite the long flow chart, the hardware itself isn't that complicated. It does, however, use about half of the DSP multipliers on the FPGA. The signal path starts at the top left, then proceeds counterclockwise to the right and then back to the bottom left. From the inputs, moving counterclockwise, the depicted hardware represents:  

* Taking the absolute value of the low-pass filter complex outputs.
* Estimating the magnitude of the complex baseband signal.
* Adjusting the magnitude of the complex baseband signal to compensate for the gain of the radio RX LNA.
* Evaluating whether transmit leakage has gotten better or worse since the last step.
* Evaluating the current magnitude of transmit leakage by sorting it into different bins.
* Flipping the sign of the scaled error magnitude. This is critical in order to correctly recover the sign in the gradient descent step.
* Adding the scaled transmit leakage "error" with respect to a given capacitor to the existing capacitor state value.

<br clear="right"/>

---

## Clock and Data Recovery
<img align="right" src ="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/FPGA_Blocks/CDRTopLevel040718.png" alt="Clock and Data Recovery Top Level" width=50%> 


Probably the most complicated subsystem in the FPGA is the clock and data recovery circuit, shown to the right.
I and Q data from the bandpass channel filters enter from the left to a series of multiplexers.
The multiplexers are in place because the FPGA doesn't have sufficient resources to run clock and data recovery on both I and Q data at the same time.
Therefore, the "EVAL I" signal routes either I data or Q data to the clock recovery circuit and the main path of the data recovery circuit.
This "EVAL I" signal comes from an SPI register set by the use_i() function in the MCU firmware.
The idea here is that both I and Q outputs can be evaluated sequentially in time faster than the phase of the received tag signal can change substantially, reducing the reader tag read rate, but permitting the use of a very cheap FPGA.

The clock recovery block operates at a nominal oversampling ratio of 12, itself running off of a 4.5MHz clock.
The clock to be recovered is the 2x the Miller subcarrier of the UHF RFID tag, the latter of which is set to be 187.5kHz +/- 12% by the reader transmit commands.
The clock recovery block can't recover the Miller subcarrier directly since it thinks each edge change in the received waveform is a data boundary.
Therefore, it recovers 2x of this value, which is 375kHz +/- 12%.

<br clear="right"/>

---

### Clock Recovery
<img src ="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/FPGA_Blocks/CRTopLevel121717.png" alt="Clock Recovery Hardware Depiction">

<img align="right" src ="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/FPGA_Blocks/QuadraturePhases.png" alt="Clock Recovery 4-Phase Separation" width=30%> 

The clock recovery circuit in the S.U.R.F.E.R. is a phase- and frequency-locked loop as shown above, operating at an OSR of 12. It runs at a clock frequency of 4.5MHz while attempting to lock onto "data" which is clocked at 187.5kHz*2=375kHz. These "data" are the chips from the UHF RFID Miller modulation and a new chip occurs . The loop drives a counter which cycles between values of 1 and "period". The loop sets "period" every cycle to be a number between 10 and 14 to most closely match the incoming data over the time scale of the loop bandwidth. A four-quadrant frequency detector is utilized, requiring the generation of four output phases from the counter. Each "phase" signal is a pulse indicating that a given time step indicates a particular time interval boundary. The main period pulse drives the data recovery circuit, as described below. Since the OSR is relatively low, the actual period, which is fractional, is time-averaged using a sigma-delta modulator. Zero-crossing detection is done with a simple comparison, as hysteresis was not found to help the clock recovery system perform better. 

<br clear="right"/>

---

### Data Recovery State Machine
<img align="right" src ="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/FPGA_Blocks/DRStateDiagram020718.png" alt="Data Recovery State Machine" width=50%> 

The S.U.R.F.E.R. data recovery system is by far the most complicated subsystem in the FPGA. Therefore, it's best to describe the operation of the data recovery system in small pieces before moving to the whole system. Shown to the right is the state machine of the data recovery system. 
* In between radio receive operations, the state machine sits in the "DONE" state. 
* When it receives a "go" signal from the FPGA Radio FSM (which itself requires an MCU acknowledge), it transitions to the "RESET" state, where the data recovery system is quickly reset, then transitions to the "IDLE" state. 
* In the "IDLE" state, the data recovery system waits for a pilot signal to be returned from the RFID tag. 
* Once an integrated received pilot signal exceeds a threshold, the "LOCKED" state is entered, meaning that the clock recovery system must have locked onto the incoming data stream for this event to have occurred. 
* In the "LOCKED" state, the data recovery system measures the pilot signal slope over a short time interval and confirms that it is sufficiently large to be a real pilot signal. 
* After this confirmation, the system enters the "SYNC" state, where symbol synchronization is achieved with the EPC Gen 2 packet preamble.
* After the preamble is finished, the system enters the "PACKET" state and attempts to decode the packet.
* Upon successfully decoding the packet or encountering an error, the data recovery system stores its results in SRAM, returns control to the Radio FSM, and enters the "DONE" state.

<br clear="right"/>

---

### Data Recovery Idle and Locked States

<img align="right" src ="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/FPGA_Blocks/BLFCorrelationDiagramVertical.png" alt="Data Recovery Correlation Depiction" width=30%> 

The figure to the right shows that the pilot tone and preamble are detected in the data recovery circuit using a correlation operation. The data recovery input is multiplied by the clock recovery output and the result integrated. Since noise at the input of the data recovery circuit is roughly uncorrelated with the clock recovery output square wave, the output of the entire correlator is just more noise. However, if the clock recovery circuit has locked onto the pilot tone in the "IDLE" state, then the pilot tone and clock recovery outputs will be highly correlated and the correlator output will begin increasing or decreasing. This increase or decrease can be detected and used to infer the presence of the pilot tone. Similarly, when Miller-modulated data passes through the correlator, peaks will occur at phase changes in the data symbol. These peaks can be used to infer the symbol timing of the tag's backscattered response during the "SYNC" state.

<br clear="right"/>

<img align="right" src ="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/FPGA_Blocks/IdleLockedSlopeDiagram020818.png" alt="Data Recovery Thresholds" width=50%> 

The diagram to the right depicts operation of the data recovery circuit in the "LOCKED" mode of operation. Here, the correlator circuit is still used to produce a ramp related to the input signal. In this case, the slope of the correlator output is measured and used to confirm whether a legitimate UHF RFID backscatter signal is indeed present.

<br clear="right"/>

---

### Data Recovery Sync State

<img align="right" src ="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/FPGA_Blocks/AcquireSlopeDiagramCounter.png" alt="Sync State General Depiction" width=50%> 

The data recovery "SYNC" state looks for and aligns to the packet preamble by measuring the number of "chips" in between peaks of the correlator output. In this case, as elsewhere, "chips" refers to subtransitions of the received signal that occur within a data symbol. Since the S.U.R.F.E.R. project operates with tag backscatter Miller modulation with M=8, there are 16 chips per data symbol. The pilot data sequence in UHF RFID EPC Gen 2 is "010111". This data sequence translates into a sequence of peak delays of 32, 16, and 16 chips.

<br clear="right"/>

<img align="right" src ="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/FPGA_Blocks/AcquireSlopeDiagramCounterZoom1.png" alt="Sync State General Depiction-Zoom1" width=30%> 

In addition to looking for delays between peaks, the data recovery circuit also runs a modulo-16 symbol counter which it uses to keep track of symbol boundaries. It determines the most likely counter value at which the peaks occur and then adds 7-modulo-16 in order to find the symbol counter value at which the symbol boundary lies. During the "PACKET" phase, this symbol counter value is subsequently used to start and stop integration of the symbol currently being received.

<br clear="right"/>

<img align="right" src ="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/FPGA_Blocks/AcquireSlopeGlitchFiltering.png" alt="Sync State General Depiction with Glitch Filtering" width=50%> 

One potential issue with such a simple peak-detecting scheme is that noise creates a number of small peaks within the waveform. In order to filter these peaks out, the peak detection system only shifts peak space results into a shift register if they exceed a value of 3. If they do not exceed this value, the peak spacings continue to be integrated. Once the shift register reads [32(+/- 2) 16(+/- 2) 16(+/- 2)], the synchronization process is deemed complete, and the data recovery state machine transitions to the "PACKET" state.

<br clear="right"/>

---

### Data Recovery Packet State

<img align="right" src ="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/FPGA_Blocks/BitDecisionSlopeDiagram020718.png" alt="Data Recovery Packet State Depiction" width=50%> 

To the right is a depiction of the data recovery operation during the "PACKET" state. In order to simplify the design, the incoming signal waveform is integrated, then compared to zero and dumped every half symbol period. The result from each half-period is XORED with the result of the other half period. The result of the XOR operation is the recovered data bit. While integrating over the entire symbol period would in principle provide a higher signal to noise ratio, doing so would be meaningfully more resource intensive, and at any rate the sensitivity of the system is dominated by the clock recovery circuit.

<br clear="right"/>

---

### Data Recovery Hardware Implementation

<img src ="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/FPGA_Blocks/DataRecovery020318.png" alt="Data Recovery Hardware Implementation" width=100%> 

A depiction of the complete data recovery circuit is shown above. There are quite a few features and caveats that have not yet been discussed above.

* Bit decisions and slope detections only operate on the I or Q input at any given time in order to save FPGA resources.
    * In order to detect an RFID tag, the reader must interrogate it twice and subsequently search for a response on the I and Q channels.
* Since the output of the clock recovery circuit is a pulse, a square wave generation circuit is included with which to multiply the input signal as part of the correlation operation.
* Although bit decisions and slope detection only operate on I or Q, both the I and Q signals are integrated over the course of packet reception in order to get an RSSI and phase estimate of the received signal. This information can be used to make ranging estimates and tag obstruction inferences.
* A CRC check is performed on the received signal to notify the Radio FSM whether the packet was correctly received or not.
* RN16 and HANDLE information is cached in local registers so that it can immediately be used by the transmit generation (TX GEN) circuitry.
* All relevant information from the received signal is dumped to SRAM so that the MCU can examine it after the complete reader-tag interaction is complete.

---

### Transmit Baseband Waveform Generator

<img align="right" src ="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/FPGA_Blocks/TXGen.png" alt="Transmit Baseband Waveform Generator" width=50%> 

The transmit baseband waveform generator, also known as the "TXGEN" circuit, generates the baseband reader command to be send to the DACs and upconverted in the I/Q radio transceiver. The TXGEN is a simple FSM which reads a series of opcodes from an SRAM based on the reader command to be sent to the tag. The FSM drives a digital multiplexer which can select one of many inputs:
* The RN16 or HANDLE registers from the data recovery circuit.
* A CRC16 of all of the data 1's and 0's that have been output for the given command.
* 1 and 0 data, having been encoded as opcodes.
* 1 and 0 data XORED with the received RN16.

The output of the mux is either a binary datum or a command. Both are translated to up/down counter values which are fed to an up/down counter. The 1's and 0's output from this counter draw out the amplitude of the command waveform at baseband and are sent to the TX SDM for upsampling and signal translation.

<br clear="right"/>

<img align="right" src ="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/FPGA_Blocks/Opcode_Table.png" alt="Transmit Baseband Opcode Table" width=50%> 

The opcodes used by the TXGEN circuit are shown to the right. They represent the fundamental operations in constructing an EPC Gen 2 UHF RFID reader-to-tag command waveform.

* "TXCW" generates a CW tone to permit the transmit leakage algorithm to converge.
* The "BEGIN" commands shape the waveform at the very beginning of a packet.
* "DUMMY ZERO", "RTCAL", and "TRCAL" generate waveform segments present in the reader preamble or frame-sync.
* "BEGIN IMMED" is currently not being used and can be replaced with something else.

The rest of the opcodes should be fairly self-explanatory.

<br clear="right"/>

---

### Sigma-Delta Modulator

<img src ="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/FPGA_Blocks/SDMTopLevel031618.png" alt="Sigma-Delta Modulator Hardware" width=100%> 

<img align="right" src ="https://github.com/surfer-rfid/surfer-rfid-wiki/blob/main/assets/images/FPGA_Blocks/SimSDMCWOutput031818.png" alt="Sigma-Delta Modulator Simulation PSD" width=50%> 

The sigma-delta modulator shown above translates the TX GEN output to something that can be used by the SX1257 I/Q radio transceiver ASIC TX chain. It's a third-order modulator with a zero at the tag backscatter link frequency of 187.5kHz in order to minimize high-pass sigma-delta noise that could raise the noise floor around the desired signal. Offset compensation for the SX1257 DACs is also applied here, as is LFSR dither which whitens the sigma-delta high-pass noise.

<br clear="right"/>

---