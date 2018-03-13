# Interpolate Waypoints
[Home](https://github.com/siekmanj/2d-path-planning/wiki/Home)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[Energy of Flight Overview](https://github.com/siekmanj/2d-path-planning/wiki/Energy-of-Flight-Path)<br/><br/>
`function [pathPolys,arcLengthParameters,dr,r] = InterpWaypoints(control_pts,numPoints)`

This function will compute a spline from the given control
points and will then calculate points for the function that are
parametrized by arc length equally.

 Input:
   * `control_pts`: array of the control points with row 1 is x and row 2 is y
   * `numPoints`: The number of points that are used for the interpolation

 Output: 
   * `pathPolys`: This is an array of the piecewise polynomial structure of
   the spline fit
   * `arcLengthParameters`: Array of the parameter values that correspond to
   equal arc length of the functions
   * `dr`: The arc length step
   * `r`: unused

## Idea
First, a parametric spline fit is done on the control points using the `spline` function. <br />
Spline Fit:<br />
![Spline Example](https://github.com/siekmanj/2d-path-planning/blob/master/Matlab%20Trajectory%20Generation/Images/Trajectory%20Planning%20Images/Spline.png?raw=true)
<br />
Next, the arc length of the spline is calculated by using the `NumericArcLength` function which performs the following operation:<br />

![\mathit{L} = \int_{a}^{b}\sqrt{(\frac{dx}{ds})^{2}+(\frac{dy}{ds})^{2}}\:ds](http://latex.codecogs.com/gif.latex?%5Cmathit%7BL%7D%20%3D%20%5Cint_%7Ba%7D%5E%7Bb%7D%5Csqrt%7B%28%5Cfrac%7Bdx%7D%7Bds%7D%29%5E%7B2%7D&plus;%28%5Cfrac%7Bdy%7D%7Bds%7D%29%5E%7B2%7D%7D%5C%3Ads)

Finally, `pdearcl` is used to create `numPoints` parameter values  in `r` for the original spline fit polynomial that are evenly spaced by arc length with spacing `dr`;

[Next]([Next](https://github.com/siekmanj/2d-path-planning/wiki/Step-2))