# Maximum Allowable Speed for Corners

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
