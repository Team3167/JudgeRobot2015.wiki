##  Intro
  
This document is meant to clarify and explain the Holonomic drive class that is used to control the 2015 robot.  Rather than using the WPI library class RobotDrive, using this class allows the programmer to specify the number of wheels, their position, angles, and rolling element angles.  This added complexity allows for the class to have significantly more generality, so that it can be used for most holonomic drive systems imaginable.  Additionally, it has the ability to integrate a gyro so that driving controls are always relative to the driver, that is, no matter what direction the robot is facing, it will move in the direction that the driver pushes the joystick.

## What is a holonomic drive train?

The two most common types of drive train, the component of the robot that allows it to use wheels to navigate the field, are the differential and holonomic drive trains.  A differential drive is that which is used by a car - the wheels are ordinary rubber wheels that can spin in one direction or the other.  By spinning the wheels in the same direction, the robot drives forward or backward.  By spinning them in opposite directions, the robot will turn.  By doing some combination of both, the robot can move and turn at the same time.  

However, although a differential drive train offers the advantage of improved traction, it cannot move in any direction arbitrarily.  For example, consider a car trying to drive sideways.  Instead, a holonomic drive train is one that can move in all directions, and rotate at the same time.  There are many different types of wheels, and many different configurations of them, that can achieve this result.  However, a holonomic drive will always consist of wheels with rolling elements, little rollers attached to the wheel.  Common wheels found in these drives are mecanum wheels, with rollers and 45 and -45 degrees, and omniwheels, which have rollers at 90 degrees (along the wheel).

## Why not use the supplied WPILib code?

The WPILib is the library of java classes useful for FRC applications 