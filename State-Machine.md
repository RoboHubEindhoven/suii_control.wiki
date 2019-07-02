## Zinki Smachine

This is a custom state machine library, that can be use in any python program that needs a state machine.

![](https://github.com/RoboHubEindhoven/suii_control/blob/master/resources/img/zinki_smachine_cd.png)

### State

The state is basically an interface that defines methods to be implemented by the user state class for example (look and the ExampleState in the diagram above)

### State Machine

The state machine comprises the business logic to switch states and transition. It also provides the functionality of adding new states and their transition. 

### Transition

The transition class holds the information related to a state, the state machine has to switch to.

## Global State Machine

The global state machine shows how tasks are being executed. It was designed in such a way that it can handle 3 test scenarios; Basic Navigation Test (BNT), Basic Manipulation Test (BMT), Basic Transportation Test (BTT) and Precision Placement Test (PPT). For the BNT, manipulation techniques are not needed. The Navigation is also use to move to the service areas for manipulation and transportation. If navigation fails, a recovery system is initiated. The current goal is skipped when the robot fails to locate itself on the map after time-out or due to navigation failure.<br>
The only difference between the BMT, BTT and PPT tasks is the source and destination service area. The BMT is basically a BTT, in which only one source and one destination table are used and the PPT is a BMT in which the objects have to be inserted in to a speciﬁc hole instead of anywhere on the table. <br>
The goal of the state machine is to move to the source service area that comprises the most objects to be picked up. Then perform a scan motion along the service area, while looking for any object that we need. The robot continues to the next service area If it ﬁnds nothing. When all objects per table (at most 3 objects) is found, the robot picks the object and moves to the  destination service area speciﬁed for this object. If it is a BMT or BTT, the robot starts placing the objects on the destination service area. On the other hand, If it is a PPT, the robot first scan and detect the object hole on the service area before placing the object into the hole.

![](https://github.com/RoboHubEindhoven/suii_control/blob/master/resources/img/suii_global_state_mschine_v2.png)

## Task Executor State Machine

The task execution state machine handles the sequential execution process. This state machine is based on the custom state machine called zinki_smachine. 

![](https://github.com/RoboHubEindhoven/suii_control/blob/master/resources/img/suii_task_executor_sm.draw.o.png)

| State name        | Description       |
| -------------------------- | ----------------- |
| Idle State          | The program does nothing and waits for a task to be received.  |
| Convert Data State  | Converts ROS task messages to tasks actions |
| Task Select State   | Selects a single task from the list of task  |
| Task Execution State  | Execute the selected task from the list of task. Execution is done by calling the navigation manager component to execute a navigation task or object manipulation component to execute a manipulation task.  |
| Error State  | Handle error occurred while executing a task  |
| Emergency State  | Stop all operation when the e-stop button is pressed.  |
