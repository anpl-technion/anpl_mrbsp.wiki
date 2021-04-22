## Dependencies:

See in the first page of wiki.

- Before launching tutorial 3 and 4 files, make sure the planner expects to receive planning requests from 2 robots.
```
#!bash
roscd planner/include/planner
gedit config.h
```
- _Set NUM_ROBOTS parameter (line 22) to 2 and re-build the code_
```
#!bash
catkin build planner
```


## Tutorial 3

Create an active scenario with two robots. Use the interactive action generator and choose manually the best trajectory in matlab. Alternatively, cpp planner will automatically choose the best trajectory according to the implemented logic.

----

- Open a new terminal.

- Add one more robot to gazebo by editing exercise1_gazebo.launch from exercise 1 (save the changed version to exercise1_gazebo_2R.launch):
```
#!bash
roscd anpl_mrbsp_tutorials/launch
gedit exercise1_gazebo.launch
```
###### _Copy line 3 and paste it at line 4. Change arg name to robot2_name and the defaults value to pioneer2._

###### _Copy lines 11-17 (starts with <group> and ends with </group>) and paste them at line 18 (above the </launch> tag)._

###### _On the lines you just copy, change arg robot1_name to robot2_name._

###### _For robot 2, set init_pose argument to (x=26.9, y=-6.07, z=0.0, Yaw=1.57, Roll=0.0, Pitch=0.0)_

- Launch exercise1_gazebo_2R.launch and check that 2 were loaded.
```
#!bash
roslaunch anpl_mrbsp_tutorials exercise1_gazebo_2R.launch
```

- In a new terminal, update gazebo_robot_B.yaml file with the initial pose of robot B (if needed).
```
#!bash
roscd anpl_mrbsp_tutorials/config_files
gedit gazebo_robot_B.yaml
```

- Copy exercise3 files from the tutorials folder:
```

cd [WORKSPACE_PATH]/src/anpl_mrbsp/tutorials/exercise3
cp exercise3_centralized.launch exercise3_robot_A.launch exercise3_robot_B.launch exercise3_controller_setup_gazebo_A.launch exercise3_controller_setup_gazebo_B.launch [WORKSPACE_PATH]/src/anpl_mrbsp/scenarios/anpl_mrbsp_tutorials/launch
cp scripts/robot_setup_gazebo.sh [WORKSPACE_PATH]/src/anpl_mrbsp/scenarios/anpl_mrbsp_tutorials/scripts
```
- For all exercise3 files, change current_scenario argument to “anpl_mrbsp_tutorials”, **logger.yaml** should be arlready changed but check to be sure.
```
#!bash

roscd anpl_mrbsp_tutorials/launch
gedit exercise3_centralized.launch
gedit exercise3_robot_A.launch
gedit exercise3_robot_B.launch
gedit exercise3_controller_setup_gazebo_A.launch
gedit exercise3_controller_setup_gazebo_B.launch
```

- Open a new terminal and edit exercise3_centralized.launch. Change action generator method in to "interactive". It is possible to use C++ or Matlab planner(change planner_type param in planner group).   When using C++ planner, change planner mode to "batch". Incremental planning is not implemented in C++ planner for multi-robot scenario.

```
#!bash

rosed anpl_mrbsp_tutorials exercise3_centralized.launch
```

Then launch this file:
```
#!bash

roslaunch anpl_mrbsp_tutorials exercise3_centralized.launch
```

- Open new terminal and run Matlab:
```
#!bash

matlab
```

- Open planner node script in Matlab:

###### _Go to [WORKSPACE_PATH]/src/anpl_mrbsp/planner/matlab_

###### _Open planner_a.m script and place a breakpoint at line 76 (“index_to_send ....”)_

###### _You will be promted to choose an optimal trajectory. Alternatively,you can place your own logic for chhosing trajectory instead._

- Run the matlab script


- Open a new terminal and run robot A:
```
#!bash
roscd anpl_mrbsp_tutorials/scripts
./robot_setup_gazebo.sh A 15
```
**note: due to runtime issue the robot launch file are called from this scripts and not directly**


- Open a new terminal and run robot B:
```
#!bash
roscd anpl_mrbsp_tutorials/scripts
./robot_setup_gazebo.sh B 15
```


- On RVIZ, use the interactive action generator and create a candidate actions for each robot.

- On matlab, examine the belief you receive from the cpp code.

- Exit matlab and close all terminals.

----

**[Back to mrbsp_ros tutorials](https://bitbucket.org/ANPL/anpl_mrbsp/wiki/Tutorials/Tutorials)**