
# Autonomous Romi Robot

ME 4305 - Mechatronics II

California Polytechnic State University,
San Luis Obispo

Fall 2026

## Team Members

- Alvey Jardines
- Adam Ghatta

[View Source Code](https://github.com/12334iq/ME-4305-Romi)


## Project Overview

The objective of this project was to design and program an autonomous Romi robot capable of navigating a designated obstacle course without human intervention. The robot uses sensor feedback, closed-loop motor control, and cooperative multitasking to complete different maneuvers throughout the course.

The software was developed using MicroPython and implemented on a Nucleo microcontroller. Different tasks were responsible for motor control, sensor measurements, and navigation, allowing the robot to adjust its behavior based on its position and surroundings.


## Hardware and Sensors

The Romi robot consists of a differential-drive chassis,
two DC motors, and several sensors used for autonomous
navigation. A Nucleo microcontroller processes sensor
measurements, executes the control algorithms, and
communicates with the motor drivers.

![Completed Romi Robot](romi.webp.png)
<p align="center">
  <img src="romi.webp" width="450" alt="Completed Romi Robot">
</p>

<p align="center">
  <em>Figure 1: Completed Romi robot.</em>
</p>

*Figure 1: Completed Romi robot.*

### Hardware Components

| Component | Purpose |
|---|---|
| Romi Chassis | Provides the mechanical platform for the robot. |
| Nucleo Microcontroller | Processes sensor measurements and executes the MicroPython program. |
| DC Gearmotors | Provide independent control of the left and right wheels. |
| Motor Drivers | Control the direction and effort of each motor using PWM signals. |
| Quadrature Encoders | Measure wheel position, angular velocity, and traveled distance. |
| Line Sensor Array | Detects the black line and provides feedback for line following. |
| Inertial Measurement Unit (IMU) | Provides orientation and angular velocity measurements. |
| Ultrasonic Sensor | Measures the distance between Romi and nearby obstacles or walls. |
| Battery Pack | Supplies electrical power to the robot. |

### Differential-Drive System

Romi uses two independently controlled DC motors.
By adjusting the speed and direction of each motor,
the robot can travel straight, follow curves, and
perform pivot turns.

### Quadrature Encoders

The encoders measure the rotation of each wheel.
These measurements are used to calculate wheel
position and angular velocity. The measured angular
velocity is used as feedback for the closed-loop
motor controllers. Encoder measurements are also
used to estimate the distance traveled during
navigation.

### Line Sensor Array

The line sensor array measures the reflected light
from the track surface. Since black and white surfaces
reflect different amounts of light, the sensor readings
can be used to determine the position of the black line
relative to the robot.

The calculated line position is used to adjust the
left and right motor speed setpoints, allowing Romi
to follow straight and curved sections of the track.

### Inertial Measurement Unit (IMU)

The IMU provides measurements of the robot's
orientation and angular velocity. These measurements
can be used to estimate the robot's heading and
provide additional feedback during navigation.

Calibration is performed to improve the reliability
of the IMU measurements.

### Ultrasonic Sensor

The ultrasonic sensor measures distance by transmitting
a sound pulse and recording the time required for the
reflected signal to return.

This allows Romi to detect nearby walls and obstacles
without making physical contact.

### Microcontroller

The Nucleo microcontroller serves as the main processing
unit of the robot. It runs the MicroPython firmware and
coordinates motor control, sensor measurements, and
navigation through a cooperative task scheduler.


## Navigation Strategy

## Software Architecture

## Task Diagram

## State Machine

## Closed-Loop Motor Control

## Line Following

## State Observer

## Testing and Results

## Demonstration Videos

## Challenges and Improvements

## Conclusion

