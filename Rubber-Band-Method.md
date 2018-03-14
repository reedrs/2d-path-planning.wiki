# Rubber Band Method 
The rubber band method was one of the path planning algorithms that we came up with in our initial brainstorming surrounding how to approach the path planning task. It was developed up to the point of working fairly consistently with a set of separated obstacles, as well as with blobs of two connected obstacles, and multiple obstacles. However, it still failed with larger blobs of obstacles and was very ineffective at planning efficient algorithms between multiple waypoints. No support for the flight boundaries was developed, and was one of the reasons that work on the rubber band algorithm was stopped.

## Concept of Algorithm
The algorithm was designed with the idea of stretching the path around obstacles as a rubber band, hence the name. The first step in the algorithm is to initialize a straight segment between the starting and ending waypoints as pictured below:<br />
![Rubber image 1](https://github.com/siekmanj/2d-path-planning/blob/master/Documentation%20Images/RubberPath/RubberImage1.png) <br/>
Next, the algorithm looks from the start of the path for the first intersection with an obstacle that it is able to find. When it finds an obstacle intersection, it finds the point along the segment that is closest to the center of the obstacle and then splits the segment into two segments at that point. That is the point from which the segment will be stretched. Such a point and split is picured below:<br />
![Rubber image 2](https://github.com/siekmanj/2d-path-planning/blob/master/Documentation%20Images/RubberPath/RubberImage2.png)<br />
Then, the segment is stretched outward from the center of the obstacle from the control point until the control point is outside of the obstacle by a buffer margin as pictured below: <br />
![Rubber image 3](https://github.com/siekmanj/2d-path-planning/blob/master/Documentation%20Images/RubberPath/RubberImage3.png)<br />
![Rubber image 4](https://github.com/siekmanj/2d-path-planning/blob/master/Documentation%20Images/RubberPath/RubberImage4.png)<br />
This process is then repeated for each segment created until there are no longer any intersections and the final path is then saved.<br /><br /><br />
[Home](https://github.com/siekmanj/2d-path-planning/wiki/Home)