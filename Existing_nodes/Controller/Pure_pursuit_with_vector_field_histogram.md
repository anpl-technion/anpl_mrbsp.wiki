# **Pure pursuit with vector field histogram**

Avoid obstacles based on range sensor data while following a path for a differential drive robot.

This package is generated from MATLAB's Simulink implementation of the Pure Pursuit and Vector field histogram algorithms using Simulink C/C++ coder.

![pp_vfh_simulink_model.png](https://bytebucket.org/ANPL/anpl_mrbsp/wiki/figures/pure_persuit_simulink.png?token=5b0d05960a59e41f1421710aef8e27d849b3344f&rev=53fd3f868c560066c2635bd17b202107de5df5f1)

## **References**
[1] Coulter, R. Implementation of the Pure Pursuit Path Tracking Algorithm. Carnegie Mellon University, Pittsburgh, Pennsylvania, Jan 1990.

[2] Borenstein, J., and Y. Koren. "The Vector Field Histogram - Fast Obstacle Avoidance for Mobile Robots." IEEE Journal of Robotics and Automation. Vol. 7, Number 3, 1991, pp.278–88.

[3] Ulrich, I., and J. Borenstein. "VFH : Reliable Obstacle Avoidance for Fast Mobile Robots." Proceedings. 1998 IEEE International Conference on Robotics and Automation. (1998): 1572–1577.

## **ROS package**
**pure_pursuit_with_vfh**

#### Subscribed Topics

* **`current_pose`** ([geometry_msgs/Pose])

	The robot's current pose in the world frame

* **`laser/scan`** ([sensor_msgs/LaserScan])

	2D laser scan


* **`next_waypoint`** ([geometry_msgs/Pose])
       
	Referent pose in the world frame. Currently only position coordinates (x,y) are used.

* **`emergency_stop`** ([std_msgs/Bool])

	Flag to signal going to emergency stop (e.g. from a higer-level safety mechanism)


#### Published Topics

* **`cmd_vel`** ([geometry_msgs/Twist])

	Control linear and angular velocity

#### Services

([None])


#### Parameters

* **`goal_radius`** (double, default: 0.1 m)

	Goal tolerance, i.e. radius of the circular region around the goal inside which the goal is considered reached.


##### Pure pursuit
* **`desired_lin_vel`** (double, default: 0.3 m/s)

	Desired linear velocity of the robot. The controller assumes that the robot drives at a constant linear velocity and that the computed angular velocity is independent of the linear velocity.

* **`lookahead_dist`** (double, default: 1.0 m)

	This parameter is used to compute a look-ahead point on the path, which is an instantaneous local goal for the robot.

* **`max_ang_vel`** (double, default: 1.0 rad/s)

	Maximum angular velocity of the robot. The controller saturates the absolute angular velocity output at the given value.


##### Vector field histogram

* **`range_dist`** (double 1x2 array, default: [0.05 m, 2.0 m])

	Limits for range readings specified as 1x2 array [*rmin, rmax*]. Only range readings that are inside these limits are taken into account in VFH. These limits depend on the sensor ranges and distance of the obstacles that we want to ignore.

* **`hist_thr`** (double 1x2 array, default: [3, 6])

	Thresholds for binary histogram computation. The algorithm uses these thresholds to compute the binary histogram from the polar obstacle density. Polar obstacle density values higher than the upper threshold are represented as occupied space (1) in the binary histogram. Values smaller than the lower threshold are represented as free space (0). Values that fall between the limits are set to the values in the previous binary histogram, with the default being free space (0).

* **`robot_radius`** (double, default: 0.3 m)

	Radius of the robot. This dimension defines the smallest circle that can circumscribe your robot.


* **`safety_dist`** (double, default: 0.1 m)

	 A safety distance to leave around the robot in addition to the value of the `robot_radius` parameter. The sum of the robot radius and the safety distance is used to compute the obstacle-free direction.


* **`min_turning_radius`** (double, default: 0.3 m)

	Minimum turning radius for the robot moving at its current speed. `min_turning_radius` is the biggest when moving in the maximum speed *max_lin_vel*, i.e. `min_turning_radius` <= *max_lin_vel* / `max_ang_vel`.


* **`target_dir_w`** (double, default: 5)

	Cost function weight for moving toward the target direction. To follow a target direction, set this weight to be higher than the sum of the `current_dir_w` and `prev_dir_w`.

* **`current_dir_w`** (double, default: 2)

	Cost function weight for moving the robot in the current heading direction.


* **`prev_dir_w`** (double, default: 2)

	Cost function weight for moving the robot in the previously selected steering direction.


* Number of angular sectors in the vector field histogram (double, default: 240)

	This is a Simulink VFH block parameter. This property defines the number of bins used to create the histograms. This property is non-tunable. You can only set it at compilation time. **Changing it requires code regeneration.**


#### Note

Simulink model has ROS messages with variable-length arrays. These arrays will be converted to fixed-length arrays in the generated C++ code with a maximum length specified in the Tools -> Robot Operating System -> Manage Array Sizes. If array length of incoming message is greater than specified maximum length, the message will be truncated with a warning.

* Laser scan size

	Number of point samples per scan. Default set to 720 (simulated Hokuyo laser). This number should be the same as in the robot description file used in simulation or to the output rate of the real sensor. **Changing it requires code regeneration.**

-----

**[Back to controllers implemetations](https://bitbucket.org/ANPL/anpl_mrbsp/wiki/Existing_nodes/Controller/Controller%20node%20implementations)**