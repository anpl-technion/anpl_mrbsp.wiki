## Dependencies:

See in the first page of wiki.

- Before launching tutorial 4 files, make sure the planner expects to receive planning requests from 1 robot.
```
#!bash
roscd planner/include/planner
gedit config.h
```
###### _Set NUM_ROBOTS parameter (line 22) to 1 and re-build the code_
```
#!bash
catkin build planner
```


## Tutorial 4

Create full active scenario. Use fully autonomous planner, with PRM sampling, and choose the best path according to cost function in C++.

----

- #### Change action generation method to PRM (ompl) and planner implementation to cpp
```
#!bash
roscd anpl_mrbsp_tutorials/launch
gedit exercise3_centralized.launch
```
###### _At line 39 change argument name “method” to ompl._
###### _At line 70 change param name “planner_type” to cpp._



- #### Set goals for robot A 
```
#!bash
roscd anpl_mrbsp_tutorials/config_files/
gedit gazebo_Robot_A_goals.yaml
```
###### _Add comma sign at the end of line 4._
###### _Add new line below goal1 (line 4). Copy the following goal:_
###### goal2: [25.0, -2.95, 0.0]



- #### Launch the scenarios:

 _In a new terminal:_
```
#!bash
roslaunch anpl_mrbsp_tutorials exercise1_gazebo.launch
```
 _In a new terminal:_
```
#!bash
roslaunch anpl_mrbsp_tutorials exercise3_centralized.launch
```
 _In a new terminal:_
```
#!bash
roscd anpl_mrbsp_tutorials/scripts
./robot_setup_gazebo.sh A 15
```

- Explore the results of the code in the results folder.

- Use the Matlab analysis tools (as in tutorial 2) and explore the results in Matlab.

- Exit matlab and close all terminals.

----

**[Back to mrbsp_ros tutorials](https://bitbucket.org/ANPL/anpl_mrbsp/wiki/Tutorials/Tutorials)**