# Get Thrust as a function of time
[Home](https://github.com/siekmanj/2d-path-planning/wiki/Home)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[Energy of Flight Overview](https://github.com/siekmanj/2d-path-planning/wiki/Energy-of-Flight-Path)<br/><br/>
`function [thrusts] = GetThrusts(radCurvature,vprofile,times,fc,powercurve)`
<br />
<br />

This function will take in arrays with the velocity profile as
well as the radius of curvature at each of the given points. Then it takes
this data and will calculate the needed horizontal 2d force that is
required to attain/maintain these speeds and will then add the required
vertical component to remain stable in the z direction and will output the
thrust force required at each point ** NEED TO CONVERT TO TOTAL FORCE W/Z COMPONENT

Input: 
  * `radCurvature`: This is an array of the radius of curvature at all of the
  given points
  * `vprofile`: This is an array of the velocity at all of the given points
  * `fc`: Flight Characteristics
  * `powercurve`: This is a 2d array that contains all of the different power
  usages to obtain a certain thrust at a give velocity

Output: 
  * `thrusts`: This is an array of the thrusts(NOTE: this will be one shorter than the input arrays)

## Idea
This function finds the force that is required at each time value along the velocity profile:
<br />
<br />
The 2d tangential acceleration of the drone can be defined as:
<br />
![accelleration as a function of forces](http://latex.codecogs.com/gif.latex?a_%7Btan%7D%20%3D%20%5Cfrac%7B%5Csum%20F_%7Btan%7D%7D%7Bm%7D%20%3D%20%5Cfrac%7BF_%7Bthrusttan%7D-F_%7Bd%7D%7D%7Bm%7D%20%3D%20%5Cfrac%7B%5Csqrt%7BF_%7Bthrust%7D%5E%7B2%7D-F_%7Bc%7D%5E%7B2%7D%7D-F_%7Bd%7D%7D%7Bm%7D)
<br />
![Solve for F_Thrust](http://latex.codecogs.com/gif.latex?%5Ctextup%7Bthus%2C%7D%5C%3A%5C%3AF_%7Bthrust%7D%20%3D%20%5Csqrt%7B%5Cleft%28%5Cfrac%7Bm%5CDelta%20v%7D%7B%5CDelta%20t%7D&plus;Qv%5E%7B2%7D%20%5Cright%20%29%5E%7B2%7D&plus;%5Cleft%28%5Cfrac%7Bmv%5E%7B2%7D%7D%7Br%7D%20%5Cright%20%29%5E%7B2%7D%7D)
<br />
<br />
Then this operation is performed for each time segment between two time values yielding an array of length 1 shorter than the velocity profile that gives a plot similar to the following:
<br />
![Thrust Profile](https://github.com/siekmanj/2d-path-planning/blob/master/Matlab%20Trajectory%20Generation/Images/Trajectory%20Planning%20Images/Thrust.png?raw=true)
<br />
[Prev](https://github.com/siekmanj/2d-path-planning/wiki/Step-6)&nbsp;&nbsp;&nbsp;
[Next](https://github.com/siekmanj/2d-path-planning/wiki/Step-8)