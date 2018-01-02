# 1 Project Overview

The Drone Search and Rescue Project was one of the projects conducted in the course EL2425 - Automatic Control-Project Course, Smaller Course. This project had the main objective of designing and implementing a multi-agent system composed by drones which would perform tasks mimicking a search and rescue scenario. More specifically, this project would simulate deliveries of supplies in several locations, which can be seen as rescue zones. Such tasks would have to be performed autonomously. The project should also ideally fulfill these requirements:     

* Design and implement a multi-agent system capable of  transporting (virtual) supplies to selected regions.

* Drones must work together without collision.

* Plan of actions must be done automatically 

The above goal was attained by implementation of a planner to plan the tasks to be accomplished automatically, together with a trajectory generator in order to generate the profile to be followed by the drone, and finally a set of controllers to make the drone follow the desired path avoiding minor disturbances. The project was thus organized in three main layers, namely: Planning, Trajectory Generation and Control, organized from high level to low level as below:

![Three Layers](https://github.com/EL2425/Drone_Project_2017-/blob/master/Images/threelay.png)

Planning was done by means of PDDL, which will be explained more in section 2. The Trajectory generation was done by an optimization algorithm inspired by the artificial potential field method [[1]](http://journals.sagepub.com/doi/abs/10.1177/027836498600500106) and will be explained in more detail in section 3. Controllers were tuned for each drone, and were chosen to be PID controllers as these ones had shown good results. They will be explained in more detail in section 4. Controllers would then comunicate with drones, which would perform the required tasks while the MoCap collected its data and was constantly feeding relevant data back to the trajectory generator and the controllers. The system can be diagramatically summarized as below:  

![Project Overview](https://github.com/EL2425/Drone_Project_2017-/blob/master/Images/projoverview.png)

On which marked squares delimit major layers with some important feature to be explained.

Final result of this project was then the coordination of 4 drones, departing from 4 different locations and delivering 3 different types of virtual supplies concurrently to 4 rescue zones. Results attained can be seen more in depth in section 5.        