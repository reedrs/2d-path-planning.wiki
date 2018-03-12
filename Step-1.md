# Interpolate Waypoints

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
Next, the arc length of the spline is calculated by using the `NumericArcLength` function which performs the following operation:<br />

