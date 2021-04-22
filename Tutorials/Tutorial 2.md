## Tutorial 2

Create a passive slam scenario for one robot. Move the robot with the keyboard controller and examine the results in Matlab.

----


- Open a new terminal.

- Copy the exercise2 files in the tutorials folder to the **anpl_mrbsp_tutorials** scenario folder:
```
cd [WORKSPACE_PATH]/src/mrbsp_ros/tutorials/exercise2
cp exercise2_centralized.launch exercise2_robot_A.launch exercise2_rviz.launch [WORKSPACE_PATH]/src/anpl_mrbsp/scenarios/anpl_mrbsp_tutorials/launch
cp exercise2_rviz.rviz [WORKSPACE_PATH]/src/anpl_mrbsp/scenarios/anpl_mrbsp_tutorials/rviz
```

- Copy config file folder to the workshop scenario folder:
```
cd [WORKSPACE_PATH]/src/mrbsp_ros/tutorials
cp -a config_files/. [WORKSPACE_PATH]/src/anpl_mrbsp/scenarios/anpl_mrbsp_tutorials/config_files/
```

- Change current_scenario argument in **exercise2_centralized.launch** and **exercise2_robot_A.launch** to **anpl_mrbsp_tutorials**:

- Change researcher_name argument to your name in  **logger.yaml**
```
roscd anpl_mrbsp_tutorials/launch
gedit exercise2_centralized.launch
gedit exercise2_robot_A.launch
roscd anpl_mrbsp_tutorials/config_files/
gedit logger.yaml
```


- Edit *init_pose* parameters for robot A according to the initial pose you set in **exercise1_gazebo.launch** file:
```
roscd anpl_mrbsp_tutorials/config_files
gedit gazebo_robot_A.yaml
```
- Edit *init_pose* values

- Launch gazebo simulator with the file you created in exercise 1:
```
roslaunch anpl_mrbsp_tutorials exercise1_gazebo.launch
```

- Launch robot A and centralized machine nodes:

_In new terminal:_
```
roslaunch anpl_mrbsp_tutorials exercise2_centralized.launch
```
_In new terminal:_
```
roslaunch anpl_mrbsp_tutorials exercise2_robot_A.launch
```

- Open RVIZ to visualize the estimated trajectory of the robot and the map:
```
roslaunch anpl_mrbsp_tutorials exercise2_rviz.launch
```

- Move the robot with the robot controller. Get outside of the big room and enter it form a different entrance in order to detect a loop closure.

- Close gazebo, RVIZ, and the opened terminal.

- Go to results folder and examine the code outputs.

_Go to the current run folder (researcher name + date + time) and the map generated in the run_
```
roscd anpl_mrbsp_tutorials/results/{CURRENT_RUN_FOLDER}
octovis octomap.ot
```
#### _Enter log and matlab folder and examine the results._

- Open MATLAB program and go to directory **_anpl_mrbsp/matlab_** in MATLAB.

- Open loadResutls.m scripts.
 * - Change inside loadResutls.m:
 *  -  * scenario to “anpl_mrbsp_tutorials”
 *  -  * current_run_name to <ANPL Researcher(name)> inside anpl_mrbsp_tutorials/results 
 *  -  * filename to the file with the highest index (without the “_values” at the end){=belief_A99}.
- Run the script.

- Exit matlab and close all terminals.

----

**[Back to anpl_mrbsp tutorials](https://bitbucket.org/ANPL/anpl_mrbsp/wiki/Tutorials/Tutorials)**