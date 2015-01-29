##  Intro
  
This document is meant to clarify and explain the Holonomic drive class that is used to control the 2015 robot.  Rather than using the WPI library class RobotDrive, using this class allows the programmer to specify the number of wheels, their position, angles, and rolling element angles.  This added complexity allows for the class to have significantly more generality, so that it can be used for most holonomic drive systems imaginable.  Additionally, it has the ability to integrate a gyro so that driving controls are always relative to the driver, that is, no matter what direction the robot is facing, it will move in the direction that the driver pushes the joystick.

## What is a holonomic drive train?

The two most common types of drive train, the component of the robot that allows it to use wheels to navigate the field, are the differential and holonomic drive trains.  A differential drive is that which is used by a car - the wheels are ordinary rubber wheels that can spin in one direction or the other.  By spinning the wheels in the same direction, the robot drives forward or backward.  By spinning them in opposite directions, the robot will turn.  By doing some combination of both, the robot can move and turn at the same time.  

However, although a differential drive train offers the advantage of improved traction, it cannot move in any direction arbitrarily.  For example, consider a car trying to drive sideways.  Instead, a holonomic drive train is one that can move in all directions, and rotate at the same time.  There are many different types of wheels, and many different configurations of them, that can achieve this result.  However, a holonomic drive will always consist of wheels with rolling elements, little rollers attached to the wheel.  Common wheels found in these drives are mecanum wheels, with rollers and 45 and -45 degrees, and omniwheels, which have rollers at 90 degrees (along the wheel).

## Why not use the supplied WPILib code?

The WPILib is the library of java classes useful for FRC applications, and in most cases their classes work for anything we would like to do.  However, in this case, RobotDrive does not meet what we need from our drive train.  Firstly, by writing a more general program, we can ensure that future years that experiment with different drives will not need to develop new code for them, or re-derive the formulas we already have.  Additionally, it is impossible to guarantee that any drive train will be assembled perfectly.  For example, consider the possibility that a wheel is placed slightly off of its desired position.  Normally, this would negatively affect the driving of the robot.  However, this custom class will account for this possibility, and calculate a different signal to send to that motor.  

Additionally, this program will use direct encoder feedback from the wheels to allow PID controllers to control the wheels.  This will allow (hopefully) for smoother driving.

## How should the class be used?

The programmer does not need to understand how this class caries out its calculations in order to use it.  This section is intended to provide an overview of how to create an object of the class, and what methods to call to get it working.

The programmer should decide at this point if the driving should be field-centric or robot-centric.  A robot-centric drive is one that ignores the robots current heading.  So, pushing forward on the joystick will cause to move in the direction it is 'looking', even if that means towards the driver.  Additionally, if the robot if facing the driver, pushing right on the joystick will cause the robot to move left, since it is backwards.  This is a simpler system, since it requires no gyroscope.  However, attempting to drive a robot backwards in this manner on a field can prove to be extremely difficult, and so another option may be sought.  A field-centric drive system moves the robot based on the directions on the field, and thus do not depend on the robot's heading.  For example, pushing forward on the joystick causes the robot to move away from the driver, even if it is facing the driver.  Furthermore, pushing left causes the robot to move left, even if facing the driver.

Firstly, create an instance of the class. If the programmer has decided on a field-centric drive, ensure that a gyroscope is passed as a parameter.

    // Field centric drive
    HolonomicDrive drive = new HolonomicDrive(frequency, gyro);

    // Robot centric drive
    HolonomicDrive drive = new HolonomicDrive(frequency);

What is the frequency parameter?  This specifies how often the controller cycles every second.  As of 2015, this 60 Hz.  Ensure that you check this every year that a new controller is introduced.

Now that the drive is created, call the addWheel method inside of drive to add a wheel for every wheel on the robot.  There are two ways to do this:  with or without encoders.  When there is no encoder, the type of control is called 'open loop,' and if there is one, it's called 'closed loop.'

    // Add a wheel with a closed loop control
    public void addWheel(double xPos, double yPos, double wheelAngle, double rollerAngle,
        int motorChannel, int encoderChannelA, int encoderChannelB, boolean encoderReversed,
        double pulsesPerRev, double encoderGearRatio, double radius,
        double maxRotateSpeed, double frequency, double Kp, double Ki, 
        double Kd, double maxIntegral, double maxOutput, double cutoff)  

Measure xPos and yPos as the x and y coordinates of the wheel from the center of the robot (in inches).  The wheel angle is the angle made by the wheel's axis with the x-axis  (So, standard mecanum drive has this angle equal to 0 degrees).  The roller angle is slightly trickier.  Look at the roller touching the ground, and the angle between the roller axis and the wheel's axis is the roller angle (Again, on a mecanum wheel, this is either 45 degrees or -45 degrees).  The encoder gear ratio is the number of times the wheel rotates per encoder rotation (usually just one).  maxRotateSpeed is the maximum angular velocity of the wheel (See "Numbers" page for more on this).

'Frequency' is the same from before, the cycle frequency of the controller.  Kp, Ki, Kd, maxIntegral, and maxOutput are for the PIDController that will be handling the wheel.  See the page on PIDControllers for information on this.  Finally, cutoff is the cutoff frequency for the lowpass digital filter, see the page on filtering for more on this.

Adding a wheel with no encoder is the same, but without most of the parameters.  Your IDE should show you what you need to enter.

Once all of the wheels are added, call init().  Assuming your drive train makes physical sense, this will go on without a hitch and the drive train will be ready for use.  Now, you can use the drive method to specify the Robot's velocity in the x direction and the y direction, and its angular velocity.  So, if you want to simultaneously move forward at 1 in/s, right at 1 in/s, and rotate at 1 rad/s, call 

    drive.drive(1, 1, 1);

## Derivation

To start, here is an explanation of how a wheeler with rollers moves.  Normally, when a wheel is driven by a motor, it moved perpendicular to its axis.  However, a wheeler with rollers necessarily slips along the direction perpendicular to the axis of the roller, so the velocity of a mecanum wheel is solely along the roller axis.  Now, the component of the velocity perpendicular to this axis of the wheel (the direction it normally points for wheels without rollers) is given by the ordinary formula for velocity - distance divided by time.  Since the distance traveled in one period (the time required to complete a full rotation) is the circumference of the wheel, and since frequency is the reciprocal of period, the velocity of a wheel with rollers along the direction perpendicular to wheel axis is v = d/t = 2*pi*R/T = 2*pi*f*R = omega * R.  Here, omega is called the angular frequency and is defined as 2*pi*f.

So, using trigonometry, if the roller angle is called phi, the velocity of the wheel along the roller axis, driven at angular velocity omega, is v = -omega*R*sin(phi), where the negative sign is added so that positive rotations of the wheel move the robot backwards.  

The question we want to solve is the following:  If we want the robot to have a given velocity and angular velocity, what angular velocities do the wheels need to have?  Assuming the robot is a rigid body (it cannot deform), the velocity of any point (x, y) on the robot must be equal to the robots velocity, plus an additional term due to the robots rotation.  Therefore, we can calculate the velocity that a wheel must have to get the robot to move the way that we are requiring.

Now, since the wheels can only control the velocity along the roller axis, we will take the component of velocity along this axis and discard the rest.  It is assumed that this discarded component will be provided by the motion of the other wheels dragging the one in question along.  Rather than using trig, vector analysis is used here.  A vector is simply an arrow that has both a magnitude (a length) and a direction.  Using the wheel angle given as a parameter, a unit vector (magnitude of one) along the wheel's axis can be computed as

a_x = cos(wheelAngle)
a_y = sin(wheelAngle)

Then, this vector can be rotated through by the angle that the roller axis makes with the wheel axis to obtain a unit vector in the direction of the roller axis.  To rotate a vector through a coordinate system (called an active rotation), multiply it by a matrix:

[ cos(theta) -sin(theta) ]
[ sin(theta) cos(theta)  ] 

Now, to find the component of velocity along the roller axis, take the dot product of the wheel velocity we calculated from the robot velocity with this unit vector.  

Finally, use the original formula to calculate omega for this wheel.

omega = -v/sin(phi)R

Where v is the velocity of the wheel along the roller axis, found from the above dot product.  Now, this procedure can be repeated for all of the wheels, and we know how fast to spin each wheel.  This value is then either given to the PID controller in a closed loop control system, or divided by the maximum wheel angular velocity (so that it ranges from -1 to 1) and fed directly to the Jaguar speed controller.

One additional preliminary step is required for a field centric drive.  This derivation assumed that the velocity specified was relative to the robot, but if we know that robot's heading from a gyro, we can specify it in terms of the driver, then simply rotate that vector by the opposite of the robots heading using the above matrix. mark is a bitch