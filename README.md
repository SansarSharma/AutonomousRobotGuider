# Autonomous Robot Guider
> An autonomous maze-solving robot (EEBOT) using HCS12 assembly and real-time sensor feedback.

[![Language](https://img.shields.io/badge/Language-Assembly-red.svg)]()
[![MCU](https://img.shields.io/badge/Microcontroller-HCS12-blue.svg)]()
[![Platform](https://img.shields.io/badge/Platform-EEBOT-blueviolet.svg)]()
[![Status](https://img.shields.io/badge/Build-Complete-success.svg)]()

---

## Table of Contents
- [Overview](#overview)
- [Repository Structure](#repository-structure)
- [Hardware Platform](#hardware-platform)
    - [Microcontroller Architecture](#microcontroller-architecture)
    - [Robot Platform](#robot-platform)
- [LCD Status Display](#lcd-status-display)
- [ATD and Sensor System](#atd-and-sensor-system)
- [Motor Control System](#motor-control-system)
- [Dispatcher and State Machine](#dispatcher-and-state-machine)
- [Maze Navigation Behavior](#maze-navigation-behavior)
- [Demonstration](#demonstration)
- [Skills Gained](#skills-gained)

---

## Overview

This project is a **direct continuation of the [EmbeddedAssemblyPortfolio](https://github.com/SansarSharma/EmbeddedAssemblyPortfolio)**, where foundational HCS12 assembly skills were developed through the understanding of LCD control, motor driving, timers, and analog-to-digital conversion.

The **Autonomous Robot Guider** integrates all of those concepts into a single, fully autonomous system capable of **solving a physical maze without a predetermined route**.

When placed into the maze, the robot:
- Reads guider sensors using the ATD subsystem
- Continuously evaluates its alignment and surroundings
- Makes intersection decisions
- Corrects its path using tolerance-based adjustment logic
- Navigates until it reaches the final destination

All behavior is implemented entirely in **HCS12 assembly**, runs directly on hardware, and uses **no operating system or external libraries**.

---

## Repository Structure

```text
AutonomousRobotGuider/
│
├── Images/                     # Hardware diagrams, schematics, and reference figures
│
├── MazeGuider/                 # Main autonomous maze-solving implementation
│   └── asm/                    # CodeWarrior assembly source and project files
│
├── ToleranceChecker/           # Sensor tolerance reference and validation code
│   └── asm/                    # Provided guider reference implementation
│
├── code.txt                    # Complete project source (editor-independent)
│
└── README.md                   # Project documentation
```

---

## HARDWARE PLATFORM

### Microcontroller Architecture

| Core Architecture | Memory System |
|---|---|
| ![HCS12 Programming Model](Images/HCS12_Programming_Model.JPG) | ![Memory Map](Images/Memory_Map.JPG) |
| *The system is built around the **HCS12 microcontroller**, a 16-bit architecture with memory-mapped I/O, hardware timers, and a built-in analog-to-digital converter.* | *The memory map illustrates the layout of RAM, EEPROM, Flash, and peripheral register space used throughout the project.* |

### Robot Platform

The autonomous logic runs on the **EEBOT robot platform**, which integrates:
- Dual DC motors driven through an H-bridge
- A multi-sensor optical guider array
- Bumper switches and adjustment controls
- An LCD for live status displayed

![Robot Platform](Images/Motor_Control_Programming_Model.JPG)

---

## LCD Status Display

The LCD is a core debugging and validation tool for the autonomous robot.
Rather than relying on assumptions or offline inspection, internal state and sensor information are displayed **live during execution**.

### LCD Hardware Reference

| LCD Layout | LCD Signal Summary | LCD Control Codes |
|---|---|---|
| ![LCD Layout](Images/LCD_Layout.JPG) | ![LCD Signal Summary](Images/LCD_Signal_Summary.JPG) | ![LCD Control Codes](Images/LCD_Control_Codes.JPG) |
| *Physical character layout of the LCD display.* | *Control and data signal connections between the HCS12 and LCD.* | *Instruction codes used for cursor control, clearing, and character writes.* |

### Runtime Information Displayed

The LCD is actively updated to show:
- Current navigation and motion state
- Guider sensor alignment information
- Adjustment and correction indicators
- Diagnostic values used during maze traversal

By displaying internal logic directly on the LCD, the robot’s real-time behavior becomes
**observable, verifiable, and debuggable** while the robot is operating inside the maze.

---

## ATD and Sensor System

The robot uses the HCS12 **ATD subsystem** to sample guider sensor voltages and to monitor system voltage.
It also reads the **bumper switches** through the PORTAD digital input path.

### Guider Sensor Hardware

| Guider Sensor Board | Sensor Locations | Alignment Template |
|---|---|---|
| ![Guider Sensors](Images/GuiderSensors.JPG) | ![Guider Sensor Locations](Images/GuiderSensorLocationsTopView.JPG) | ![Guider Alignment Template](Images/GuiderSensorTemplate.JPG) |

### ATD Internals

| ATD Block Diagram |
|---|
| ![ATD Block Diagram](Images/Analog_to_Digital_Converter.JPG) |

### ATD Register Configuration

| ATDCTL2 | ATDCTL3 | ATDCTL4 |
|---|---|---|
| ![ATDCTL2](Images/ATDCTL2_Register.JPG) | ![ATDCTL3](Images/ATDCTL3_Register.JPG) | ![ATDCTL4](Images/ATDCTL4_Register.JPG) |

| ATDCTL5 | ATDSTAT0 |
|---|---|
| ![ATDCTL5](Images/ATDCTL5_Register.JPG) | ![ATDSTAT0](Images/ATDSTAT0_Register.JPG) |

### Battery Voltage Input (AN0)

The display routine (`UPDT_DISPL`) starts an ATD conversion on **channel 0** and reads `ATDDR0L`,
then prints the computed value beside **"Battery volt "** on the LCD.

| Voltage Monitor Circuit (BDET → AN0) |
|---|
| ![Voltage Monitor](Images/Voltage_Monitor_Programming_Model.JPG) |

### Bumper Digital Inputs (AN02 / AN03)

The ADC setup (`openADC`) enables **AN02 and AN03 as digital inputs** using `ATDDIEN`,
and the state logic checks `PORTAD0` bits using masks like `$04` and `$08`.

| Bumper + Stern Bumper Wiring (AN02 / AN03) |
|---|
| ![Bumper Switches](Images/Bumpter_Switches_and_Frob_Knob.JPG) |

> Note: The diagram also shows a **KNOB on AN04**, but this specific implementation does not read AN04 in the provided code.

---

## Motor Control System

Motor behavior is controlled through structured assembly subroutines that abstract low-level GPIO (General Purpose Input/Output) manipulation into readable and reusable movement commands.

### Motor Control Architecture

| Motor Control Programming Model | Motor Control Subroutines | Motor Direction Table |
|---|---|---|
| ![Motor Control Model](Images/Motor_Control_Programming_Model.JPG) | ![Motor Subroutines](Images/Motor_Control_Subroutine.JPG) | ![Motor Direction Table](Images/Motor_Control_Star_Subroutine.JPG) |
| *Mapping between HCS12 ports and motor driver inputs.* | *Assembly subroutines implementing forward, reverse, and turn behaviors.* | *Starboard/port direction lookup table used for consistent motor control.* |


### Motor Control Guarantees

- Safe direction switching without electrical conflicts
- Independent control of port and starboard motors
- Predictable, timing-based movement using delay routines

By isolating motor behaviors inside dedicated subroutines, higher-level navigation logic
can focus on **decision making and behavior**, rather than direct pin manipulation.

---

## Dispatcher and State Machine

At the core of the project is a **dispatcher-based state machine** that continuously evaluates system conditions and selects the appropriate behavior.

![Dispatcher Concept](Images/Dispacher_Concept.JPG)

Although the diagram above is an early reference, the implemented system expands on it by adding:
- Adjustment states
- Alignment correction logic
- Intersection handling
- A mandatory START state to guarantee safe initialization

The dispatcher loop enables:
- Non-blocking execution
- Predictable state transitions
- Continuous sensor evaluation during movement

---

## Maze Navigation Behavior

The robot operates in an unknown maze with **no predefined route**.
Navigation decisions are made dynamically based on sensor feedback and alignment tolerance.

![Maze Layout](Images/RobotGuidanceChallenge.JPG)

At intersections, the robot:
- Detects branch availability
- Chooses a valid path based on guider readings
- Corrects alignment before committing to motion

This behavior qualifies as **maze solving**, as the robot independently determines its route and successfully navigates to the destination.

---

## Demonstration

[![Watch Demo](https://img.shields.io/badge/_Watch_Demo-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtu.be/IxzULV21y3E?si=l55h5h9_LlrNYMdP)

---

## Skills Gained

- HCS12 assembly programming on real hardware
- Using the ATD converter to read analog sensors
- Displaying internal system state on an LCD
- Controlling DC motors safely and predictably
- Designing a dispatcher-based state machine
- Correcting robot alignment using sensor tolerances
- Implementing autonomous maze navigation logic
- Debugging embedded systems in real time
