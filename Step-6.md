# Parametrize Velocity Profile to be a function of time

`function [times] = VelocitiesToTimes(vprofile,dr)`

This function will take the velocities that are equally
spaced out over the time and will then create the times that correspond to
each of these points

Input: 
  * `vprofile`: velocity profile of velocities evenly spaced by arc
  length
  * `dr`: this is the length of an arc length step

Output:
  * `times`: array of time values that correspond to each of the different
  velocities in the profile

## Idea
For velocity as a function of displacement as we have as an input, the time at a given displacement x0 is given by:
<br /> 
![integrating to get time](http://latex.codecogs.com/gif.latex?t%20%3D%20%5Cint_%7B0%7D%5E%7Bx_%7B0%7D%7D%5Cfrac%7Bdx%7D%7Bv%28x%29%7D)
<br />
<br />
This operation is then repeated for each discrete point on the velocity profile using `trapz` to do the numerical integration in matlab.
<br />
<br />
Here is an example of the velocity profile as a function of time:<br />
![Velocity time profile](https://github.com/siekmanj/2d-path-planning/blob/master/Matlab%20Trajectory%20Generation/Images/Trajectory%20Planning%20Images/VelocityTime.png?raw=true)
<br />
[Prev](https://github.com/siekmanj/2d-path-planning/wiki/Step-5)&nbsp;&nbsp;&nbsp;
[Next](https://github.com/siekmanj/2d-path-planning/wiki/Step-7)