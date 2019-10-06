# RPi+ROS Project

<img src="https://raw.githubusercontent.com/thebrothersproject/rpi-os-image/281c16b73f8d2ba8649c9dc63fd2dbf0e3b5e1e2/doc/2F538CC3-82A1-45FC-A77C-3FBEAA6F113D.jpeg" alt="System Block Diagram" width="464" height="352">

## This is a home-brew project to build an autonomously navigating, 2-wheeled robot using ROS.

The following nodes are planned:
### Pose
* Tracks position and orientation of robot in 2D-plane

### Perception
* Creates a map of the surroundings

### Planning
* Inputs: Pose, Perception, Target
* Outputs: Linear and angular velocities, duration

### Motor Control
* Inputs: Linear and angular velocities, duration
* Outputs: Motor control signals
    * See [my blog for instructions](http://shrprgrmr.blogspot.com/2018/05/fpv-rov-on-rpi-motor-control-with-python.html) on how to achieve simple motor control with an H-bridge in an open-loop fashion (i.e., no sensor feedback).
        * One of the problems with this design is accuracy of movement; giving a certain signal to the right-side motor creates a different output than giving the same signal to the left-side motor. One solution could be to implement some sort of calibration function between the Pose node and the Motor Control node (e.g., the Motor Control node tries to hit a speed of X, the Pose Module tells it what it actually hit, and then the Motor Control node adjusts accordingly until it's within a certain percentage of it's intent). This has the advantage that, theoretically, you could get near-equivalent performance out of a variety of hardware platforms. It also makes the robot more robust against performance degradation; for example, as the grease wears out on the axles, the distance outputted from a given power input will be reduced, and thus the accuracy of the motion would be compromised. The same idea applies to hardware variations (i.e., my motor is slightly different from yours, etc.).
        * Another solution which would probably be simpler to implement to use a more accurate (but more expensive) type of motor (e.g., stepper, or servo).