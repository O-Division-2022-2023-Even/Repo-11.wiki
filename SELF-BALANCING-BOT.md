As the name suggests, the self-balancing robot is an automated vehicle that balances itself without any outside help or support. This project is a rather complex one as it involves using PID Control and involuted programming. Self-balancing robots are unique among all others, just because of their ability to balance on a given fixed position. Even if the robot is displaced from its position, it is programmed so that it again recovers its position.The concept of a Self-balancing robot is related to the Proportional-Integral-Derivative control (PID). A gyroscope is used to measure the angle and choose the setpoint for the PID Control.
The gyroscope used in this case is MPU6050. As the angle of the robot changes, the Arduino sends the signal to the L298N motor driver to direct the motors in such a way that it counters the fall of the robot. This in turn helps the robot to balance itself upright.
This robot can be used in various industries like automated production processes, Military applications, etc.


# Information Collected by Various Sources 
|SL.No|Electrical Components|Mechanical Components|Mechanism|Links                              |
|-----|---------------------|---------------------|---------|-----------------------------------|
|1|Stepper/DC motors,Aurdino,battery|Wheels,Acrylic sheets,Shaft|Self-balancing robots use a “closed-loop feedback control” system; this means that real-time data from motion sensors are used to control the motors and quickly compensate for any tilting motion in order to keep the robot upright.|https://youtu.be/8isSQfe7Qa0|