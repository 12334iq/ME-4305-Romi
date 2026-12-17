
---
layout: default
title: Autonomous Romi Robot
---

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

The Romi robot consists of a differential-drive chassis, two DC motors, and several sensors used for autonomous navigation. A Nucleo microcontroller processes sensor measurements, executes the control algorithms, and communicates with the motor drivers.

<p align="center">
  <img src="romi.webp.png" width="450" alt="Completed Romi Robot">
</p>

<p align="center">
  <em>Figure 1: Completed Romi robot.</em>
</p>

### Hardware Components

| Component | Picture | Purpose |
|---|---|---|
| Romi Chassis | <img src="chassis.png" width="150"> | Supports the mechanical and electrical components. |
| Nucleo Microcontroller | <img src="nucleo.png" width="150"> | Processes sensor data and runs the MicroPython program. |
| DC Gearmotors | <img src="motor.png" width="150"> | Independently drive the left and right wheels. |
| Motor Drivers | <img src="driver.png?v=2" width="150"> | Control motor effort and direction using PWM signals. |
| Quadrature Encoders | <img src="encoder.png" width="150"> | Measure wheel position and angular velocity. |
| Line Sensor Array | <img src="line_sensor.png" width="150"> | Detects the position of the black line using infrared light. |
| IMU | <img src="imu.jpeg" width="150"> | Measures orientation and angular velocity. |
| Ultrasonic Sensor | <img src="ultrasonic.jpeg" width="150"> | Measures the distance to nearby walls and obstacles. |
| Battery Pack | <img src="battery.png" width="150"> | Six rechargeable NiMH AA batteries supplying a nominal voltage of 7.2 V. |

### Differential-Drive System

The Romi uses two independently controlled DC gearmotors. By adjusting the speed and direction of each motor, the robot can travel straight, follow curves, and perform pivot turns.

When both wheels rotate at the same speed and direction, the robot travels straight. A difference in wheel speeds causes the robot to turn. Rotating the wheels in opposite directions at equal speeds allows Romi to perform a pivot turn.

### Motor Drivers

The motor drivers receive pulse-width modulation (PWM) and direction signals from the Nucleo microcontroller. These signals determine the effort and direction of each motor.

Independent control of each motor allows Romi to adjust its movement during line following and other navigation maneuvers.

### Quadrature Encoders

The quadrature encoders measure the rotation of each wheel using two signals that are out of phase. These signals allow the microcontroller to determine both the amount and direction of rotation.

The encoder counts are used to calculate wheel position, angular velocity, and traveled distance. The measured angular velocity provides feedback for the closed-loop motor controllers, while the distance measurements are used during navigation.

### Line Sensor Array

The line sensor used in this project is the Pololu QTR-HD-13A reflectance sensor array. It contains 13 analog sensors spaced 4 mm apart.

The sensors measure the amount of infrared light reflected from the track surface. Since the black line reflects less infrared light than the white surface, the sensor readings can be used to determine the position of the line relative to the robot.

The sensor readings are calibrated using the black and white surfaces of the track. The calculated line position is then used to adjust the left and right motor speed setpoints, allowing Romi to follow the designated path.

### Inertial Measurement Unit (IMU)

The IMU measures the orientation and angular velocity of the robot. These measurements provide information about the robot's heading and rotational movement.

The IMU provides additional feedback that can be used alongside the encoder measurements for state estimation and navigation.

Calibration is performed to improve the reliability of the IMU measurements.

### Ultrasonic Sensor

The ultrasonic sensor measures distance by transmitting a sound pulse and recording the time required for the reflected signal to return.

Using the speed of sound and the measured travel time, the distance between the robot and an object can be calculated. This allows Romi to detect nearby walls and obstacles without making physical contact.

### Microcontroller

The Nucleo microcontroller serves as the main processing unit of the robot. It runs the MicroPython firmware, collects sensor measurements, and generates the control signals required to operate the motors.

A cooperative task scheduler is used to coordinate motor control, sensor measurements, state estimation, and navigation tasks.

### Battery Pack

The Romi uses six rechargeable nickel-metal hydride (NiMH) AA batteries connected in series. Each battery has a nominal voltage of 1.2 V, providing a total nominal voltage of 7.2 V.

The battery pack supplies electrical power to the motors, microcontroller, and sensors, allowing Romi to operate independently without an external power supply.

---

## Navigation Strategy

---

## Software Architecture

---

## Task Diagram

---

## State Machine

---

## Closed-Loop Motor Control

---

## Line Following

---

## State Observer

---

## Testing and Results

---

## Demonstration Videos

---

## Challenges and Improvements

---

## Conclusion
