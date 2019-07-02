## Zink Smachine

![](https://github.com/RoboHubEindhoven/suii_control/blob/master/resources/img/zinki_smachine_cd.png)

### State

sample text

### State Machine

sample text

### Transition

## Global State Machine

![](https://github.com/RoboHubEindhoven/suii_control/blob/master/resources/img/suii_global_state_mschine_v2.png)

## Task Executor State Machine

![](https://github.com/RoboHubEindhoven/suii_control/blob/master/resources/img/suii_task_executor_sm.draw.o.png)

| State name  | Description |
| ------------- | ------------- |
| Idle State  | The program does nothing and waits for a task to be received.  |
| Convert Data State  | Converts ROS task messages to tasks actions |
| Task Select State  | Selects a single task from the list of task  |
| Task Execution State  | Executed the selected task from the list of task  |
| Error State  | Handle error occurred while executing a task  |
| Emergency State  | Stop all operation when the e-stop button is pressed.  |


| Transition name  | Description |
| ------------- | ------------- |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |