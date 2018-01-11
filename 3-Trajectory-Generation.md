# 3 Trajectory Generation

In this project two different trajectory generation techniques were used. On the first versions of this project, the chosen trajectory generation algorithm was snap minimization [[1]](http://groups.csail.mit.edu/robotics-center/public_papers/Landry15.pdf), which was later substituted and then will not be explained in detail here. The second trajectory generation algorithm chosen was a modified version of the artificial potential field method [[2]](http://journals.sagepub.com/doi/abs/10.1177/027836498600500106), which is a stablished optimization algorithm for path planning in robotics. 

More specifically, in this project, the trajectory generation algorithm had to handle two different expectations, namely: make each drone reach its own goal and account for obstacles when planning an optimal route. This characteristic has been implemented by a cost function, generally speaking, divided qualitativelly in two terms. The first term accounts for the attractive force, acting from each drone towards its respective goal. The second term accounts for the repulsive force, repelling each drone from obstacles on the environment, which in this case were the other drones flying on the same environment. The combination of the two major forces mentioned above can be depicted by the following image:

![apf_2](https://github.com/EL2425/Drone_Project_2017-/blob/master/Images/apf_2.png)

Note that in our case, the goal would be a waypoint, whereas the obstacle would be another drone passing through our current controlled drone trajectory. The arrows pointing outwards from the obstacle are to represent the repulsive force, whereas the arrows pointing towards the goal can be seen as attractive forces. The resultant force is thus represented by the arrows pointing from the robot (in our case drone) towards the goal. This algorithm may get the robot trapped in local minima in case obstacles are of concave shape. As we are the ones defining what are the shapes of the obstacle, we have chosen the obstacle to have a convex shape encompassing the drone, in order to avoid this problem.   

The terms mentioned above can be mathematically described in a cost function by addition of the "attractive force":

![goal_seeking](https://latex.codecogs.com/gif.latex?Q_2%5Cleft%20%5C%7C%20X-X_%7Btarget%7D%20%5Cright%20%5C%7C_2)
<!--Q_2\left \| X-X_{target} \right \|_2--> 
Where the capital letters above denote the position vector, being the first the actual position of the drone and the one denoted with "target", the current goal to be attained. Such term must be repeated for all drones, and then summed with the term bellow, which describes mathematically the "repulsive force":

![collision_avoidance ](https://latex.codecogs.com/gif.latex?%5Csum_%7Bcombinations%20%28i%2Cj%29%7D%5Cfrac%7B1%7D%7BQ_1%20%5Cleft%20%5C%7C%20x_i-x_j%20%5Cright%20%5C%7C_2%7D)

<!--\sum_{combinations (i,j)}\frac{1}{Q_1 \left \| x_i-x_j \right \|_2}-->   
Where the combination over all drones is taken into account such that all drones will avoid each other. Such algorithm is optimized over multiple time steps, having also constraints in distance, so that drones would not get too close to the nets in the arena. All the code used in the final version of the trajectory generation for this project can be found [here](https://github.com/EL2425/Drone_Project_2017-/tree/master/trajectory_generator). 
     