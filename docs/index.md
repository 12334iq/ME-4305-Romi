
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
| DC Gearmotors | <img src="motor.png" width="150"> | Control the movement of the robot. |
| Motor Drivers | <img src="driver.png?v=2" width="150"> | Control motor effort and direction. |
| Quadrature Encoders | <img src="encoder.png" width="150"> | Measure wheel position and angular velocity. |
| Line Sensor Array | <img src="line_sensor.png" width="150"> | Detects the position of the black line. |
| IMU | <img src="imu.jpeg" width="150"> | Measures orientation and angular velocity. |
| Ultrasonic Sensor | <img src="ultrasonic.jpeg" width="150"> | Measures the distance to nearby objects. |
| Battery Pack | <img src="battery.png" width="150"> | Supplies power to the robot. |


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

The line sensor used in this project is the Pololu
QTR-HD-13A reflectance sensor array. It contains 13
analog sensors spaced 4 mm apart.

The sensors measure the amount of infrared light
reflected from the track surface. Since black and
white surfaces reflect different amounts of light,
the sensor readings can be used to determine the
position of the black line.

The line position is used to adjust the left and
right motor speeds, allowing Romi to follow the
designated path.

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

### Battery Pack

The Romi uses six rechargeable nickel-metal hydride
(NiMH) AA batteries connected in series. Each battery
has a nominal voltage of 1.2 V, providing a total
nominal voltage of 7.2 V.

The battery pack supplies power to the robot's motors,
microcontroller, and sensors, allowing Romi to operate
without an external power supply.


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

