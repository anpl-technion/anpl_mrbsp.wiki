## mrbsp_ros tutorials

---

**Note**: these tutorials assume the anpl_mrbsp repository is installed at the following location in the filesystem:

  **~/ANPL/infrastructure/mrbsp_ws/src/anpl_mrbsp**

If it is installed elsewhere, change the path to anpl_mrbsp to the placed where it is installed.

All the files necessary for the tutorial scenarios to run were created in advance. The tutorials can be run without any preparation procedures . You can skip parts of the tutorial dealing with creating and moving files, proceed to launching (roslaunch commands). If you prefer to go over the tutorials from the beginning, delete [WORKSPACE_PATH]src/anpl_mrbsp/scenarios/anpl_mrbsp_tutorials folder

---


#### Tutorials

- **[Tutorial 1](https://github.com/anpl-technion/anpl_mrbsp/wiki/Tutorials/Tutorial%201)**:
Load robot in gazebo, move it manually with the keyboard controller and view its sensors in RVIZ.

- **[Tutorial 2](https://github.com/anpl-technion/anpl_mrbsp/wiki/Tutorials/Tutorial%202)**:
Create a passive slam scenario for one robot. Move the robot with the keyboard controller and examine the results in matlab.

- **[Tutorial 3](https://github.com/anpl-technion/anpl_mrbsp/wiki/Tutorials/Tutorial%203)**:
Create an active scenario with two robots. Use the interactive action generator and choose manually the best trajectory in matlab.

- **[Tutorial 4](https://github.com/anpl-technion/anpl_mrbsp/wiki/Tutorials/Tutorial%204)**:
Create full active scenario. Use fully autonomous planner, with PRM sampling, and choose the best path according to cost function in C++.

-----

**[Back to anpl_mrbsp wiki home](https://bitbucket.org/ANPL/anpl_mrbsp/wiki/Home)**