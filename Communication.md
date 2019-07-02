![alt text](https://github.com/RoboHubEindhoven/suii_control/blob/master/rqt_graph.png)

Topics:
- `/suii_refbox_client/task_info` where tasks are published to TaskManager
- `/suii_task_executor/input` where TaskManager sends tasks to Mux
- `/suii_task_executor/replan` where TaskManager receives error list (error handling not implemented at the moment)
- `/table_height` table height for object manipulation