
# Autonomous Romi Robot

**ME 4305 - Mechatronics II**  
California Polytechnic State University, San Luis Obispo  
Fall 2026

**Team Members:** Alvey Jardines and Adam Ghatta

## Project Portfolio

[View Our Complete Project Portfolio](https://12334iq.github.io/ME-4305-Romi/)

![Romi Robot](docs/romi.webp.png)

## Project Overview

The objective of this project was to design and program
an autonomous Romi robot capable of navigating a course
without human intervention.

The robot uses feedback from motor encoders, a line
sensor array, an IMU, and an ultrasonic sensor to
navigate the course and perform different maneuvers.

## Main Features

- Closed-loop motor velocity control
- Discrete PI control with anti-windup
- Discrete disturbance observer
- Cooperative multitasking
- Finite state machines
- Line following and lane changes
- Ultrasonic wall detection
- IMU-based heading control
- Encoder-based distance tracking
- Autonomous loop navigation

## Hardware

- Pololu Romi chassis
- STM32 Nucleo microcontroller
- DC gearmotors with magnetic encoders
- DRV8838 motor drivers
- QTR-HD-13A line sensor array
- BNO055 IMU
- HC-SR04 ultrasonic sensor
- Rechargeable NiMH batteries

## Software

The robot was programmed using MicroPython. Individual
tasks were used to manage motor control, line following,
wall detection, and navigation.

A cooperative task scheduler was used to coordinate
the execution of these tasks.

## Demonstration Videos

- [Trial 1](https://www.youtube.com/watch?v=zXPYiqfIIpg)
- [Trial 2](https://www.youtube.com/watch?v=6QSoiZG8FJI)
- [Trial 3](https://www.youtube.com/watch?v=WNGO13G-xmQ)

## Project Documentation

The complete project portfolio includes:

- Project overview
- Hardware and sensors
- Navigation strategy
- Software architecture
- Task diagrams
- Finite state machine diagrams
- Closed-loop motor control
- Line-following controller
- State observer
- Testing and results
- Demonstration videos
- Challenges and improvements
- Conclusion

[Visit the Full Project Portfolio](https://12334iq.github.io/ME-4305-Romi/)

## Acknowledgments

This project was completed as part of ME 4305 -
Mechatronics II at California Polytechnic State
University, San Luis Obispo.

