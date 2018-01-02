# 4 Controllers

The controller layer of this application handles the trajectory tracking part of the individual drones, i.e., determining a control input to the drone that takes the drone to a desired waypoint <!--$(x, y, z)$--> ![coordinates](https://latex.codecogs.com/gif.latex?%28x%2Cy%2Cz%29) given by the trajectory generator.

The controller is divided up into two different sub-layers: a lower level attitude controller, which stabilizes the drones angular position; and a higher level positional controller, which stabilizes the drone in the global coordinate system. The lower level attitude controller utilizes the on-board IMU on the drones and is handled by the standard BitCraze firmware, and is therefore not considered in this project. The higher level positional controller, however, was designed and implemented during the project.

The control strategy used for the positional controller was a Proportional-Integral-Derivative error controller, more commonly known as a PID controller. The PID works by calculating the current error <!--$e(t)$--> ![error_t](https://latex.codecogs.com/gif.latex?e%28t%29) as the difference between the current actual position and the wanted position of the drone. The error and its derivative and integral is then multiplied by three different gains to determine the control signal:
<!--$$u(t) = -(K_p e(t) + K_i\int e(t) + K_d \frac{de(t)}{dt})$$-->
![PID gain](https://latex.codecogs.com/gif.latex?u%28t%29%20%3D%20-%28K_p%20e%28t%29%20&plus;%20K_i%5Cint%20e%28t%29%20&plus;%20K_d%20%5Cfrac%7Bde%28t%29%7D%7Bdt%7D%29)

Here the parameters <!--$K_p$, $K_i$ and $K_d$--> ![Kp, Ki](https://latex.codecogs.com/gif.latex?K_p%2C%20K_i) and ![K_d](https://latex.codecogs.com/gif.latex?K_d) are called the <i>PID-gains</i> of the controller and are tuned to determine the controllers performance.

The motion capture system inside the Smart Mobility Lab at KTH was used as the reference and feedback information used by the positional controller.

A couple of small additions were necessary to implement the PID controller. The outputs to the drone were saturated to make sure that the drone operated inside reasonable regions. The integral parts of the error were also saturated to handle large initial integral spikes, a method called <i>anti-windup</i>.