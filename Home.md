## Challenge Overview
We are designing an autonomous motion system for the AUVSI SUAS Challenge. This github repository focuses on the path planning section of our responsibilities. First, we have to follow a set of waypoints given over the interoperability server of the competition. Next, we have to plan a search pattern over a given search area to allow the computer vision team to obtain images for object detection and localization on the ground. Finally, the system must plan a route to the payload drop site and return to home.

## Path Planning
During development of the path planning system, we experimented with a number of different algorithms. Below are some of the path planning algorithms:

* [Rubber Band Method](https://github.com/siekmanj/2d-path-planning/wiki/Rubber-Band-Method)
* [Path Energy Evaluation](https://github.com/siekmanj/2d-path-planning/wiki/Energy-of-Flight-Path)
