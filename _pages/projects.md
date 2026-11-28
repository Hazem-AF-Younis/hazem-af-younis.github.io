---
layout: archive
title: "Projects"
permalink: /projects/
author_profile: true
redirect_from:
  - /course-projects/
---

Engineering design projects first, then smaller projects from my coursework at UT Dallas, UW–Platteville and UW–Fox Valley, grouped by area. My research is on the [Research](/research/) page.

## Design projects
* **Microcoded CPU:** an 8-bit CPU with microsequencer control, built on a four-person team in Verilog and demonstrated on an Altera DE2 FPGA board.
* **FPGA video game:** a maze-chase game on an Altera DE2 board with 640×480 VGA output, written in VHDL and Verilog.
* **Hardware/software co-design:** greatest common divisor, Ackermann, and k-nearest-neighbor designs built with high-level synthesis on a Zynq FPGA board, comparing hardware and software timing.
* **Railway crossing controller:** a Mealy state machine in Verilog with an asynchronous reset and a self-checking testbench, shown below.

### Railway crossing controller

A four-state Mealy machine that closes a crossing gate and runs the warning flasher as a train passes from either direction. Three track sensors, one on the crossing and one on each side, tell it where the train is. I first built this as a graduate course project and re-implemented it here.

<figure style="margin: 0.5em 0 1em;">
<img src="/images/railway-state-diagram.png" alt="State diagram with four states in a ring. FAR goes to APPROACHING when a train is detected, closing the gate. APPROACHING goes to IN_CROSSING when the train is on the crossing. IN_CROSSING goes to LEAVING when the crossing clears. LEAVING goes back to FAR when all sensors are clear. The gate is closed in APPROACHING and IN_CROSSING and open in FAR and LEAVING. Reset returns the machine to FAR." style="max-width:100%;">
<figcaption style="font-size:0.8em;">State diagram. Edge labels show sensors / gate and flasher.</figcaption>
</figure>

Two design points:

* **Why Mealy.** In FAR, the outputs depend on the sensors directly, so the gate starts closing in the same clock cycle the train is detected, one cycle sooner than a Moore machine.
* **Why LEAVING is its own state.** An occupied outer sensor means "close the gate" for an arriving train but "do nothing" for the tail of a departing one. The sensors look the same in both cases; only the state tells them apart.

<figure style="margin: 0.5em 0 1em;">
<img src="/images/railway-waveform.png" alt="Simulation waveform of an eastbound train. The gate and flasher turn on at 16 nanoseconds, in the same clock cycle the west sensor rises and before the state leaves FAR. They turn off at 85 nanoseconds when the state becomes LEAVING, while the east sensor is still high." style="max-width:100%;">
<figcaption style="font-size:0.8em;">Simulation of an eastbound train. The gate closes in the same cycle the train is detected and reopens once the crossing is clear.</figcaption>
</figure>

The testbench walks a train through every position from both directions, then resets the machine mid-crossing, checking the outputs and state at each step. Code: [controller](/files/railway-crossing/railway_crossing.v) and [testbench](/files/railway-crossing/railway_crossing_tb.v).

## Course projects
### Machine learning
* **ID3 decision tree from scratch** (2020). Built a decision tree classifier without machine learning libraries: entropy and information gain to choose each split, recursive tree construction, test-error evaluation, and a GraphViz drawing of the learned tree.
* **Polynomial and radial basis function regression** (2020). Fit a noisy sinusoid two ways, with least-squares polynomial regression (Vandermonde matrices) and ridge regression on radial basis features, and compared training, validation, and test error as model complexity grew.
* **SVM and k-nearest neighbors comparison** (2020). Studied how the C and gamma settings of a radial-basis-kernel support vector machine trade training error against validation error, then compared the tuned model with k-nearest neighbors on the same data.
* **Spam classification** (2020). Implemented Naive Bayes and L2-regularized logistic regression (gradient ascent) on term-frequency features to separate spam from legitimate email, and measured the effect of removing stop words.
* **Predicting a child's height and weight from speech** (2019, team project). For a graduate speech recognition course, a three-person team worked with a children's speech corpus, using Kaldi to time-align phonemes and VoiceSauce to measure formants and other acoustic cues linked to height. My part was researching acoustic cues that could track weight separately from height, and planning separate models for boys' and girls' speech.
* **k-means clustering in MATLAB** (2018, independent study with Dr. Hynek Boril). Wrote a k-means classifier from scratch on simulated two-feature data, with scatter plots and a fitted multivariate normal density, as a first step toward telling male and female voices apart.

### Signal processing
* **Real-time dynamic range compression and noise reduction** (2021). Built an Android app that applies wide dynamic range compression and noise reduction to live audio, then tested how the voice-activity threshold, sound-level threshold, and decision rate change its behavior across recordings made in different noise conditions.
* **IIR and adaptive FIR filters on Android** (2021). Moved MATLAB filter designs into a real-time Android app, compared direct-form and second-order-section IIR filters, and watched how step size and frame size change the convergence of an adaptive (LMS) FIR filter.
* **FFT versus DFT in real time** (2021). Implemented both transforms for live audio on an Android device and measured how frame size and sampling rate change per-frame processing time.

### FPGA and digital design
* **PicoBlaze soft processor on a Spartan-6** (2019). Wrote PicoBlaze assembly for LED patterns and for arithmetic on DIP-switch inputs shown on 7-segment displays, built the design in Xilinx ISE, and verified it with testbenches before loading it on the board.
* **Ackermann function in hardware** (2019). Used high-level synthesis (Vivado HLS) to turn C into an IP block for a Zybo Zynq board, co-simulated the C and register-transfer-level versions, and drove the block from the ARM core over UART.
* **Euclid's greatest common divisor in hardware** (2019). The same hardware/software flow on the Zybo board, comparing hardware and software execution times.
* **Table tennis scorekeeper** (2016, team project). A four-person digital logic project on an Altera DE1 board in Quartus II. Buttons and a switch increment, decrement or clear either player's score. An 8-bit counter holds each score, VHDL blocks drive two seven-segment displays per player, and subtractors and comparators declare a winner once a player has at least 11 points and leads by two.

### Microcontrollers and embedded systems
* **Analog-to-digital conversion and low-power modes on the MSP430** (2019). Configured the 12-bit converter in both polling and interrupt modes, displayed results on an LCD, and confirmed the low-power modes on an oscilloscope.
* **GPIO, interrupts, and an LCD menu on the MSP430** (2019). Built a button-driven menu on the MSP430F5529 board with one button polled and one interrupt-driven, to show the difference between the two.
* **Smart blinds** (2019, team project). Automated window blinds that respond to light, with manual override. I designed the rotary-sensor signal-conditioning circuit, wrote ESP32 firmware that reads the sensors and reports to Microsoft Azure, and handled integration, calibration, and the cost analysis.
* **Metronome on the HCS12** (2017, team project). A five-person final project in HCS12 assembly on a Dragon12-Plus2 board. The user types a tempo from 30 to 220 beats per minute, the program converts the typed characters to a number, and a real-time interrupt sets the tick that flashes the LEDs and sounds the speaker. DIP switches choose between beats per minute and beats per second.

### Circuits
* **Common-emitter amplifier** (2017). Designed a 2N3904 transistor amplifier to a gain and output-swing specification, simulated it, then built and measured it.
* **Full-wave rectifier** (2017). Designed a four-diode bridge rectifier with a smoothing capacitor to a ripple specification; the measured output of 7.76 V was close to the 7.6 V calculated.

### Software
* **Bank account manager** (2017). A C++ program that handles accounts, deposits, withdrawals, and interest across three banks, with password checks and error handling.
* **Inventory manager** (2017). A C++ program that adds, sells, orders, and sorts inventory items and tracks profit, using parallel arrays and selection sort.

### First-year engineering design
* **Passive solar desalination** (2015, team project, UW–Fox Valley). A five-person team built a solar still that turns salt water into drinking water without pumps or power, with a target of at least one cup of clean water from a liter holding 30 grams of salt. A mirror focuses sunlight onto the salt water and a collector catches the condensed water. I led testing: I confirmed the device worked, recorded it on video, and collected samples of the clean water and the leftover brine.
