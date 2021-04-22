## High level code structure

-----

### The code can be divided to 4 operating modes:

- Single robot passive SLAM

- Single robot active SLAM

- Multi robot passive SLAM

- Multi robot active SLAM

In addition, the code can be implemented as centralized / decentralized system.

You should read [anpl workshop](https://github.com/anpl-technion/anpl_mrbsp/wiki/ANPL_Software_Infrastructure_Workshop.pdf)

-----

### Passive SLAM data flow:
![passive_slam_dat_flow.png](https://bytebucket.org/ANPL/anpl_mrbsp/wiki/figures/passive_slam_data_flow.png?token=c2241de190fc60fd711e33f907582f7cc589c3ff&rev=4bf0cea8ecb560978867942a3e21291e11af65c3)

##### **Nodes:**

- **Odometry node** – Keyframe selections, calculate relative motion between keyframes.
Calculate the robot current pose.
    - Internal Odometry - Algorithm inside this node calculates relative motion. 
    - External Odometry - Relative motion is supplied externally.

- **DA node** – Create factors and initialize state for the belief.

- **Belief node** – Belief optimization.

- **Map node** – Simulate scans from visited places, samples and trajectory validations.

_Passive SLAM runs in a loop until the user decides to stop it._

-----

### Active SLAM data flow
![active_slam_dat_flow.PNG](https://bytebucket.org/ANPL/anpl_mrbsp/wiki/figures/active_slam_data_flow.png?token=8e518bd66c8cf968d9d9f1638eea33ec69b6fd85&rev=4bf0cea8ecb560978867942a3e21291e11af65c3)

##### **Nodes:**

- Passive nodes

- **State machine node** – Decide which active node will be call.

- **Action generator node** – Generating candidate actions for the planner node.

- **Planner node** – Evaluate candidate actions and return to state machine node the chosen actions.

- **Controller node (Path following and obstacle avoidance)** – Receives desired and estimated poses. Outputs velocity command to the robot actuators.

- **Collision detection node** – Check for immediate collisions using current scans.

The active SLAM is managed by the state machine.

-----

#### Utility nodes

- **Mrbsp ros msgs** – Provide custom ROS messages and service to exchange data between nodes.

- **Mrbsp ros utils** – Provide headers with utility functions.

- **Config node** – Generate global setting for the experiment (e.g. creating a results folder).

- **Mrbsp scenarios** – Contains configuration files to run different scenarios. Results are stored in this 
packages.

- **Rosbag node** – Provide a mechanism to run the code by reading sensors data directly from bagfiles.

-----

#### Summary

##### ANPL’s software code has 14 code blocks:

|  Utility packages  |  Passive SLAM |        Active SLAM       |
|:------------------:|:-------------:|:------------------------:|
|   mrbsp ros msgs   | odometry node |    state machine node    |
|   mrbsp ros utils  |    da node    |   action generator node  |
|     logger	     |  belief node  |       planner node       |
| scenarios packages |    map node   |      controller node     |
|    		         |               | collision detection node |

- Each code block contains executables with the same purpose.

- Each code block contains a base class, and all executable in the package inherit from it. The base class contains member and function that are common to the package executables.

- When running the code only one executable from each package should be executed.

- Not all packages need to be involved.

- Implementation is possible with C++, python and Matlab.

-----

**[Back to mrbsp_ros wiki home](https://bitbucket.org/ANPL/anpl_mrbsp/wiki/Home)**