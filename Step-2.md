# Get Radius of Curvature
[Home](https://github.com/siekmanj/2d-path-planning/wiki/Home)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[Energy of Flight Overview](https://github.com/siekmanj/2d-path-planning/wiki/Energy-of-Flight-Path)<br/><br/>
`function [radCurvature] = GetRadCurvature(pathPolys,arcParams)`<br />

This function will numerically calculate the radius of
curvature of the path at all of the given points, and will then output
that value

Inputs:
  * `pathPolys`: parametric x and y piecewise polynomials for path
  * `arcParams`: the parameter values for equal arc length

Outputs: 
  * `radCurvature`: Array of the radius of curvature at each point

## Idea
Radius of curvature is equal to   ![\frac{1}{\kappa(r)}](http://latex.codecogs.com/gif.latex?%5Cfrac%7B1%7D%7B%5Ckappa%28r%29%7D)<br />
For parametric equations the curvature of a function is defined as ![parametric curvatrue](http://latex.codecogs.com/gif.latex?%5Ckappa%28r%29%20%3D%20%5Cfrac%7B%5Cleft%20%7C%20%7Bx%7D%27%7By%7D%27%27-%7Bx%7D%27%27%7By%7D%27%20%5Cright%20%7C%7D%7B%28%7Bx%7D%27&plus;%7By%7D%27%29%5E%7B3/2%7D%7D)<br /><br />
Then, after converting any 0 values of curvature to .00000001, the radius of curvature is calculated and returned to the user<br />
[Prev](https://github.com/siekmanj/2d-path-planning/wiki/Step-1)&nbsp;&nbsp;&nbsp;
[Next](https://github.com/siekmanj/2d-path-planning/wiki/Step-3)