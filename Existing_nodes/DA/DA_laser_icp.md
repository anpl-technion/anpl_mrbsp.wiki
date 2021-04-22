##**odometry with laser measurements**

DA implementation for multi robot with icp laser scans matching

----

## **ROS package**
**da_laser_icp**

#### Subscribed Topics

* **`keyframe_init_rgbd_sub`** ([mrbsp_ros_msgs/KeyframeInitRgbd])

	Keyframes information with 2D laser scans and 3D pointclouds

* **`keyframe_init_sub`** ([mrbsp_ros_msgs/KeyframeInit])

	Keyframes information with 2D laser scans

* **`updated_values_sub`** ([mrbsp_ros_msgs/GtsamSerValues])

	Updated keyframes poses after belief optimization

* **`loop_closure_sub`** ([mrbsp_ros_msgs/KeyframeInit])

	Keyframe information to search for loop closure

* **`multirobot_sub`** ([mrbsp_ros_msgs/KeyframeInit])

	Keyframe information to search for loop closure


#### Published Topics

* **`map_data_3D_pub`** ([mrbsp_ros_msgs/MapData3D])

	3D Pointclouds and their poses to generate 3D map

* **`map_data_2D_pub`** ([mrbsp_ros_msgs/MapData])

	3D Pointclouds and their poses to generate 3D map

* **`loop_closure_pub`** ([mrbsp_ros_msgs/KeyframeInit])

	Keyframe information to search for loop closure

* **`multirobot_pub`** ([mrbsp_ros_msgs/KeyframeInit])

	Keyframe information to search for loop closure

* **`factors_and_values_pub`** ([mrbsp_ros_msgs/GtsamFactorGraph])

	Publish factors and values to the belief


#### Services

* **`da_check_last_index`** ([mrbsp_ros_msgs/LastIndexInDa])

	Return the last keyframe (for specific robot id) that was stored in the DA

* **`da_init_check_service`** ([mrbsp_ros_msgs/InitCheck])

	Return true if the da is initialized


#### Parameters

##### *Loop closure parameters:*

* **`loop_closure/perform`** (boolean, default: true)

	If true, search for loop closures

* **`loop_closure/parallel`** (boolean, default: true)

	If true, search for loop closures in seperate thread

* **`loop_closure/min_index_range`** (double, default: 10.0)

	Topological distance for loop closure search (don't compare scans with topological distance lower value from this parameter. After loop closure is detected, increase scan index by this value)

* **`loop_closure/spatial_search_range`** (double, default: 5.0)

	Spatial range condition to perform icp between two scans. If the euclidean distance between two keyframe is greater from this value, don't perform icp between the two scans.

##### *Multi-robots factors parameters:*

* **`multi_robot/perform`** (boolean, default: true)

	If true, search for scan matches between scan from different robot

* **`multi_robot/parallel`** (boolean, default: true)

	If true, search for scan matches between scan from different robot in seperate thread

* **`multi_robot/spatial_search_range`** (double, default: 2.0)

	Spatial range condition to perform icp between two scans. If the euclidean distance between two keyframe is greater from this value, don't perform icp between the two scans.

##### *ICP parameters:*

* **`icp/max_iters`** (double, default: 50)

	Max iterations for icp calculation

* **`icp/stopping_thresh`** (double, default: 0.000001)

	Stoping threshold (in [m]) for icp calculation

* **`icp/inlier_thresh_sq`** (double, default: 0.5)

	Inlier threshold (in [m]) for icp calculation

* **`icp/nn_matching_percentage/sliding_window`** (double, default: 0.0)

	Icp score (% of nearest neighbors matches) minimum score threshold to accept icp match when comparing scan whitin the sliding window (compare between the latest scans)

* **`icp/nn_matching_percentage/loop_closure`** (double, default: 0.0)

	Icp score (% of nearest neighbors matches) minimum score threshold to accept icp match when comparing scan for loop closure search

* **`icp/nn_matching_percentage/multi_robot`** (double, default: 0.0)

	Icp score (% of nearest neighbors matches) minimum score threshold to accept icp match when comparing scan for multi-robot scans matching

##### *Prior noise models parameters:*

* **`noise_model/prior/sigma_yaw`** (double, default: 1E-6)

	Noise model sigma for prior yaw value [rad]

* **`noise_model/prior/sigma_pitch`** (double, default: 1E-6)

	Noise model sigma for prior pitch value [rad]

* **`noise_model/prior/sigma_roll`** (double, default: 1E-6)

	Noise model sigma for prior roll value [rad]

* **`noise_model/prior/sigma_x`** (double, default: 1E-3)

	Noise model sigma for prior X value [m]

* **`noise_model/prior/sigma_y`** (double, default: 1E-3)

	Noise model sigma for prior Y value [m]

* **`noise_model/prior/sigma_z`** (double, default: 1E-3)

	Noise model sigma for prior Z value [m]

##### *Odometry measurements noise models parameters:*

* **`noise_model/odom/sigma_yaw`** (double, default: 0.085)

	Noise model sigma for odom measurement yaw value [rad]

* **`noise_model/odom/sigma_pitch`** (double, default: 0.085)

	Noise model sigma for odom measurement pitch value [rad]

* **`noise_model/odom/sigma_roll`** (double, default: 0.085)

	Noise model sigma for odom measurement roll value [rad]

* **`noise_model/odom/sigma_x`** (double, default: 0.1)

	Noise model sigma for odom measurement X value [m]

* **`noise_model/odom/sigma_y`** (double, default: 0.1)

	Noise model sigma for odom measurement Y value [m]

* **`noise_model/odom/sigma_z`** (double, default: 0.1)

	Noise model sigma for odom measurement Z value [m]

##### *ICP measurements noise models parameters:*

* **`noise_model/icp/dynamic_error_percentage`** (double, default: 0.1)

	The noise model will be the size of the icp measurements multiply by this parameter. If this parameter is equal or less than 0 the icp noise model will be constant

* **`noise_model/icp/sigma_yaw`** (double, default: 0.085)

	Noise model sigma for icp measurement yaw value [rad]

* **`noise_model/icp/sigma_pitch`** (double, default: 0.085)

	Noise model sigma for icp measurement pitch value [rad]

* **`noise_model/icp/sigma_roll`** (double, default: 0.085)

	Noise model sigma for icp measurement roll value [rad]

* **`noise_model/icp/sigma_x`** (double, default: 0.1)

	Noise model sigma for icp measurement X value [m]

* **`noise_model/icp/sigma_y`** (double, default: 0.1)

	Noise model sigma for icp measurement Y value [m]

* **`noise_model/icp/sigma_z`** (double, default: 0.1)

	Noise model sigma for icp measurement Z value [m]

-----

**[Back to DA node implementations](https://bitbucket.org/ANPL/anpl_mrbsp/wiki/Existing_nodes/DA/Data%20association%20node%20implemetations)**