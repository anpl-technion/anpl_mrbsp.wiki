##**Default state machine**

Default implementation mrbsp_ros robots state machine.

----

#### Possible states:

- **Standby**

- **Plan**

- **Move**

- **UsrCmd** (User command)

- **Exit**

----

#### State switching conditions:

- **have_goals** - Whether the robot have unachieved goals (_type: boolean, initial value: false_).

- **have_actions** - Whether the robot have action to perform (_type: boolean, initial value: false_).

- **request_to_plan** - True if plan request was sent to the planner node but didn't get respond yet (_type: boolean, initial value: false_).

- **received_actions** - Whether the state machine received action from the planner (_type: boolean, initial value: false_).

- **reached_waypoint** - Whether the robot reached its next waypoint (_type: boolean, initial value: false_).

- **perceive** - Whether the robot sensor are still active (_type: boolean, initial value: false_).

- **plan_fail** - Counter for planning failure. Above some threshold the robot will exit the software (_type: integer, initial value: 0_).

- **mpc** - Mpc mode - re-plan after the robot reaches the first intermediate point on the the chosen trajectory. Pre-define by the user (_type: boolean, initial value: {define in configuration file (default false)}_).

- **passive_planner** - Run state machine in passive case (no planning). Pre-define by the user (_type: boolean, initial value: {define in configuration file (default false)}_).

- **pause_state_machine** - pause the robot state machine. (_type: boolean, initial value: false_).

- **stop_state_machine** - stop the robot state machine and exit. (_type: boolean, initial value: false_).

----

#### State machine data flow diagram:

###### The notation in the brackets define the checking order of the switching conditions.
###### (P1) --> first check in planning state.

![ANPL_default_state_machine_base.png](https://bytebucket.org/ANPL/anpl_mrbsp/wiki/figures/ANPL_default_state_machine_base.png?token=d023446a22949a0c3416d40acba0ba76783d37e5&rev=cd949009f2e63bf87d5676ed127014bf44b73122)

----

## **ROS package**
**state_machine_node**

#### Subscribed Topics

* **`optimal_joint_action`** ([mrbsp_ros_msgs/Actions])

	The optimal path, returned from the planner

* **`Collision_warning`** ([std_msgs/Bool])

	Collision warning


#### Published Topics

* **`robot_state`** ([std_msgs/String])

	Current state in the state machine

* **`next_waypoint`** ([geometry_msgs/Point])

	The next waypoint the robot is heading to


#### Services

* **`stop_state_machine`** ([std_srvs/Empty])

	Stop the state machine and exit

* **`pause_state_machine`** ([std_srvs/Empty])

	Pause the state machine (stay in standby state)

* **`continue_state_machine`** ([std_srvs/Empty])

	Continue the state machine after pausing

* **`skip_next_waypoint`** ([std_srvs/Empty])

	Skip the next waypoint the robot is heading to


#### Parameters

* **`robot_id`** (string, default: "A")

	The robot id

* **`goals/goal(+ goal number)`** (vector with 3 parameters (x,y,z))

	Goals list for the robot

* **`state_switching_conditions/mpc`** (boolean, default: false)

	If true, plan after the robot reached the first intermediate point on his chosen trajectory 

* **`state_switching_conditions/passive_palnner`** (boolean, default: false)

	If true, move the robot manually (passive case)

-----

**[Back to state machine node implementations](https://bitbucket.org/ANPL/anpl_mrbsp/wiki/Existing_nodes/State_machine/State%20machine%20node%20implementations)**