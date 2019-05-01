***

# RLC Platinum 2.0 Operator's Manual

(Web Edition)

For RLC PT 2.0.64

Copyright 2018-19 Magnum MacKivler

***

Welcome to Magnum's RLC Platinum 2.0, now released for public use! RLC Pt 2.0 is designed to replace RLC Pt 1 as the premier simulation chip for Diesel-Electric Locomotives, Cab Cars, Slugs, and "Snails." RLC Pt 2.0 is designed to bring simulator-quality realism and standardization to the world of Garry's Mod Train Build.

## Table of Contents

[I- What's New](https://github.com/MagnumMacKivler/RLCPT2/wiki/RLC-PT2-Operator's-Manual#whats-new)

[II- Installation Instructions](https://github.com/MagnumMacKivler/RLCPT2/wiki/RLC-PT2-Operator's-Manual#installation-instructions)

    A- Where to Get It

    B- Basic Setup

    C- Multiple Unit (MU) Setup

    D- MU Headlights Setup

    E- Dual Prime Mover (DPM) Setup

    F- Head-End Power (HEP) Setup

    G- Slug Compatibility

    H- Remote Control Compatibility

    I- Buttonless Starting

    J- Dual Control Stand Setup

    K- Extra Inputs

    L- Updating RLC Pt 2.0

[III- Locomotive Operation](https://github.com/MagnumMacKivler/RLCPT2/wiki/RLC-PT2-Operator's-Manual#locomotive-operation)

    A- Startup & Shutdown

    B- Reverser

    C- Throttle

    D- Dynamic Brakes

    E- The Air System

    F- Train Brakes

    G- Locomotive Brakes

    H- Transition & Selector

    I- Changing Operating Ends

[IV- Chat Commands](https://github.com/MagnumMacKivler/RLCPT2/wiki/RLC-PT2-Operator's-Manual#chat-commands)

## What's New

[(Table of Contents)](https://github.com/MagnumMacKivler/RLCPT2/wiki/RLC-PT2-Operator's-Manual#table-of-contents)

RLC PT 2.0 has a lot of improvements over prior Locomotive Control chips, including the original RLC PT.

Configurations:

* Include-based configs for Control, Locomotive, and Engine settings

* Custom Notch Counts

* Notched & Continuous Throttle and Dynamic Brakes

* Configurable Air Compressors

* Clasp Brakes Option

* Integrated Cabcar/Slug/Snail Modes

* Top-Speed-Based Custom Gearing

* Variable Dynamic Brake Ratings

Physics:

* Scale Weight System for Cars and Locomotives

* Automatic Tractive Effort Calculation based on Weight and Factor of Adhesion

* Realistic Wheel Slip

* Realistic Dynamic Brake Curves

* Lockable wheels

* Electronic Traction Control

* Manual/Automatic Transition with Selector Lever Support and Generator Transition Option

* Abusable Traction Motors with Parameterized Ratings

* Abusable Dynamic Brakes  

Air System:

* Complete air system overhaul featuring Auxilliary Reservoir pressure simulation

* Realistic Simulations of Westinghouse 24RL, 26L, and No. 6 Air Brakes

* Realistic Air Compressors

* Direct/Graduated Brake Release

* Bleedable Independent Brakes

Extras:

* Remote Control Support

* MU Headlights

* Hand Brake Input  

Polish:

* Improved Sound System

* Primer/Starter/Isolation Engine Start System

* Separate Engine Run, Generator Field, and Brake Cut-In inputs

* Multiple HEP Behavior Modes

* Control Stand-Specific Special Control Rule Support

* Invalid Chat Command Embarrassment protection

* Jointed Vs. Welded Rail Sounds

* Clickety Clack when going over switches 

Backend: 

* Increased Control Stand Functionality

* Player-Scale Speed Calculations

* Per-Unit Chat Commands

* Automatic Config Version Validation for Locomotives, Engines, Controls, and Control Stands

* Automatic Update Checking

* General Optimization	

Planned (Future) Features:

* Electric Locomotive Simulation

* Diesel-Hydraulic Locomotive Simulation

* Pitch/Volume-Blending Engine Sounds

## Installation Instructions

[(Table of Contents)](https://github.com/MagnumMacKivler/RLCPT2/wiki/RLC-PT2-Operator's-Manual#table-of-contents)

**A: Where to Get It (Probably Required):**

1- Visit https://github.com/MagnumMacKivler/RLCPT2 and install RLC PT 2 to your Expression 2 folder by following the instructions on the site. Updated versions of RLC PT2 can be found here! Visit the RLC PT2 Wiki at https://github.com/MagnumMacKivler/RLCPT2/wiki (or click the Wiki link from the GitHub page) for helpful info on PT setup, locomotives, or general information about locomotives!

Of course, because you are in fact looking at a manual hosted on the wiki, you're already there!

**B: Basic Setup (Required):**

1- Select or Make an RLC PT2 Locomotive Config file. These can be found in "ptgamma/locos/". There's a lot to configure, so take your time and read through everything! 

2- Configure RLC PT 2.0 (Henceforth referred to as "RLC"). A lot of the config has been outsourced to the Locomotive Config and Control Reader/Stand E2s. Need help making a locomotive config? Check out https://github.com/MagnumMacKivler/RLCPT2/wiki/Configuring-Locomotives-in-RLC-PT2 !

3- Spawn RLC on the locomotive body like you'd attach a thruster. Don't worry about the error message just yet. The shiny side must point BACKWARDS. _Do not attach to the trucks/bogies._ If there are no suitable faces to attach the chip to, you can spawn RLC on the ground, Physgun it into place, and weld it manually.

_**DO NOT PARENT THE RLC CHIP!**_

4- Spawn six (6) Wire Buttons (3 for a B unit) in an accessible area (such as the back wall of the cab). Make two of them NON-TOGGLED, and the rest are TOGGLED.

* Wire RLC's "Start1" to the first NON-TOGGLED button (Henceforth referred to as the "Starter Switch").
* Wire RLC's "Prime1" to the other NON-TOGGLED button (Henceforth referred to as the "Primer Switch").

NOTE: For locomotives with the "Latched Primer" or "Automatic Start" modes, follow these substeps:

* Make the Primer Switch a TOGGLED button.
* Wire the Primer Switch's "Set" to RLC's "PrimerSet1" output.

Continue setup as follows:

* Wire RLC's "Isolation1" to the first TOGGLED button (Henceforth referred to as the "Isolation Switch").
* Wire RLC's "EngineRun1" to the second TOGGLED button (Henceforth referred to as the "Engine Run Switch") (For B units, you can skip this substep).
* Wire RLC's "BrakeCutIn" to the third TOGGLED button (Henceforth referred to as the "Brake Cut-In Switch") (For B units, you can skip this substep).
* Wire RLC's "GenField" to the fourth TOGGLED button (Henceforth referred to as the "Gen Field Switch") (For B units, you can skip this substep).
* You may find it convenient to label these buttons using the Wire Namer Tool.

## Locomotive Operation

[(Table of Contents)](https://github.com/MagnumMacKivler/RLCPT2/wiki/RLC-PT2-Operator's-Manual#table-of-contents)

## Chat Commands

[(Table of Contents)](https://github.com/MagnumMacKivler/RLCPT2/wiki/RLC-PT2-Operator's-Manual#table-of-contents)