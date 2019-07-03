## Software Components
The system software is designed with a high level of abstraction taken into account. The software is divided into components so they can be loosely coupled to each other. bellow is a diagram to illustrate how this components interact with each other via interfaces.

![](https://github.com/RoboHubEindhoven/suii_control/blob/master/resources/img/suii_manipulation_v2.png)

Bellow is a Sequence diagram to illustrate the behavioral interaction of the various components.

![](https://github.com/RoboHubEindhoven/suii_control/blob/master/resources/img/suii_seq_diagram.png)

### Mission Planner Comm

This component describes all the data-types and custom messages used to create custom missions. This component  is python and C++ compatible. Click [here](https://github.com/RoboHubEindhoven/mission_planner_comm) for more information on this component.

### Robot Mission Station

This  component contains the graphical user interface that can be used to monitor missions (current status of the robot and task in execution), create a custom mission (independent from the RoboCup@Work referee box) and configure missions for example way-point and robot arm position registration. Click [here](https://github.com/RoboHubEindhoven/robomis/wiki) for more information on this component.

### Referee Box Client (RefBoxClient)

This component receives tasks from the  RoboCup@Work referee box via UDP and builds a ROS task list message. It publishes this message to the task manager.
 
### Task Manager
This  component receives a list of task from the Referee Box Client, in case of a transportation task, optimize the tasks by sorting them according to their source table (to pick all item on same table in one go) and the distance of their destination from the source table. The sorting by distance is base a the euclidean calculator output in the Navigation component. It picks the first three task from the optimize tasks list and send to the Task Executor. component

### Task Executor
This component receives a list of task from the Task manager and execute them according to their type. The task executor sends out tasks sequentially. If the task type is a navigation task, it calls the Navigation manager component to execute it and if it is a manipulation task, it calls the Object Manipulation component to execute it. It also monitors the state of the execution process, handles error and publish them as status to the Robot Mission Station component. 

### Object Manipulation
This component receive a single task from the Task Executor component. It calls the robotic arm component when the task is a pick, place or drive task. It calls the Vision component when that task is a pick task. It evaluates the object to be picked with the objects, the vision component detects. It also handles other activities like moving the robotic arm so the vision component can find objects not found yet and finding which object basket on the robot is empty. 


### Navigation
The Navigation component is based on the ROS navigation stack. It receives a navigation goal from the Task Executor. It also contains a euclidean calculator to compute the distance between two way-points. Several packages were used such as teb_local_planner and amcl. The teb_local_planner package is the trajectory planner. [This package implements an online optimal local trajectory planner for navigation and control of mobile robots as a plug-in for the ROS navigation package. The underlying method called Timed Elastic Band locally optimizes the robot's trajectory with respect to trajectory execution time, separation from obstacles and compliance with kinodynamic constraints at runtime.](http://wiki.ros.org/teb_local_planner)
Amcl is used for localization of the robot with the help of the LIDAR’s. [amcl is a probabilistic localization system for a robot moving in 2D. It implements the adaptive (or KLD-sampling) Monte Carlo localization approach, which uses a particle filter to track the pose of a robot against a known map](http://wiki.ros.org/amcl)
These two packages are Suii’s main packages used for navigation and localization. Click [here](https://github.com/RoboHubEindhoven/suii/wiki) for more information on this component.

### Robotic Arm

This component controls the UR3 robotic arm. It receives a pick, place, scan or drive task from the Object manipulator and move the arm to the respective positions. To interface ROS with the UR3, the ur_modern_driver package is used. With this package it is possible to use URScript, wich is more stable for the UR3 than MoveIT. We tried to implement MoveIT as motion planner, but we found out that sometimes the robot was making strange movements. So, we decided to use URScript which is way more stable. With URScript it’s possible to send commands directly to the UR3 itself. In this way the control is done at the input and the motion planner inside the UR3 itself is used, which didn’t led to the strange behaviour that we had with MoveIT. The major downside of using URScript is that the arm is not aware of its environment. With MoveIT it’s possible to do collision detection. To be sure that the UR3 won’t hit anything several measures have been taken. Such as setting joint limits in the UR3 itself and adding waypoints when the UR3 has to pick/place on top of Suii, so it won’t hit the base of the robot. Click [here](https://github.com/RoboHubEindhoven/suii_manipulation/wiki) for more information on this component.

## Suii Control Software Architecture

![](https://github.com/RoboHubEindhoven/suii_control/blob/master/package_dependencies.png)

This package comprises four main components:
### suii_protocol
- All the enums (which ID’s corresponds with what)
- Generate dictionaries for the enums + for the locations with instance IDs
### suii_mux_manager_comm
- A group of defined classes shared used by the Task Manager and the Task Executor 
- YAML handler to read configuration files
### suii_task_manager
- Converter to convert RefBox ROS msg to custom classes
- TaskManager: optimizes and organizes task lists
### suii_task_executor 
- TaskExecutor: makes service calls to other components to execute the tasks