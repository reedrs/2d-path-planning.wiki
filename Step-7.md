# Get Thrust as a function of time

`function [thrusts] = GetThrusts(radCurvature,vprofile,times,fc,powercurve)`
<br />
<br />

This function will take in arrays with the velocity profile as
well as the radius of curvature at each of the given points. Then it takes
this data and will calculate the needed horizontal 2d force that is
required to attain/maintain these speeds and will then add the required
vertical component to remain stable in the z direction and will output the
thrust force required at each point

Input: 
  * `radCurvature`: This is an array of the radius of curvature at all of the
  given points
  * `vprofile`: This is an array of the velocity at all of the given points
  * `fc`: Flight Characteristics
  * `powercurve`: This is a 2d array that contains all of the different power
  usages to obtain a certain thrust at a give velocity

Output: 
  * `thrusts`: This is an array of the thrusts(NOTE: this will be one shorter than the input arrays)
