### Intro
  
This document is meant to clarify and explain the Holonomic drive class that is used to control the 2015 robot.  Rather than using the WPI library class RobotDrive, using this class allows the programmer to specify the number of wheels, their position, angles, and rolling element angles.  This added complexity allows for the class to have significantly more generality, so that it can be used for most holonomic drive systems imaginable.  Additionally, it has the ability to integrate a gyro so that driving controls are always relative to the driver, that is, no matter what direction the robot is facing, it will move in the direction that the driver pushes the joystick.

# 