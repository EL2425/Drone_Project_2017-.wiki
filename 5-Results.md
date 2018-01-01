# 5 Results

Major results of this project also rely in the three main areas. Although the "major" creation steps was a bottom up process, in other words, controllers were first set up, then trajectory generation algorithm and then the planner was defined, the final result has been achieved through recursive update and re-implementation of all areas together.   

The final version of the project had 4 working drones, departuring from 4 different areas. These drones were capable of taking food, water and medicine to 4 different rescue zones demanding one of these specific supplies, and then end up on one of the departure areas (determined by the user). Such result was attained by integration of the three layers.

**The Controller layer**, as explained, made use of crazyflie embedded controllers for attitude control and PID controllers to control position based on attitude. PID controllers were tuned by trial and error in order to have gains tailored for each drone. The PID policy has shown satisfactory behaviour on tests, leading drones to track waypoints relatvelly well. Some minor issues were sometimes found when changing the markers (or drone frame) as expected, due to slight change in the moment of inertia of the frames + markers structure. Nonetheless, results attained had shown that given the time frame for this project and precision scope, the PID policy was well suited.  

**The Trajectory Generation layer** for the final version was implemented by means of an optimization algorithm, as explained before. The goal tracking + obstacle avoidance included in the algorithm has also shown to be very effective.

**The PDDL layer**...

The final result has attained the minimum requirements set for this project. A video demonstration can be seen on the final presentation folder (please contact one of the team members to gain video access), which can be downloaded [here](https://github.com/EL2425/Drone_Project_2017-/tree/master/Presentation).     
     