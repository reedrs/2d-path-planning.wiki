# Energy of Flight Path
## Overview
As we hope to maximize the flight that we are able to achieve on a single battery, the goal of the Energy of flight path system is to develop a way to quantify the energy that would be needed to fly a given calculated path in order to quantitatively compare different path planning algorithms. This is done by first adding a time value to each of the planned path points using an inverse kinematics approach from the flight characteristics of the drone to create a trajectory including the velocity of the drone at each point in time. Then, to calculate the energy, the thrust needed at each point in time is converted to the power draw as a function of time, and is then integrated over the flight time interval to yield the overall energy used in flying the given path. 

## Steps Overview
1. Control Point interpolation to form smooth path.
2. Calculate the radius of curvature as a function of arc length
3. Maximum speed to allow for cornering is calculated at each point
4. Backwards drag acceleration check ensures no reverse thrusting used
5. Final velocity profile calculated using forward acceleration check and efficiency velocity limits
6. Velocity profile parametrized as a function of time 
7. Using curvature and velocity at each point, thrust is calculated as a function of time
8. Using experimental thrust vs power curve, power consumption calculated as a function of time
9. Power integrated over flight time interval to yield total energy

![Spline](https://github.com/siekmanj/2d-path-planning/blob/master/Matlab%20Trajectory%20Generation/Images/Trajectory%20Planning%20Images/Spline.png?raw=true)







