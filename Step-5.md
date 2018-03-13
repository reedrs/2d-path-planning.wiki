# Forward Acceleration Filter
[Home](https://github.com/siekmanj/2d-path-planning/wiki/Home)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[Energy of Flight Overview](https://github.com/siekmanj/2d-path-planning/wiki/Energy-of-Flight-Path)<br/><br/>
`function [vprofile] = ForwardAccCheck(vmax,veff,fc,r,dr)`

FORWARDACCCHECK This function will run through all of the vmax values, and
will then go through and will accellerate the craft from a starting
velocity of 0 and will create an velocity profile that attempts to
converge to the most efficient velocity using the maximum allowed
horizontal force as well as staying within the constraints of the
previously established maximum velocity at each of the points

Input:
  * `vmax`: This is an array with all of the previously established maximum
  velocities along the pat
  * `veff`: This is the pre-calculated most efficient speed
  * `fc`: A struct with the following atrributes
      -thrust: Thrust in N
      -mass: Mass of copter in kg
      -density: Density of air in kg/m^3
      -cd: Coefficient of drag for copter
      -refarea: Drag reference area
  * `r`: This is an array of the radius of curvature along the path
  * `dr`: This is the arc length step

Output:
  * `vprofile`: This is the tangential velocity profile for the multicopter
  to take over the path

## Idea
For the purposes of computation simplicity and speed it is assumed that the drone will use all available power to converge towards the most efficient velocity. Although this is a simplification and may lead to slightly less efficient velocity profiles it should remain close the the optimal solution. (Future: Might be able to use something like `fmincon` to decrease the energy used).
<br />
Under this assumption the following procedure is followed iterating forward through all of the arc length parameters to create a close to optimal velocity profile within the flight envelope of the drone. The initial velocity of the drone is assumed to be 0.
<br />
First, the maximum tangential force that the drone can provide is calculated using the equation before:
<br />
![max tangential force calculation](http://latex.codecogs.com/gif.latex?F_%7Bmaxhoriz%7D%20%3D%20%5Cleft%28%5Cfrac%7Bmv%5E%7B2%7D%7D%7Br%7D%5Cright%29%5E%7B2%7D&plus;F_%7Bmaxtan%7D%5E%7B2%7D%20%5C%3A%5C%3A%5Ctextup%7Bthus%7D%5C%3A%5C%3AF_%7Bmaxtan%7D%20%3D%20%5Csqrt%7BF_%7Bmax%7D%5E%7B2%7D-%5Cleft%20%28%5Cfrac%7Bmv%5E%7B2%7D%7D%7Br%7D%5Cright%29%5E%7B2%7D%7D)
<br />

Then the maximum tangential acceleration can be calculated:
<br />
![Maximum Velocity Calculations](http://latex.codecogs.com/gif.latex?a_%7Bmax%7D%20%3D%20%5Cfrac%7BF_%7Bmaxtan%7D-F_%7Bd%7D%7D%7Bm%7D%20%3D%20%5Cfrac%7B%5Csqrt%7BF_%7Bmax%7D%5E%7B2%7D-%5Cleft%28%5Cfrac%7Bmv%5E%7B2%7D%7D%7Br%7D%20%5Cright%20%29%5E%7B2%7D%7D-Qv%5E%7B2%7D%7D%7Bm%7D)
<br />
Then, using kinematics the next max velocity can be calculated as:
<br />
![next max velocity](http://latex.codecogs.com/gif.latex?v_%7Bn&plus;1max%7D%20%3D%20%5Csqrt%7Bv_%7Bn%7D%5E%7B2%7D&plus;2a_%7Bmax%7D%5CDelta%20r%7D)
<br />
Finally, the next velocity value for the velocity profile is set to the minimum out of `veff`, `vn+1max` and the max velocity inputted from before.
<br/>
Here is an example of the velocity profile after running the forward acceleration check.
<br />
![Velocity Profile](https://github.com/siekmanj/2d-path-planning/blob/master/Matlab%20Trajectory%20Generation/Images/Trajectory%20Planning%20Images/Forward%20Acc%20Check.png?raw=true)
<br />
[Prev](https://github.com/siekmanj/2d-path-planning/wiki/Step-4)&nbsp;&nbsp;&nbsp;
[Next](https://github.com/siekmanj/2d-path-planning/wiki/Step-6)