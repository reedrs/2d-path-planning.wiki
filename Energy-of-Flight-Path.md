# Energy of Flight Path
[Home](https://github.com/siekmanj/2d-path-planning/wiki/Home)
## Overview
As we hope to maximize the flight that we are able to achieve on a single battery, the goal of the Energy of flight path system is to develop a way to quantify the energy that would be needed to fly a given calculated path in order to quantitatively compare different path planning algorithms. This is done by first adding a time value to each of the planned path points using an inverse kinematics approach from the flight characteristics of the drone to create a trajectory including the velocity of the drone at each point in time. Then, to calculate the energy, the thrust needed at each point in time is converted to the power draw as a function of time, and is then integrated over the flight time interval to yield the overall energy used in flying the given path. 

## Steps Overview
[Step 1](https://github.com/siekmanj/2d-path-planning/wiki/Step-1). Control Point interpolation to form smooth path.<br />
[Step 2](https://github.com/siekmanj/2d-path-planning/wiki/Step-2). Calculate the radius of curvature as a function of arc length<br />
[Step 3](https://github.com/siekmanj/2d-path-planning/wiki/Step-3). Maximum speed to allow for cornering is calculated at each point<br />
[Step 4](https://github.com/siekmanj/2d-path-planning/wiki/Step-4). Backwards drag acceleration check ensures no reverse thrusting used<br />
[Step 5](https://github.com/siekmanj/2d-path-planning/wiki/Step-5). Forward acceleration check and efficiency velocity limits<br />
[Step 6](https://github.com/siekmanj/2d-path-planning/wiki/Step-6). Velocity profile parametrized as a function of time <br />
[Step 7](https://github.com/siekmanj/2d-path-planning/wiki/Step-7). Using curvature and velocity at each point, thrust is calculated as a function of time<br />
[Step 8](https://github.com/siekmanj/2d-path-planning/wiki/Step-8). Power consumption calculated as a function of time<br />
[Step 9](https://github.com/siekmanj/2d-path-planning/wiki/Step-9). Power integrated over flight time interval to yield total energy<br />

## Future Development<br />
Eventually, we hope to use this function as an objective function for some type of nonlinear constrained optimization algorithm like a genetic algorithm or biogeographical based optimization algorithm to try and find a global minimum for energy used by manipulating control points between a starting and ending waypoint. This approach was tried with the fmincon solver in matlab and it was found that it got stuck very easily in local minimums. Increasing the accuracy of the trajectory planning for the drone is another area where improvement is needed.
