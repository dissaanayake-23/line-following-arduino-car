# Line Following Arduino Car

## Project Overview

This project presents the design, implementation, and testing of an autonomous line-following and self-parking robot developed for the IE3064 Embedded Systems Design module. The robot is built using an Arduino Uno and is capable of following a predefined track and autonomously parking in a designated parking bay using infrared sensors. The firmware is implemented entirely using AVR Assembly language. :contentReference[oaicite:0]{index=0}

## Objectives

- Design and build an autonomous line-following robot.
- Implement firmware using AVR Assembly language.
- Integrate IR sensors for line detection and parking identification.
- Develop an autonomous parking mechanism.
- Apply embedded systems design principles to a real-world robotic application. :contentReference[oaicite:1]{index=1}

## Features

- Autonomous line following
- Autonomous parking functionality
- Real-time sensor-based navigation
- PWM motor speed control
- Finite State Machine (FSM) architecture
- AVR Assembly implementation
- Arduino Uno based system
- Multiple IR sensor integration :contentReference[oaicite:2]{index=2}

## Hardware Components

- Arduino Uno
- L298N Motor Driver
- DC Motors (2x)
- IR Line Sensors (3x)
- IR Parking Sensor
- 7.4V Battery Pack
- Robot Chassis
- Wheels and Motor Mounts :contentReference[oaicite:3]{index=3}

## Software and Tools

- AVR Assembly Language
- Arduino Uno (ATmega328P)
- Proteus Simulation
- AVR Toolchain

## System Architecture

The robot operates using a modular firmware architecture consisting of:

- Initialization Module
- Sensor Reading Module
- Decision Logic Module
- Motor Control Module
- Parking Control Module

A Finite State Machine manages robot behavior, including line following, turning, parking, and error handling. :contentReference[oaicite:4]{index=4}

## Operating Modes

### Line Following Mode

The robot continuously reads left, middle, and right IR sensors and adjusts motor speeds to remain aligned with the track.

### Autonomous Parking Mode

When a parking signal is detected, the robot verifies the selected parking bay, enters the parking area, aligns itself correctly, and stops automatically. :contentReference[oaicite:5]{index=5}

## Project Files

- Project Report
- AVR Assembly Source Code
- Circuit Schematic
- Hardware Images
- Flowcharts
- System Diagrams
- Testing Documentation

## Testing and Validation

The robot was tested under multiple conditions including:

- Straight line tracking
- Left and right curve correction
- Line loss recovery
- Full lap completion
- Multiple lap consistency tests
- Parking bay detection
- Autonomous parking alignment

All test cases were successfully completed during evaluation. :contentReference[oaicite:6]{index=6}

## Results

The system successfully:

- Followed the predefined track autonomously
- Detected and corrected deviations
- Identified designated parking bays
- Performed autonomous parking maneuvers
- Completed multiple laps without errors
- Demonstrated reliable real-time operation :contentReference[oaicite:7]{index=7}

## Skills Demonstrated

- Embedded Systems Design
- AVR Assembly Programming
- Arduino Development
- Sensor Integration
- Motor Control using PWM
- Finite State Machine Design
- Real-Time Embedded Programming
- Hardware and Software Integration
- Autonomous Robotics

## Future Improvements

- PID-based line following control
- Hardware interrupt-based parking detection
- Battery monitoring system
- Additional sensors for improved accuracy
- Enhanced navigation algorithms :contentReference[oaicite:8]{index=8}

## Author

Jayamini Dissanayake

BSc (Hons) Computer Systems Engineering

Sri Lanka Institute of Information Technology (SLIIT)