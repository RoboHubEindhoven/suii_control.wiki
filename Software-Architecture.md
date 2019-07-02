# Software Components

![](https://github.com/RoboHubEindhoven/suii_control/blob/master/resources/img/suii_manipulation_v2.png)

## Mission Planner Comm

This component describes all the data-types and custom messages used to create custom missions. This component  is python and C++ compatible. Click [here](https://github.com/RoboHubEindhoven/mission_planner_comm) for more information on this component.

## Robot Mission Station

This  component contains the graphical user interface that can be used to monitor missions (current status of the robot and task in execution), create a custom mission (independent from the RoboCup@Work referee box) and configure missions for example way-point and robot arm position registration. Click [here](https://github.com/RoboHubEindhoven/robomis/wiki) for more information on this component.

## Referee Box Client (RefBoxClient)

This component receives tasks from the  RoboCup@Work referee box via UDP and builds a ROS task list message. It publishes this message to the task manager.
 
## Task Manager
This  component receives a list of task from the Referee Box Client, in case of a transportation task, optimize the tasks by sorting them according to their source table (to pick all item on same table in one go) and the distance of their destination from the source table. The sorting by distance is base a the euclidean calculator output in the Navigation component. It picks the first three task from the optimize tasks list and send to the Task Executor. component

## Task Executor
This component receives a list of task from the Task manager and execute them according to their type. The task executor sends out tasks sequentially. If the task type is a navigation task, it calls the Navigation manager component to execute it and if it is a manipulation task, it calls the Object Manipulation component to execute it. It also monitors the state of the execution process, handles error and publish them as status to the Robot Mission Station component. 

## Object Manipulation
This component receive a single task from the Task Executor component. It calls the robotic arm component when the task is a pick, place or drive task. It calls the Vision component when that task is a pick task. It evaluates the object to be picked with the objects, the vision component detects. It also handles other activities like moving the robotic arm so the vision component can find objects not found yet and finding which object basket on the robot is empty. 


## Navigation
The Navigation component is based on the ROS navigation stack. It receives a navigation goal from the Task Executor. It also contains a euclidean calculator to compute the distance between two way-points. Several packages were used such as teb_local_planner and amcl. The teb_local_planner package is the trajectory planner. [This package implements an online optimal local trajectory planner for navigation and control of mobile robots as a plug-in for the ROS navigation package. The underlying method called Timed Elastic Band locally optimizes the robot's trajectory with respect to trajectory execution time, separation from obstacles and compliance with kinodynamic constraints at runtime.](http://wiki.ros.org/teb_local_planner)
Amcl is used for localization of the robot with the help of the LIDAR’s. [amcl is a probabilistic localization system for a robot moving in 2D. It implements the adaptive (or KLD-sampling) Monte Carlo localization approach, which uses a particle filter to track the pose of a robot against a known map](http://wiki.ros.org/amcl)
These two packages are Suii’s main packages used for navigation and localization. Click [here](https://github.com/RoboHubEindhoven/suii/wiki) for more information on this component.

