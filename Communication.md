Communication in this package are established via ROS topics, actions and services. The rqt_graph bellow illustrate how the various nodes communicate with each other and the various topics and messages used.

![alt text](https://github.com/RoboHubEindhoven/suii_control/blob/master/rqt_graph.png)

Topics:
- `/suii_refbox_client/task_info` where tasks are published to Task Manager
- `/suii_task_executor/input` where Task Manager sends tasks to Task Executor
- `/suii_task_executor/replan` where Task Manager receives error list (error handling not implemented at the moment)
- `/table_height` table height for object manipulation