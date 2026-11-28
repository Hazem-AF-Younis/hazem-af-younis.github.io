---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

[Download my CV (PDF)](/files/Hazem_Younis_CV.pdf)

Education
======
* PhD, Computer Engineering, The University of Texas at Dallas, expected May 2027
* MS, Computer Engineering, The University of Texas at Dallas, 2022
* BS, Electrical Engineering, University of Wisconsin–Platteville, 2019

Teaching interests
======
Digital logic and digital systems; computer architecture; microprocessors and embedded systems; electric circuits; Verilog and FPGA laboratories; introductory ECE and first-year engineering.

Teaching
======
* Instructor of record, ECS 1100 Introduction to Engineering and Computer Science, UT Dallas, Fall 2024–Fall 2026
  * Taught 525 first-year students across three fall semesters, including two Fall 2025 lectures of 297 and 196 students.
  * In Fall 2025, students rated "Overall, this instructor was excellent" at an average of 4.60, with 94% agreeing, and "The instructor evaluated students fairly" at 4.66, with 98% agreeing.
* Teaching assistant, CE 2310 Introduction to Digital Systems and EE 1202 Introduction to ECE II, UT Dallas, Spring 2026
* Teaching assistant, CE 3161 Social Issues and Ethics in Engineering, UT Dallas, Summer 2026
* Grader and teaching assistant, EE 3780 Introduction to Microprocessors (HCS12 assembly), UW–Platteville, Spring 2019, about 40 students
* Undergraduate teaching assistant, Digital Circuit Design, Microprocessor Systems, and Analog Circuit Design, UW–Platteville, 2017–2018
* Academic tutor, Student Success Center, UW–Platteville, 2016–2017

Research and industry
======
* Graduate Research Assistant, CRSS Cochlear Implant Lab, UT Dallas, 2020–present
  * Measured how much a familiar voice helps cochlear implant users understand speech, and trained a voice-conversion model as a baseline for bringing unfamiliar talkers closer to voices a listener knows (IEEE SLT 2026).
  * Built CCi-CLOUD, an AWS platform for remote listening tests with cochlear implant users, and compared it with sound-booth testing.
  * Contributed to the NIH-funded CCi-MOBILE research platform.
* Graduate Research Assistant, Texas Instruments–sponsored project, UT Dallas, 2020–2021
  * Deployed real-time speech-command recognition on a Raspberry Pi with a 4-microphone array, with models reaching up to 98.8% test accuracy (IEEE WF-IoT 2021).
  * Worked on site with TI engineers in design reviews, requirements planning and project presentations.
* Undergraduate independent study (EE 4990), Pioneer Speech Signal Processing Lab, UW–Platteville, with Dr. Hynek Boril, Fall 2018–Spring 2019
  * Wrote a k-means classifier from scratch in MATLAB as groundwork for classifying male and female voices; the second semester generalized it to any number of dimensions and clusters ([code](https://github.com/Hazem-AF-Younis/kmeans-matlab)).
* Electrical Engineering Co-op, Seagrave Fire Apparatus, Clintonville, WI, 2018
  * Designed wiring harness layouts for fire trucks in AutoCAD and modified truck body parts in SolidWorks.
  * Programmed truck lighting and control logic (warning lights, flashers, horn), tested new components against customer specifications, and drew wiring diagrams for them.
  * Documented engineering changes and coordinated a harness project across engineering teams, purchasing and parts vendors.

Design projects
======
Write-ups are on the [Projects](/projects/) page and code is on [GitHub](https://github.com/Hazem-AF-Younis).

* 8-bit and 16-bit CPUs with microsequencer control, in Verilog ([8-bit](https://github.com/Hazem-AF-Younis/microsequencer-cpu), [16-bit](https://github.com/Hazem-AF-Younis/microsequencer-cpu-16bit))
* PAC-MAN-style maze game in VHDL on an Altera DE2 board ([code](https://github.com/Hazem-AF-Younis/pacboii-fpga-game))
* Hardware/software co-design with high-level synthesis on a Zynq board ([code](https://github.com/Hazem-AF-Younis/zynq-hls-codesign))
* Smart blinds with ESP32 sensing and motor control ([code](https://github.com/Hazem-AF-Younis/smart-blinds))
* Metronome in HCS12 assembly ([code](https://github.com/Hazem-AF-Younis/hcs12-metronome))
* Real-time DSP on Android ([code](https://github.com/Hazem-AF-Younis/android-dsp-labs))
* Undergraduate coursework in digital, analog, communications, signals, computation and C++ ([code](https://github.com/Hazem-AF-Younis/uw-platteville-ee-coursework))

Mentoring
======
* Undergraduate research mentor, CRSS Cochlear Implant Lab, UT Dallas, 2026–present
* Education mentor, Short-term Working Groups on student engagement and disability accommodations, UT Dallas, 2024–2025
* Senior design mentor, team that built a mobile audio-crowdsourcing app for lab research data

Outreach and volunteering
======
* STEM outreach volunteer, "Kids Make STEM With Heart" workshops, IEEE Dallas Joint Chapter, 2026
* Foster volunteer, Richardson Humane Society, 2022–2026
* Emcee and organizer, International Night, International Club, UW–Platteville
* Member, International Student Advisory Board, UW–Platteville

Technical skills
======
* Digital and embedded: Verilog, VHDL, SystemC, Xilinx Vivado and Vivado HLS, Intel Quartus, Zynq FPGA boards, HCS12 assembly, C/C++, Raspberry Pi, ESP32, LabVIEW, NI DAQ, J1939 CAN bus
* Programming and platforms: Python, MATLAB, Bash, Git, Linux, SLURM GPU clusters, AWS, AutoCAD, SolidWorks
* Speech and machine learning: PyTorch, torchaudio, TensorFlow Lite, Whisper, wav2vec 2.0, librosa, Parselmouth

Professional affiliations
======
* IEEE Dallas IAS/PES/PELS Joint Chapter, 2025–present
* American Cochlear Implant Alliance, 2023–2025
* Acoustical Society of America, 2021–2022

Certifications
======
* Graduate Teaching Certificate, UT Dallas Center for Teaching and Learning, 2025 ([certificate](/files/certificates/graduate-teaching-certificate.pdf))
* Engineers Who Teach Professional Badge, Erik Jonsson School, UT Dallas, 2024 ([badge](https://badgr.com/public/assertions/PHACQeheQ56iGNLonIqTOQ))
* Teaching associate training and active-learning seminars, Erik Jonsson School, UT Dallas, 2024–2026
* Verilog Language and Application, Cadence, 2020 ([certificate](/files/certificates/cadence-verilog-certificate.pdf))
* SystemC Language Fundamentals, Cadence, 2020 ([certificate](/files/certificates/cadence-systemc-certificate.pdf))

Publications
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

Talks
======
  <ul>{% for post in site.talks reversed %}
    {% include archive-single-talk-cv.html  %}
  {% endfor %}</ul>
