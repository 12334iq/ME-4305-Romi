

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

The software for Romi was developed using MicroPython
and organized into separate modules based on their
responsibilities. This allows the motor control,
sensor measurements, state estimation, and navigation
to operate together without requiring all the code
to be contained in a single file.

Cooperative multitasking was used to schedule the
different tasks. Each task has an assigned priority
and period based on its responsibilities.

### Software Organization

| File | Description |
|---|---|
| main.py | Initializes the hardware, loads calibration data, creates shared variables, and runs the task scheduler. |
| taskmotor.py | Controls the motors and determines state transitions for course navigation. |
| taskline.py | Processes line sensor and IMU measurements and calculates wheel speed corrections. |
| taskwall.py | Uses the ultrasonic sensor to detect the wall in the parking garage. |
| motor.py | Controls motor effort and direction using PWM signals. |
| encoder.py | Measures encoder position and velocity while accounting for timer overflow and underflow. |
| closedloop.py | Implements proportional and PI control with saturation and anti-windup. |
| observer.py | Estimates motor angular velocity, angular position, and disturbance. |
| linesensor.py | Reads and averages ADC measurements from all 13 line sensor channels. |
| imu.py | Communicates with the BNO055 IMU through I2C and handles sensor calibration. |
| line_calibration.py | Saves, loads, and validates line sensor calibration values. |
| line_calibration.json | Stores the measured black and white calibration values. |
| imu_calibration.json | Stores IMU calibration data. |
| cotask.py | Provides the cooperative task scheduler. |
| taskgarbage.py | Handles scheduled garbage collection. |

Additional scripts, including imutest.py,
sensor_bar_graph.py, and UltraSonic.py, were used
for individual sensor testing and development.

### Program Initialization

The main.py file is responsible for initializing
the robot before the scheduler begins running.

The initialization process consists of the following:

1. Initialize the motors and PWM timer.
2. Initialize the quadrature encoders.
3. Establish I2C communication with the IMU.
4. Load or perform IMU calibration.
5. Load or perform line sensor calibration.
6. Enable the motors.
7. Initialize the shared variables.
8. Create the task objects and assign their priorities
   and periods.
9. Start the cooperative task scheduler.

The motors remain disabled during sensor calibration
to prevent unintended movement.

### Cooperative Multitasking

Cooperative multitasking allows multiple tasks to
operate on a single microcontroller. Each task
executes a portion of its code before yielding
control back to the scheduler.

The scheduler determines which task should execute
based on its assigned priority and period.

| Task | Priority | Period | Frequency |
|---|---:|---:|---:|
| Wall Detector Task | 3 | 20 ms | 50 Hz |
| Left Motor Task | 2 | 10 ms | 100 Hz |
| Right Motor Task | 2 | 10 ms | 100 Hz |
| Line Task | 1 | 15 ms | 66.7 Hz |
| Garbage Collector Task | 0 | 50 ms | 20 Hz |

The wall detector task has the highest priority,
followed by the motor tasks and the line task.
The garbage collector has the lowest priority.

The motor tasks have a period of 10 ms to provide
frequent updates to the closed-loop motor controllers.

### Left and Right Motor Tasks

The left and right motor tasks are created from the
same Motor task class. Each instance is responsible
for controlling its corresponding motor and reading
its quadrature encoder.

The motor tasks perform the following functions:

- Update encoder position and velocity.
- Estimate motor angular velocity using the observer.
- Calculate the required motor voltage using PI control.
- Convert the requested voltage into PWM motor effort.
- Track the distance traveled during navigation.
- Determine when to transition between navigation states.

Both motor tasks receive wheel speed corrections
from the line task. This allows the motors to be
controlled independently while working together
to steer the robot.

### Line Task

The line task is responsible for processing
measurements from the line sensor array and IMU.

The ADC measurements from the 13 line sensors are
normalized using the black and white calibration
values. These normalized measurements are used
to calculate the position of the line relative
to the robot.

The line task performs the following functions:

- Calculate the line centroid.
- Detect black bars, half bars, and white backgrounds.
- Calculate wheel speed corrections for line following.
- Control the yaw rate during lane changes.
- Calculate heading corrections during pivot maneuvers.
- Track the accumulated heading change inside the loop.

The calculated wheel speed correction is stored
in a shared variable that is accessed by both
motor tasks.

### Wall Detector Task

The wall detector task is responsible for measuring
the distance between Romi and the wall inside the
parking garage.

The ultrasonic sensor is activated when the motor
tasks request wall detection. An external interrupt
is used to record the rising and falling edges of
the echo signal.

The measured pulse duration is used to calculate
the distance to the wall.

Once the measured distance reaches 4 cm or less,
the wall detection flag is set. The motor tasks
use this flag to transition to the next maneuver.

### Garbage Collector Task

The garbage collector task assists with memory
management by reclaiming unused memory during
program execution.

This is important because the MicroPython firmware
runs on a microcontroller with limited memory.
The garbage collector is assigned the lowest
priority to reduce interference with the control
and navigation tasks.

### Inter-Task Communication

The tasks communicate through a shared Python
dictionary initialized in main.py.

This dictionary contains controller gains, sensor
measurements, wheel speed requests, and Boolean
flags used to coordinate the different maneuvers.

Some of the important shared variables are
shown below.

| Shared Variable | Purpose |
|---|---|
| setpoint_delta | Wheel speed correction calculated by the line task. |
| omega_L | Measured left wheel angular velocity. |
| omega_R | Measured right wheel angular velocity. |
| omega_L_est | Estimated left wheel angular velocity. |
| omega_R_est | Estimated right wheel angular velocity. |
| request_line_follow | Requests line-following behavior. |
| request_lane_change | Requests a lane change. |
| lane_change_complete | Indicates that the lane change is complete. |
| detect_wall | Activates the wall detector task. |
| wall_detected | Indicates that the wall has been detected. |
| black_bar_detected | Indicates that a black bar has been detected. |
| half_bar_detected | Indicates that a half bar has been detected. |
| white_detected | Indicates that a white background has been detected. |
| requested_pivot_angle | Specifies the desired heading during a pivot. |
| pivot_requested | Requests a pivot maneuver. |
| pivot_complete | Indicates that the desired heading has been reached. |
| loop_angle | Accumulated change in heading while traveling through the loop. |
| loop_complete | Indicates that the required heading change through the loop has been reached. |

The shared dictionary allows the tasks to exchange
information without directly calling each other's
functions. This helps separate sensor processing,
motor control, and navigation logic.

### Task Scheduling

Once all the tasks have been initialized, they
are added to the scheduler task list.

The priority scheduler is continuously called
inside the main program.

```python
while True:
    task_list.pri_sched()
```

Each task yields control back to the scheduler
after executing a portion of its state machine.
This allows the different tasks to operate
cooperatively throughout the course.

Task profiling is also enabled to monitor the
execution time and scheduling performance of
each task.


## Task Diagram

The task diagram shows how the five scheduled tasks
communicate with each other during course navigation.
Each task has an assigned priority, period, and
specific set of responsibilities.

<p align="center">
  <img src="task_diagram.png" width="950" alt="Task Diagram">
</p>

<p align="center">
  <em>Figure 3: Task diagram showing task priorities,
  periods, hardware ownership, and shared variables.</em>
</p>

### Task Responsibilities and Hardware Ownership

| Task | Priority | Period | Hardware Ownership |
|---|---:|---:|---|
| Wall Detector Task | 3 | 20 ms | HC-SR04 ultrasonic sensor |
| Left Motor Task | 2 | 10 ms | Left DC motor and encoder |
| Right Motor Task | 2 | 10 ms | Right DC motor and encoder |
| Line Task | 1 | 15 ms | QTR-HD-13A line sensor and BNO055 IMU |
| Garbage Collector Task | 0 | 50 ms | None |

### Communication Between Tasks

The motor tasks are responsible for controlling
the individual wheels and determining which maneuver
Romi should perform based on its progress through
the course.

The line task processes measurements from the line
sensor array and IMU. These measurements are used
to calculate wheel speed corrections for line
following, lane changes, and pivot maneuvers.

The wheel speed correction is stored in the shared
variable setpoint_delta, which is accessed by both
motor tasks. The correction is subtracted from the
left wheel speed setpoint and added to the right
wheel speed setpoint.

When Romi enters the parking garage, the motor
tasks activate the wall detector task through the
detect_wall flag. Once the ultrasonic sensor
measures a distance of 4 cm or less, the wall
detector task raises the wall_detected flag.

The motor tasks use this flag to transition to
the next maneuver.

Each motor task also contains a PI controller and
a disturbance observer. The observer estimates
the angular velocity of the wheel, which is used
as feedback for the motor controller.

The garbage collector operates as a separate task
with the lowest priority to assist with memory
management.

All tasks communicate through a shared Python
dictionary, allowing sensor measurements, control
commands, and state transition flags to be
exchanged between tasks.


## State Machine

Finite state machines (FSMs) were used to organize
the different operations required for course navigation.
Each state performs a specific operation and transitions
to another state once the required conditions are met.

Three state machines were developed for the motor,
line, and wall detector tasks.

### TaskMotor

<p align="center">
  <img src="TaskMotor.png" width="950" alt="Motor Task FSM">
</p>

<p align="center">
  <em>Figure 4: State transition diagram for the motor task.</em>
</p>

The motor task consists of ten states that control the
different maneuvers performed by Romi throughout the
course. Both the left and right motor tasks use the
same state machine while independently controlling
their respective motors.

| State | Operation |
|---|---|
| S0 | Initialization |
| S1 | Line following |
| S2 | Lane change |
| S3 | Move forward |
| S4 | Pivot 90 degrees clockwise |
| S5 | Pivot 90 degrees counterclockwise |
| S6 | Pivot 180 degrees |
| S7 | Pivot 45 degrees clockwise |
| S8 | Reverse |
| S9 | Stop |

State transitions are determined by the distance
traveled, elapsed time, sensor measurements, and
shared flags.

Several states are reused throughout the course.
For example, the line-following state is used during
the initial navigation, loop, and slalom sections.
Shared flags are used to determine which maneuver
should be performed next.

### TaskLine

<p align="center">
  <img src="TaskLine.png" width="800" alt="Line Task FSM">
</p>

<p align="center">
  <em>Figure 5: State transition diagram for the line task.</em>
</p>

The line task consists of four states and is responsible
for processing measurements from the line sensor array
and IMU.

| State | Operation |
|---|---|
| S0 | Initialization |
| S1 | Compute centroid |
| S2 | Update wheel speed setpoints |
| S3 | Exit |

During normal operation, the task alternates between
computing the centroid and updating the wheel speed
setpoints.

Depending on the requested maneuver, the wheel speed
correction is calculated using centroid feedback,
yaw rate feedback, or heading feedback.

The calculated correction is stored in the shared
variable `setpoint_delta`, which is used by both
motor tasks.

### TaskWall

<p align="center">
  <img src="TaskWall.png" width="700" alt="Wall Detector Task FSM">
</p>

<p align="center">
  <em>Figure 6: State transition diagram for the wall detector task.</em>
</p>

The wall detector task consists of three states and
is responsible for detecting the wall inside the
parking garage using the ultrasonic sensor.

| State | Operation |
|---|---|
| S0 | Initialization |
| S1 | Compute distance |
| S2 | Exit |

The task remains in the initialization state until
wall detection is requested by the motor tasks.

Once activated, the ultrasonic sensor measures the
distance to the wall. When the measured distance is
4 cm or less, the `wall_detected` flag is set to True.

The motor tasks use this flag to transition to the
next maneuver. The wall detector then returns to
its initialization state.

### State Machine Coordination

The three state machines operate together through
cooperative multitasking. The motor tasks determine
the required maneuvers, while the line and wall
detector tasks provide the necessary sensor feedback.

Separating the software into individual state machines
made it easier to test, troubleshoot, and modify
individual behaviors throughout development.


## Closed-Loop Motor Control

Closed-loop control was used to regulate the angular
velocity of the left and right motors. Each motor
has its own proportional-integral (PI) controller,
which adjusts the motor effort based on the
difference between the desired and estimated
angular velocity.

An outer-loop controller adjusts the wheel speed
setpoints depending on the maneuver being performed,
while the inner-loop controller regulates the speed
of each motor.

<p align="center">
  <img src="controller.png" width="950" alt="Closed-Loop Controller Block Diagram">
</p>

<p align="center">
  <em>Figure 7: Block diagram of the closed-loop motor
  control system.</em>
</p>

### Proportional-Integral Controller

The PI controller calculates the required motor voltage
based on the angular velocity error.

The proportional term responds to the current error,
while the integral term accumulates the error over
time to reduce steady-state error.

The motor controller uses the following equation:

$$
e_k = \omega_{sp,k} - \hat{\omega}_k
$$

$$
a_k = K_p e_k + K_i \Delta t I_k
$$

Where:

| Variable | Description |
|---|---|
| e | Angular velocity error |
| ω_sp | Desired wheel angular velocity |
| ω̂ | Estimated wheel angular velocity |
| Kp | Proportional gain |
| Ki | Integral gain |
| Δt | Controller sampling period |
| I | Accumulated error |
| a | Unsaturated motor voltage request |

The estimated angular velocity is obtained from the
disturbance observer rather than directly using the
measured encoder velocity.

### Controller Gains

The proportional and integral gains were selected
through testing and tuning of the motor response.

| Parameter | Value |
|---|---:|
| Motor proportional gain, Kp | 0.6 V/(rad/s) |
| Motor integral gain, Ki | 6.0 V/rad |
| Motor task period | 10 ms |
| Maximum controller voltage | 6.0 V |
| Minimum controller voltage | -6.0 V |

The proportional gain determines how strongly the
controller responds to the current velocity error.
Increasing the proportional gain produces a larger
correction but can also cause overshoot or oscillation.

The integral gain helps reduce steady-state error
by accumulating the velocity error over time.

### Voltage Saturation

The voltage requested by the PI controller is limited
to prevent the requested motor effort from exceeding
the configured voltage limits.

$$
a_k^* = \min(\max(a_k,V_{min}),V_{max})
$$

The upper and lower voltage limits were set to
+6.0 V and -6.0 V in the final implementation.

### Anti-Windup

Integral windup occurs when the integral term continues
to accumulate error while the controller output is
saturated. This can result in excessive overshoot
and slow recovery when the controller is no longer
saturated.

A conditional integration method was implemented
to prevent integral windup.

The saturation residual is calculated as:

$$
r_k = a_k-a_k^*
$$

The integration gate is determined using:

$$
\gamma_k =
\begin{cases}
1, & e_k r_k \leq 0 \\
0, & e_k r_k > 0
\end{cases}
$$

The integral term is then updated using:

$$
I_{k+1}=I_k+\gamma_k e_k
$$

When the controller is not saturated, the integral
term is updated normally.

When the controller is saturated, integration is
disabled if the error would cause the controller
to move further into saturation.

Integration is still allowed if the error helps
bring the controller output out of saturation.

### PWM Conversion

The saturated voltage request is converted into a
pulse-width modulation (PWM) duty cycle before being
sent to the motor driver.

$$
Effort = \frac{a_k^*}{V_{supply}}\times100
$$

The voltage scaling value used in the motor
controller is 6.0 V.

The motor effort ranges from -100% to +100%.
A positive effort drives the motor forward, while
a negative effort drives the motor in reverse.

A PWM frequency of 20 kHz is used to control
both motors.

### Inner-Loop and Outer-Loop Control

The control system consists of an inner-loop motor
velocity controller and an outer-loop navigation
controller.

The outer-loop controller determines the correction
required for each maneuver. The inner-loop controller
then adjusts the motor effort to achieve the requested
wheel angular velocity.

Three main outer-loop control methods are used:

| Maneuver | Feedback | Control Method |
|---|---|---|
| Line following | Line sensor centroid | PI control |
| Lane change | IMU yaw rate | Proportional control |
| In-place pivot | IMU heading | PI control |

During line following and lane changes, the wheel
speed setpoints are calculated as:

$$
\omega_{sp,L}=\omega_{base}-\Delta\omega
$$

$$
\omega_{sp,R}=\omega_{base}+\Delta\omega
$$

Where Δω is the wheel speed correction calculated
by the line task.

During an in-place pivot, the wheel speed
setpoints are calculated as:

$$
\omega_{sp,L}=-\Delta\omega
$$

$$
\omega_{sp,R}=\Delta\omega
$$

This allows the two wheels to rotate in opposite
directions, turning Romi without requiring forward
movement.

### Outer-Loop Controller Gains

| Controller | Kp | Ki |
|---|---:|---:|
| Motor velocity | 0.6 | 6.0 |
| Line following | 0.25 | 1.0 |
| Lane change | 0.6 | 0 |
| Pivot heading | 15 | 1.0 |

The outer-loop controllers allow Romi to adjust its
movement based on sensor feedback, while the
inner-loop controllers regulate the individual
wheel speeds.

### Disturbance Observer Feedback

A discrete disturbance observer is implemented
within each motor task. The observer uses the
requested motor voltage and measured encoder
position to estimate the angular velocity of
the corresponding motor.

The estimated angular velocity is then used as
feedback for the PI controller.

The observer design and implementation are
discussed further in the State Observer section.



## Line Following

Line following was implemented using the Pololu
QTR-HD-13A reflectance sensor array. The sensor array
contains 13 analog sensors spaced 4 mm apart.

The objective of the line-following controller is to
minimize the lateral distance between the center of
the robot and the center of the black line by adjusting
the angular velocity of each wheel.

### Sensor Data Acquisition

The analog voltage from each of the 13 sensors is
measured using the analog-to-digital converter (ADC)
on the Nucleo microcontroller.

Ten samples are collected from each sensor and averaged
to reduce the effect of measurement noise. A timer
configured at 5 kHz is used for ADC sampling.

The infrared emitters are turned on during measurements
and turned off after data collection to reduce power
consumption.

### Sensor Calibration

Before navigating the course, the line sensor array
is calibrated using the black and white surfaces
of the track.

The calibration process consists of the following steps:

1. Place the sensor array over a black surface.
2. Record the average ADC reading from each sensor.
3. Place the sensor array over a white surface.
4. Record the average ADC reading from each sensor.
5. Save the calibration values to line_calibration.json.

The calibration values are loaded during program
initialization so that calibration does not need to
be repeated every time the program is started,
provided the sensing conditions remain unchanged.

### Normalization of Sensor Measurements

Since each sensor may produce different ADC readings
under the same conditions, the measurements are
normalized using the individual black and white
calibration values.

$$
q_i=\frac{a_i-W_i}{B_i-W_i}
$$

Where:

| Variable | Description |
|---|---|
| a_i | Current ADC measurement |
| W_i | White surface calibration value |
| B_i | Black surface calibration value |
| q_i | Normalized sensor measurement |

The normalized measurements are limited between
zero and one.

$$
w_i=\min(\max(q_i,0),1)
$$

A weight closer to zero indicates a white surface,
while a weight closer to one indicates a black
surface.

### Line Centroid Calculation

The position of the black line is determined using
a weighted centroid calculation.

The 13 sensor positions are defined relative to
the center of the sensor array.

$$
y_i=24-4i
$$

where i ranges from 0 to 12 and the sensor positions
are measured in millimeters.

| Sensor | Position (mm) |
|---|---:|
| 1 | 24 |
| 2 | 20 |
| 3 | 16 |
| 4 | 12 |
| 5 | 8 |
| 6 | 4 |
| 7 | 0 |
| 8 | -4 |
| 9 | -8 |
| 10 | -12 |
| 11 | -16 |
| 12 | -20 |
| 13 | -24 |

The estimated line position is calculated as:

$$
\hat{y}=\frac{\sum_{i=1}^{13}y_iw_i}
{\sum_{i=1}^{13}w_i}
$$

A centroid of zero indicates that the line is
centered underneath the sensor array. A positive
or negative centroid indicates that the line is
offset from the center.

If the sum of the weights is zero, the centroid
is considered invalid and is set to zero.

### Line Following Controller

A proportional-integral (PI) controller is used to
minimize the measured centroid.

The desired centroid is set to zero, and the
controller calculates a wheel speed correction
based on the measured lateral error.

Using the sign convention implemented in the code:

$$
e_k=0-(-\hat{y}_k)=\hat{y}_k
$$

$$
\Delta\omega_k=K_pe_k+K_i\Delta t I_k
$$

The calculated wheel speed correction is limited
between -6 and +6 rad/s.

| Controller Parameter | Value |
|---|---:|
| Desired centroid | 0 mm |
| Proportional gain | 0.25 (rad/s)/mm |
| Integral gain | 1.0 (rad/s)/(mm·s) |
| Controller sampling parameter | 15 ms |
| Maximum correction | 6 rad/s |
| Minimum correction | -6 rad/s |

The proportional term responds to the current line
position, while the integral term helps correct
persistent lateral errors.

Conditional integration anti-windup is also used
to prevent the integral term from continuing to
accumulate when the controller is saturated.

### Wheel Speed Correction

The calculated wheel speed correction is stored
in the shared variable setpoint_delta.

The left and right motor speed setpoints are
calculated using:

$$
\omega_{sp,L}=\omega_{base}-\Delta\omega
$$

$$
\omega_{sp,R}=\omega_{base}+\Delta\omega
$$

When the robot is centered on the line and the
correction is zero, both wheels have the same
angular velocity setpoint.

When a lateral error is detected, one wheel
speeds up while the other slows down, allowing
the robot to steer back toward the line.

### Track Feature Detection

In addition to calculating the centroid, the
line sensor array is used to detect different
features throughout the course.

The average ADC reading across all 13 sensors
and the average readings at both ends of the
sensor array are used to distinguish between
different track features.

| Track Feature | Detection Condition |
|---|---|
| Black bar | Overall average and both edge averages are at least 1600 ADC counts. |
| Half bar | Overall average is at least 1000 ADC counts and at least one edge average is at least 1600. |
| White background | Overall average is less than or equal to the calibrated white average plus 50 ADC counts. |

When one of these features is detected, the
corresponding shared flag is updated.

These flags are used by the motor tasks to
determine when to transition between different
navigation states.

When a white background is detected during
normal line following, the wheel speed correction
is set to zero and the centroid controller
is reset.

### Line Following Speed

Different base wheel speeds were used throughout
the course depending on the required maneuver.

| Course Section | Base Wheel Speed |
|---|---:|
| Initial line following | 7.5 rad/s |
| After lane change | 5.0 rad/s |
| Parking garage exit | 4.0 rad/s |
| Loop navigation | 7.0 rad/s |
| Slalom navigation | 6.0 rad/s |

The wheel speeds were adjusted throughout development
to balance course completion time and the reliability
of line detection.

Higher speeds reduce completion time but make it
more difficult for the controller to correct large
lateral errors, especially when navigating curves.

### Line Following Performance

The line-following controller is used throughout
multiple sections of the course, including the
initial straight path, the circular loop, and
the slalom.

Using sensor calibration, centroid feedback, and
independent closed-loop motor control allows Romi
to continuously adjust its direction while following
the designated path.



## State Observer

A discrete disturbance observer was implemented to
improve closed-loop motor velocity control and reduce
the effects of encoder quantization error.

The observer estimates the angular velocity of each
motor using the requested motor voltage and measured
encoder position. The estimated angular velocity is
then used as feedback for the PI motor controller
instead of directly using the encoder velocity.

### Encoder Quantization Error

The original method of calculating angular velocity
was based on the change in encoder position over
a specified sampling period.

$$
\omega_k=\frac{\theta_k-\theta_{k-1}}{\Delta t}
$$

Since the encoder measures rotation using discrete
counts, the calculated angular velocity can fluctuate
between measurements.

This problem is more noticeable at low motor speeds
because fewer encoder counts occur during each
sampling period.

Using these velocity measurements directly for
closed-loop control can cause unnecessary changes
in the motor voltage.

The observer reduces this problem by estimating
the motor velocity using a mathematical model
of the system.

### Motor Model

The DC gearmotor was modeled as a first-order
system using the motor parameters determined
experimentally in Lab 5.

The transfer function of the motor is:

$$
\frac{\Omega(s)}{V(s)}
=\frac{K_m}{\tau s+1}
$$

Where:

| Variable | Description |
|---|---|
| K_m | Steady-state motor gain |
| τ | Motor time constant |
| V | Motor voltage |
| Ω | Motor angular velocity |

The measured motor time constant was approximately
42 ms.

The continuous-time motor model was converted into
a discrete-time state-space model using MATLAB
with a sampling period of 10 ms.

### Observer State Vector

The disturbance observer estimates three motor states:

$$
\hat{x}_k=
\begin{bmatrix}
\hat{\omega}_k\\
\hat{\theta}_k\\
\hat{d}_k
\end{bmatrix}
$$

| State | Description |
|---|---|
| ω̂ | Estimated motor angular velocity |
| θ̂ | Estimated motor angular position |
| d̂ | Estimated disturbance |

The additional disturbance state allows the observer
to account for disturbances and differences between
the mathematical motor model and the actual motor.

### Discrete Observer Model

The observer state is updated using the following
discrete state-space equation:

$$
\hat{x}_{k+1}=A_o\hat{x}_k+B_ow_k
$$

The known-information vector consists of the
saturated motor voltage command and measured
encoder position.

$$
w_k=
\begin{bmatrix}
V_k\\
\theta_k
\end{bmatrix}
$$

The observer matrices were developed using MATLAB
and implemented in MicroPython using the ulab
numerical computing library.

The observer matrix used in the final implementation
is:

$$
A_o=
\begin{bmatrix}
0.788128 & -1.558780 & 0.008899\\
0.008899 & 0.682458 & 0.0000463\\
0 & -68.411442 & 1
\end{bmatrix}
$$

The input matrix is:

$$
B_o=
\begin{bmatrix}
0.794521 & 1.558780\\
0.004130 & 0.317542\\
0 & 68.411442
\end{bmatrix}
$$

The estimated angular velocity is obtained from
the first element of the observer state vector.

$$
\hat{\omega}_k=
\begin{bmatrix}
1 & 0 & 0
\end{bmatrix}
\hat{x}_k
$$

### Observer Implementation

An independent observer is initialized for each
motor inside the motor task.

The observer state vector is initially set to zero.
During each motor control update, the following
operations are performed:

1. Update the encoder measurements.
2. Obtain the estimated angular velocity from
   the observer.
3. Calculate the velocity error using the desired
   and estimated angular velocities.
4. Calculate the required motor voltage using
   the PI controller.
5. Convert the voltage command into PWM motor effort.
6. Update the observer using the saturated voltage
   command and measured encoder position.
7. Repeat the process during the next motor
   control update.

The observer update is implemented in observer.py
using the following matrix calculation:

```python
self.x_hat = (
    np.dot(self.Ao, self.x_hat)
    + np.dot(self.Bo, w)
)
```

The estimated angular velocity is then extracted
from the first element of the state vector.

```python
omega_hat = self.x_hat[0, 0]
```

### Observer Feedback Testing

The observer was tested during Lab 9 by comparing
the motor step response using direct encoder velocity
feedback and observer-estimated velocity feedback.

The left motor was tested at angular velocity
setpoints of 2 rad/s and 12 rad/s.

The same controller gains were used during the
comparison.

| Testing Parameter | Value |
|---|---:|
| Low-speed setpoint | 2 rad/s |
| High-speed setpoint | 12 rad/s |
| Proportional gain | 0.5 V/(rad/s) |
| Integral gain | 6.0 V/rad |
| Sampling period | 10 ms |

### Low-Speed Response

<p align="center">
  <img src="observer_2rad_before.png" width="750" alt="Original Low-Speed Motor Response">
</p>

<p align="center">
  <em>Original motor controller using direct encoder
  velocity feedback at 2 rad/s.</em>
</p>

<p align="center">
  <img src="observer_2rad_after.png" width="750" alt="Low-Speed Observer Response">
</p>

<p align="center">
  <em>Discrete PI controller using observer velocity
  feedback at 2 rad/s.</em>
</p>

At low motor speeds, the directly measured encoder
velocity fluctuates around the requested setpoint.

Using observer velocity feedback produces a smoother
velocity estimate and reduces the fluctuations in
the commanded motor voltage.

This is beneficial during low-speed maneuvers,
such as parking garage navigation and pivoting,
where consistent motor control is important.

### High-Speed Response

<p align="center">
  <img src="observer_12rad_before.png" width="750" alt="Original High-Speed Motor Response">
</p>

<p align="center">
  <em>Original motor controller using direct encoder
  velocity feedback at 12 rad/s.</em>
</p>

<p align="center">
  <img src="observer_12rad_after.png" width="750" alt="High-Speed Observer Response">
</p>

<p align="center">
  <em>Discrete PI controller using observer velocity
  feedback at 12 rad/s.</em>
</p>

At higher motor speeds, more encoder counts are
recorded during each sampling period. This improves
the relative resolution of the direct encoder
velocity measurement.

As a result, the improvement in velocity feedback
is less noticeable at 12 rad/s compared to 2 rad/s.
However, the observer still provides smoother
velocity feedback and motor voltage commands.

### Observer Verification

The observer matrices were verified by comparing
the numerical results from MATLAB with the results
obtained on the Nucleo microcontroller.

Additional testing was performed to verify the
observer reset, controller saturation, anti-windup,
and cooperative task scheduling.

The following task profiling results were obtained
during Lab 9.

| Parameter | Measured Value |
|---|---:|
| Motor task period | 10 ms |
| Average execution duration | 1.38 ms |
| Execution duration standard deviation | 0.2 ms |
| Average task latency | 2.0 ms |
| Task latency standard deviation | 2.1 ms |

### Limitations and Design Considerations

Although reducing the sampling period improved the
resolution of the motor response, it also increased
the latency of other scheduled tasks.

Since the motor time constant is approximately
42 ms, the 10 ms sampling period provides a limited
number of controller updates during the transient
response.

The 10 ms period was retained to balance motor
control performance with the timing requirements
of the other tasks.

### Final Implementation

The disturbance observer was integrated into both
motor tasks for the final Romi project.

The estimated angular velocity is used for
closed-loop motor control during line following,
lane changes, forward movement, pivoting, and
reversing.

Direct encoder measurements are still used for
tracking traveled distance during navigation.

The observer provides smoother velocity feedback,
particularly at low speeds, without requiring
additional hardware.


## Testing and Results

Testing was performed throughout the development of
Romi to evaluate individual maneuvers before combining
them into a complete navigation sequence.

Individual testing included line following, lane changes,
pivot turns, wall detection, cup placement, loop
navigation, and reversing.

Once the individual maneuvers were implemented, full
course testing was performed to evaluate the reliability
and completion time of the robot.

### Checkpoint Results

| Checkpoint | Trial 1 | Trial 2 | Trial 3 |
|---|---|---|---|
| CP#0 | 0:00 | 0:00 | 0:00 |
| CP#1 | | | |
| CP#2 | | | |
| CP#3 | | | |
| CP#4A | | | |
| CP#4B | | | |
| CP#4C | | | |
| CP#4D | | | |
| CP#5 | | | |
| CP#6 | | | |
| CP#7 | | | |
| CP#8 | | | |
| Penalties | | | |
| Final Adjusted Time | | | |

### Maneuver Performance

| Maneuver | Result | Observations |
|---|---|---|
| Initial line following | | |
| Lane change | | |
| Parking garage | | |
| Cup placement | | |
| Loop navigation | | |
| Slalom | | |
| Final pivot and reverse | | |

### Results Discussion

Throughout testing, adjustments were made to the
controller gains, wheel speed setpoints, and state
transition conditions to improve course navigation.

Reliability was prioritized over speed to reduce
the likelihood of missing checkpoints or failing
to complete a maneuver.

---

## Demonstration Videos


### Recorded Trial 1

<p align="center">
  <iframe width="100%" height="400"
    src="https://www.youtube.com/embed/zXPYiqfIIpg"
    title="Romi Autonomous Navigation - Trial 1"
    allowfullscreen>
  </iframe>
</p>

<p align="center">
  <em>Trial 1: Autonomous navigation of the Romi robot
  through the term project course.</em>
</p>

[Watch Trial 1 on YouTube](https://www.youtube.com/watch?v=zXPYiqfIIpg)



### Recorded Trial 2

<p align="center">
  <iframe width="100%" height="400"
    src="https://www.youtube.com/embed/6QSoiZG8FJI"
    title="Romi Autonomous Navigation - Trial 2"
    allowfullscreen>
  </iframe>
</p>

<p align="center">
  <em>Trial 2: Autonomous navigation of the Romi robot
  through the term project course.</em>
</p>

[Watch Trial 2 on YouTube](https://www.youtube.com/watch?v=6QSoiZG8FJI)


### Recorded Trial 3

<p align="center">
  <iframe width="100%" height="400"
    src="https://www.youtube.com/embed/WNGO13G-xmQ"
    title="Romi Autonomous Navigation - Trial 3"
    allowfullscreen>
  </iframe>
</p>

<p align="center">
  <em>Trial 3: Autonomous navigation of the Romi robot
  through the term project course.</em>
</p>

[Watch Trial 3 on YouTube](https://www.youtube.com/watch?v=WNGO13G-xmQ)



## Challenges and Improvements

Throughout the development of Romi, several challenges
were encountered involving motor control, sensor
measurements, navigation, and task scheduling.

Testing individual maneuvers allowed us to identify
problems and make adjustments before combining them
into the complete navigation sequence.

### Motor Velocity Quantization

One of the challenges with the original motor controller
was the variation in measured angular velocity caused
by encoder quantization. This was especially noticeable
at low motor speeds, where fewer encoder counts were
recorded during each sampling period.

To reduce this effect, a discrete disturbance observer
was implemented. The estimated angular velocity
provided smoother feedback for the PI controller
and reduced fluctuations in the commanded motor
voltage.

### Integral Windup

When the requested motor voltage exceeded the
controller limits, the integral term could continue
to accumulate error. This could result in overshoot
and slow recovery.

A conditional integration anti-windup method was
implemented to prevent the integral term from
increasing when the controller was being driven
further into saturation.

### Line Following and Controller Tuning

During testing, Romi experienced difficulty following
the black line at higher speeds, particularly around
curves.

The line-following controller gains and base wheel
speeds were adjusted to improve stability. Different
wheel speeds were selected for different sections
of the course rather than using a constant speed
throughout the entire course.

This allowed us to balance navigation reliability
with course completion time.

### Loop Navigation

One of the more challenging sections of the course
was the circular loop. During initial testing, Romi
would occasionally complete additional laps or fail
to exit the loop at the correct location.

The loop completion logic was modified to use both
the accumulated IMU heading change and the distance
traveled using encoder measurements.

The final implementation requires a clockwise heading
change of 360 degrees and a minimum traveled distance
of 1600 mm before exiting the loop.

Using both conditions helped prevent the robot from
exiting the loop prematurely.

### Distance Tracking

Accurately determining the distance traveled was
important for cup placement, loop navigation,
checkpoint detection, and reversing.

Differences between the estimated and actual traveled
distance required adjustments to the programmed
distance thresholds.

These thresholds were modified through course testing
to improve the positioning of Romi before transitioning
to the next maneuver.

### Pivot Accuracy

Pivot maneuvers required Romi to reach a specified
heading before continuing to the next state.

A PI heading controller was implemented using
measurements from the IMU. The controller adjusts
the wheel speed setpoints until the heading error
is within 0.03 radians, approximately 1.72 degrees.

Although the small angular tolerance improves
positioning accuracy, it can also increase the
time required to complete a pivot.

### Task Scheduling and Latency

Reducing the motor controller sampling period was
considered to improve the resolution of the motor
response.

However, testing showed that shorter sampling periods
increased the latency of other scheduled tasks.

A motor task period of 10 ms was retained to balance
motor control performance with the timing requirements
of the other tasks.

External interrupts were also used for the ultrasonic
sensor so that the wall detector task would not need
to continuously wait for the echo signal.

### Summary of Improvements

| Challenge | Improvement |
|---|---|
| Encoder quantization | Implemented a discrete disturbance observer. |
| Integral windup | Implemented conditional integration anti-windup. |
| Unstable line following | Adjusted controller gains and wheel speeds. |
| Additional loop laps | Combined IMU heading and encoder distance measurements. |
| Distance estimation errors | Adjusted distance thresholds through testing. |
| Pivot accuracy | Implemented closed-loop IMU heading control. |
| Task latency | Retained a 10 ms motor task period. |
| Ultrasonic sensor timing | Implemented external interrupts for echo detection. |

### Future Improvements

With additional development time, several improvements
could be made to further increase the reliability and
speed of Romi.

- Implement adaptive wheel speeds based on track curvature.
- Further optimize the line-following controller gains.
- Improve distance estimation to reduce positioning errors.
- Reduce the time required to complete pivot maneuvers.
- Improve loop exit detection to prevent additional laps.
- Reduce sensor acquisition time and task latency.
- Perform additional full-course trials to evaluate repeatability.

The main goal throughout development was to improve
the reliability of Romi while maintaining a reasonable
course completion time.



## Conclusion

The objective of this project was to design and program
an autonomous Romi robot capable of navigating a course
consisting of several different maneuvers. This was
accomplished by combining closed-loop motor control,
sensor feedback, finite state machines, and cooperative
multitasking.

Throughout the project, several improvements were made
to increase the reliability of the robot. The disturbance
observer provided smoother motor velocity feedback,
while the discrete PI controller with anti-windup
improved motor control. The use of encoder measurements,
line sensors, IMU feedback, and ultrasonic measurements
allowed Romi to perform the required navigation maneuvers.

One of the main challenges was balancing course completion
time with reliability. Adjustments to controller gains,
wheel speeds, and state transition conditions were made
throughout testing to improve navigation.

With additional development time, further improvements
could be made to distance estimation, loop exit detection,
pivot completion time, and line-following performance
at higher speeds.

Overall, this project provided hands-on experience with
embedded programming, feedback control, sensor integration,
state estimation, and cooperative multitasking. It also
demonstrated the importance of testing and tuning individual
components before integrating them into a complete
mechatronic system.

