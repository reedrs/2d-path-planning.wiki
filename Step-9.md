# Integrate Power to find Energy
[Home](https://github.com/siekmanj/2d-path-planning/wiki/Home)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[Energy of Flight Overview](https://github.com/siekmanj/2d-path-planning/wiki/Energy-of-Flight-Path)<br/><br/>
`function [energyUsed] = GetEnergy(powers,times)`

This function integrates powers over times to get the total
energy used.
Input:
  * `powers`: Array of the power used at each interval between the times
  * `times`: Array of the times corresponding to the segments around each
  power

Output:
  * `energyUsed`: This is the total approximated energy to fly the course

## Idea
By definition the following is true: <br/>
![Integrate power](http://latex.codecogs.com/gif.latex?%5Cint%20P%28t%29dt%20%3D%20E%28t%29)
<br />
Thus, after performing this integration numerically with `trapz` in matlab, the total energy required to fly the path is yielded.
<br />
[Prev](https://github.com/siekmanj/2d-path-planning/wiki/Step-8)&nbsp;&nbsp;&nbsp;
