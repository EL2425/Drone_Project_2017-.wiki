# Controllers

The controller layer of this application handles the trajectory tracking part of the individual drones, i.e., determining a control input to the drone that takes the drone to a desired waypoint $(x, y, z)$ given by the trajectory generator.

The controller is divided up into two different sub-layers: a lower level attitude controller, which stabilizes the drones angular position; and a higher level positional controller, which stabilizes the drone in the global coordinate system. The lower level attitude controller utilizes the on-board IMU on the drones and is handled by the standard BitCraze firmware, and is therefore not considered in this project. The higher level positional controller, however, was designed and implemented during the project.

The control strategy used for the positional controller was a Proportional-Integral-Derivative error controller, more commonly known as a PID controller. 

$$u(t) = -(K_pe(t) + K_i\int e(t) + K_d \frac{de(t)}{dt})$$

The motion capture system inside the Smart Mobility Lab at KTH was used as the reference and feedback information used by the positional controller. 