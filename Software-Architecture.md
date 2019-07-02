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