# 3 Trajectory Generation

In this project two different trajectory generation techniques were used. On the first versions of this project, the chosen trajectory generation algorithm was snap minimization [[1]](http://groups.csail.mit.edu/robotics-center/public_papers/Landry15.pdf), which was later substituted and then will not be explained in detail here. The second trajectory generation algorithm chosen was a modified version of the artificial potential field method [[2]](http://journals.sagepub.com/doi/abs/10.1177/027836498600500106), which is a stablished optimization algorithm for path planning in robotics. 

More specifically, in this project, the trajectory generation algorithm had to handle two different expectations, namely: make each drone reach its own goal and account for obstacles when planning an optimal route. This characteristic has been implemented by a cost function, generally speaking, divided qualitativelly in two terms. The first term account for the attractive force, acting from each drone towards its respective goal. The second term account for the repulsive force, repelling each drone from obstacles on the environment, which in this case were the other drones on the flying on the same environment. The combination of the two major forces mentioned above can be depicted by the following image:

![apf_2](https://github.com/EL2425/Drone_Project_2017-/blob/master/Images/apf_2.png)  

Note that in our case, the goal would be a waypoint, whereas the obstacle would be another drone passing through our current controlled drone trajectory. The arrows pointing outwards from the obstacle are to represent the repulsive force, whereas the arrows pointing towards the goal can be seen as attractive forces. The resultant force is thus represented by the arrows pointing from the robot (in our case drone) towards the goal. This algorithm may get the robot trapped in local minima in case obstacles are of concave shape. As we are the ones defining what are the shapes of the obstacle, we have chosen the obstacle to have a convex shape encompassing the drone, in order to avoid this problem.   

  
     