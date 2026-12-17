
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

