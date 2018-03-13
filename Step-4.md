# Backwards Acceleration Filter
[Home](https://github.com/siekmanj/2d-path-planning/wiki/Home)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[Energy of Flight Overview](https://github.com/siekmanj/2d-path-planning/wiki/Energy-of-Flight-Path)<br/><br/>
`function [vmaxOut] = BackAccCheck(vmaxIn,fc,dr)`

This function will filter the max velocity profile backwards
  The goal of this function is to ensure that the vmax velocity profile
  for the multicopter never has a negative slope(acceleration), greater
  than air resistance is able to provide at that speed such that the
  multicopter will never be have to reverse thrust

Input:
  * `vmaxIn`: This is an array of the max allowable velocity values such that
  the mutlicopter has the capability to corner.
  * `dr`: This is the distance step between each of the individual velocity
  values
  * `fc`: A struct with the following atrributes
      * thrust: Thrust in N
      * mass: Mass of copter in kg
      * density: Density of air in kg/m^3
      * cd: Coefficient of drag for copter
      * refarea: Drag reference area

Output
  * `vmaxOut`: Array in the same form of vmaxIn after the filter has been run

## Idea
It is assumed that it is most efficient for the drone to never have the tangential component of thrust in the opposite direction of the motion of the drone on the path. This means that the negative slope/acceleration of the velocity profile can never be greater than the amount of accelleration that the air resistance alone can provide for the drone at that speed. Thus a filter can be run backwards on the velocity profile that helps to ensure that this is true.
<br />
First, the force of the drag as a function of the speed of the drone can be defined as outlined below:<br />
![Drag as a function of speed](http://latex.codecogs.com/gif.latex?F_%7Bd%7D%28v%29%20%3D%20Qv%5E%7B2%7D%20%5C%3A%5C%3A%20%5Ctextup%7Bwhere%7D%20%5C%3A%5C%3AQ%20%3D%20%5Cfrac%7BC_%7Bd%7D%5Crho%20A%7D%7B2%7D)<br />
With the maximum drag force as a function of velocity, the function iterates backwards through all of the points calculating the maximum allowable speed of the previous point and setting the value of it to that if the vmax value from the curvature calculation is greater.<br />
![vn-1max calc](http://latex.codecogs.com/gif.latex?v_%7Bn%7D%5E%7B2%7D%20%3D%20v_%7Bn-1max%7D%5E%7B2%7D-2a_%7Bd%7D%5CDelta%20r%20%5C%3A%5C%3A%5Ctextup%7Bwhere%7D%20%5C%3A%5C%3Aa_%7Bd%7D%20%3D%20%5Cfrac%7BF_%7Bd%7D%7D%7Bm%7D%20%5C%3A%5C%3A%20%5Ctextup%7Bthus%7D%20%5C%3A%5C%3A%20v_%7Bn-1max%7D%20%3D%20%5Csqrt%7Bv_%7Bn%7D%5E%7B2%7D&plus;%5Cfrac%7B2Qv_%7Bn%7D%5E%7B2%7D%5CDelta%20r%7D%7Bm%7D%7D)
<br />
Here is an example of the velocity profile as a function of arc length after running the backwards acceleration check:<br />
![Back Acc Check picture](https://github.com/siekmanj/2d-path-planning/blob/master/Matlab%20Trajectory%20Generation/Images/Trajectory%20Planning%20Images/BackAccCheck.png?raw=true)
<br />
[Prev](https://github.com/siekmanj/2d-path-planning/wiki/Step-3)&nbsp;&nbsp;&nbsp;
[Next](https://github.com/siekmanj/2d-path-planning/wiki/Step-5)