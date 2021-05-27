## Tutorial 1

Load robot in gazebo, move it manually with the keyboard controller and view its sensors in RVIZ.

---

- Build catkin workspace(from anywhere in the workspace)
```
catkin build 
```

-  Open a new terminal.

-  Create a new scenario [(instructions)](https://bitbucket.org/ANPL/anpl_mrbsp/wiki/Generate_new_scenario/Generate%20new%20scenario).
_Name it **"anpl_mrbsp_tutorials"**. Do not create any launch files._

- Copy exercise1 files from the tutorials folder to new scenario folder:
```
cd [WORKSPACE_PATH]/tutorials/exercise1
cp exercise1_gazebo.launch exercise1_rviz.launch [WORKSPACE_PATH]/src/anpl_mrbsp/scenarios/anpl_mrbsp_tutorials/launch
cp exercise1_rviz.rviz [WORKSPACE_PATH]/src/anpl_mrbsp/scenarios/anpl_mrbsp_tutorials/rviz
```

- Edit the launch file and change the robot initial pose to (x=20.0, y=0.0, z=0.0, Yaw=1.57, Roll=0.0, Pitch=0.0).
```
roscd anpl_mrbsp_tutorials/launch
gedit exercise1_gazebo.launch
```
_Edit init_pose arguments to the requested values_

- Use the launch file to open gazebo simulator:
```
roslaunch anpl_mrbsp_tutorials exercise1_gazebo.launch
```

- Open a new terminal.

- Open RVIZ to visualize the robot laser scans:
```
roslaunch anpl_mrbsp_tutorials exercise1_rviz.launch
```

- Use the keyboard controller (opened in a new terminal) to move the robot around and examine the laser scans in RVIZ:

    - _Press ‘e’ to enable the motors_

    - _Move to robot with the keyboard arrows_

    - _The red line of the robot origin is directing to the robot forward direction_

- Close gazebo, rviz and the opened terminals (use ctrl C for the terminals)

----

**[Back to mrbsp_ros tutorials](https://bitbucket.org/ANPL/anpl_mrbsp/wiki/Tutorials/Tutorials)**