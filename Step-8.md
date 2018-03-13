# Get Power as a function of time
[Home](https://github.com/siekmanj/2d-path-planning/wiki/Home)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[Energy of Flight Overview](https://github.com/siekmanj/2d-path-planning/wiki/Energy-of-Flight-Path)<br/><br/>
`function [powers] = GetPower(thrusts,powercurve,vprofile)`

This calculates the power that is being used at each of the
different time intervals
  
Input
  * `thrusts`: This is an array of how much thrust the craft needs to be
  producing at each time segment
  * `powercurves`: This is a 2d retrieval array that contains the data for
  the amount of power that is used at given values of thrust and velocity
  of the craft(experimentally obtained)(y = velocity, x = thrust)
  * `vprofile`: This is an array of the velocities at evenly spaced time
  intervals

Output
  * `powers`: An array of the same length as thrusts outlining the amount of
  power used at each time interval given a specific thrust and velocity value

## Idea
This function takes in the thrusts and then retrieves how much power is being used based on the different thrust and velocity values using the `interp2` function in matlab. This data will need to be experimentally obtained. For now it is just a 1:1 ratio between thrust and power yielding a plot like below:
![power vs time](https://github.com/siekmanj/2d-path-planning/blob/master/Matlab%20Trajectory%20Generation/Images/Trajectory%20Planning%20Images/Power.png?raw=true)
<br />
[Prev](https://github.com/siekmanj/2d-path-planning/wiki/Step-7)&nbsp;&nbsp;&nbsp;
[Next](https://github.com/siekmanj/2d-path-planning/wiki/Step-9)