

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

The navigation strategy was developed based on the layout
of the course and the required sequence of checkpoints.
The course consists of several maneuvers, including line
following, a lane change, wall detection, cup placement,
loop navigation, a slalom, and reversing into the finish
line.

The navigation strategy uses measurements from the line
sensor array, quadrature encoders, IMU, and ultrasonic
sensor to determine when each maneuver has been completed
and when to transition to the next maneuver.

<p align="center">
  <img src="course.png" width="850" alt="Term Project Course">
</p>

<p align="center">
  <em>Figure 2: Term project course with designated checkpoints.</em>
</p>

### Course Navigation Overview

| Course Section | Maneuver | Sensors Used |
|---|---|---|
| CP#0 to CP#1 | Initial line following and right lane change | Line sensor array, IMU, encoders |
| CP#1 to CP#2 | Line following toward the parking garage | Line sensor array |
| After CP#2 | Parking garage and wall detection | Ultrasonic sensor, IMU, encoders |
| Before CP#3 | Cup placement and return to the line | Encoders, IMU, line sensor array |
| CP#3 to CP#5 | Loop navigation and exit | Line sensor array, encoders, IMU |
| CP#5 to CP#7 | Slalom navigation | Line sensor array |
| CP#7 to CP#8 | Pivot and reverse into the finish line | Encoders, IMU |

### 1. Initial Line Following and Lane Change

Romi begins at CP#0 and follows the black line using
the reflectance sensor array. The line position is
used to adjust the left and right motor speed
setpoints.

After following the initial line, Romi performs a
right lane change to reach the adjacent line. Once
the next line is detected, Romi resumes normal
line following toward CP#2.

### 2. Parking Garage and Wall Detection

After passing CP#2, Romi detects a white background,
indicating the end of the line and the entrance to
the parking garage.

Romi performs a clockwise pivot and moves forward
toward the wall. The ultrasonic sensor continuously
measures the distance between the robot and the wall.

Once the specified distance threshold is reached,
a wall detection flag is raised. Romi then performs
a counterclockwise pivot and moves forward until
the line sensor array detects a valid line.

Normal line following resumes as Romi exits the
parking garage.

### 3. Cup Placement

After exiting the parking garage, Romi continues
line following until a black bar is detected.

Romi performs a counterclockwise pivot and moves
forward toward the designated cup placement location.
The quadrature encoders are used to estimate the
distance traveled during this maneuver.

After reaching the required distance, Romi performs
a 180-degree pivot and returns toward the black line.
Once the line is detected, Romi turns and resumes
line following toward CP#3.

### 4. Loop Navigation

After reaching CP#3, Romi enters the circular section
of the course and continues line following through
checkpoints CP#4A, CP#4B, CP#4C, and CP#4D.

One of the main challenges of this section is
determining when the loop has been completed.
Exiting too early can cause Romi to miss checkpoints,
while exiting too late can result in additional laps.

The navigation strategy uses traveled distance and
sensor feedback to determine when Romi should exit
the loop.

Once the exit conditions are satisfied, line following
is temporarily disabled, allowing Romi to travel
straight toward the next section of the course.

Line following resumes once the next black line
is detected near CP#5.

### 5. Slalom Navigation

After reaching CP#5, Romi follows the curved line
through the slalom section of the course.

The line-following controller continuously adjusts
the left and right motor speed setpoints based on
the position of the black line.

Controller tuning is important during this section
because excessive steering corrections can cause
Romi to overshoot the line or collide with the
slalom obstacles.

Romi continues line following through CP#6 until
the end of the line is detected at CP#7.

### 6. Final Pivot and Reverse

Once Romi reaches CP#7, it detects the end of the
black line and performs a clockwise pivot to align
itself with the finish area.

Romi then reverses toward CP#8. Encoder measurements
are used to determine the distance traveled during
the reverse maneuver.

Once the required distance is reached, the motors
are stopped, completing the navigation sequence.

### Navigation Design Considerations

Reliability was prioritized over speed when developing
the navigation strategy. Several factors were considered
during development to improve the ability of Romi to
complete the course consistently.

| Potential Problem | Design Consideration |
|---|---|
| Losing the black line | Tune the line-following controller and select an appropriate driving speed. |
| Overshooting a pivot | Use heading and wheel rotation measurements to control turns. |
| Colliding with the garage wall | Use ultrasonic distance measurements for wall detection. |
| Missing the cup placement location | Track traveled distance using encoder measurements. |
| Completing additional laps | Use distance and sensor-based loop exit conditions. |
| Colliding with slalom obstacles | Reduce excessive steering corrections through controller tuning. |
| Missing the finish area | Control the final pivot and reversing distance. |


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
