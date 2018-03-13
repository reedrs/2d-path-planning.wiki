# Maximum Allowable Speed for Corners
[Home](https://github.com/siekmanj/2d-path-planning/wiki/Home)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[Energy of Flight Overview](https://github.com/siekmanj/2d-path-planning/wiki/Energy-of-Flight-Path)<br/><br/>
`function [vmax] = GetMaxVelocity(radCurvature,fc)`

This function will calculate the maximum velocity that the
UAV can fly such that the maximum force is still sufficient to provide the
centripetal force required as a function of the curvature

Input:
  * `radCurvature`: array with the radius of curvature at each of the
      points parametrized by arc length
  * `fc`: A struct with the following atrributes
      * thrust: Thrust in N
      * mass: Mass of copter in kg
      * density: Density of air in kg/m^3
      * cd: Coefficient of drag for copter
      * refarea: Drag reference area

 Output:
   * `vmax`: This is an array of the maximum velocities the drone can fly at
    based on turning at each point

## Idea
Find vmax at each point such that the max thrust that the drone can supply is sufficient to provide the centripetal accelleration.<br />

It is assumed that there is no motion in the z axis which means that the the max horizontal thrust is defined as:<br /><br />
![Horizontal Force equation](http://latex.codecogs.com/gif.latex?F_%7Bhorizmax%7D%3DF_%7Bthrust%7D%5Ccos%20%28%5Carcsin%20%28%5Cfrac%7Bmg%7D%7BF_%7Bthrust%7D%7D%29%29)<br /><br />
Then, using the equations for centripetal force, the maximum velocity that the craft would be able to travel and still corner at any given point is found by solving for vmax in the following equations:<br />
![centripetal Force](http://latex.codecogs.com/gif.latex?F_%7Bc%7D%20%3D%20%5Cfrac%7Bmv%5E%7B2%7D%7D%7Br%7D)<br />
![vmax equation](http://latex.codecogs.com/gif.latex?v_%7Bmax%7D%20%3D%20%5Csqrt%7B%5Cfrac%7BF_%7Bhorizmax%7Dr_%7Bcurve%7D%7D%7Bm%7D%7D)
<br />
An example of the vmax profile as a function of the arc length is given below with m/s on the y axis, and m on the x axis:
![vmax graph](https://github.com/siekmanj/2d-path-planning/blob/master/Matlab%20Trajectory%20Generation/Images/Trajectory%20Planning%20Images/MaxCurveVelocity.png?raw=true)
<br />
Note: These are test variables and don't necessarily correspond to a specific flight configuration
<br />
[Prev](https://github.com/siekmanj/2d-path-planning/wiki/Step-2)&nbsp;&nbsp;&nbsp;
[Next](https://github.com/siekmanj/2d-path-planning/wiki/Step-4)