##**odometry with laser measurements**

Odometry node for keyframe with laser measurements.

----

## **ROS package**
**odometry_laser_keyframes**

#### Subscribed Topics

* **`odom_sub`** ([geometry_msgs/Odometry])

	Odometry messages input from single odometry sensor or from EKF

* **`laser_sub`** ([sensor_msgs/LaserScan])

	2D laser scans messages input from the robot lidar sensor

* **`pointcloud_sub`** ([sensor_msgs/PointCloud2])

	3D depth pointcloud messages input from the robot depth sensor

* **`optimize_pose_sub`** ([mrbsp_ros_msgs/GtsamSerPose3])

	Updated robot pose after belief optimization (gtsam Pose3 serialized object)

* **`ground_truth`** ([gazebo_msgs/ModelStates])

	Ground truth from gazebo simulation


#### Published Topics

* **`laser_pub`** ([sensor_msgs/LaserScan])

	2D laser scans messages publisher with the robot frame id

* **`keyframe_info_pub`** ([mrbsp_ros_msgs/KeyframeInit] or [mrbsp_ros_msgs/KeyframeInitRgbd])

	Publish keyframe information to DA node. the message type is depend on is_3D_vis parameter.

* **`robot_ground_truth_pub`** ([nav_msgs::Path])

	Ground truth trajectory

* **`estimated_path_pub`** ([nav_msgs::Path])

	Estimated robot trajectory

* **`current_odom_pub`** ([nav_msgs::Odometry])

	Estimated robot pose (position and orientation)


#### Services

* **`preceive_init_check`** ([mrbsp_ros_msgs/InitCheck])

	Stop the state machine and exit


#### Parameters

* **`robot_id`** (string, default: "A")

	The robot id (to distinguish between robots)

* **`robot_name`** (string)

	The robot name (e.g. "Pioneer1")

* **`init_pose/position/X`** (double, default: 0.0)

	Initial X position of the robot

* **`init_pose/position/Y`** (double, default: 0.0)

	Initial Y position of the robot

* **`init_pose/position/Z`** (double, default: 0.0)

	Initial Z position of the robot

* **`init_pose/orientation/Yaw`** (double, default: 0.0)

	Initial yaw orientation of the robot

* **`init_pose/orientation/Pitch`** (double, default: 0.0)

	Initial yaw orientation of the robot

* **`init_pose/orientation/Roll`** (double, default: 0.0)

	Initial yaw orientation of the robot

* **`topics/odom`** (string)

	Odometry messages topic

* **`topics/laser`** (string)

	Laser messages topic

* **`topics/pointcloud`** (string)

	Laser messages topic

* **`topics/ground_truth`** (string)

	[optional] Ground truth pose messages topic (for gazebo simulation only)

* **`visualize_laser`** (boolean, default: false)

	If true, re publish the laser scan in the robot frame

* **`is_3D_vis`** (boolean, default: false)

	If true, publish keyframe messages with 3D pointcloud measurements

* **`index_timeout_threshold`** (integer, default: 50)

	Topological distance between current keyframe index and last optimized index (keyframe index subtraction). If the topological distance is greater than this parameter warn the user.

* **`informative_condition/distance`** (double, default: 1.0)

	Minimum distance the robot travels before creating new keyframe

* **`informative_condition/yaw`** (double, default: 1.0)

	Minimum rotation the robot rotate before creating new keyframe

* **`velocity_update_rate`** (double, default: 10.0)

	Robot estimated pose publish rate

-----

**[Back to odometry node implementations](https://bitbucket.org/ANPL/anpl_mrbsp/wiki/Existing_nodes/Odometry/Odometry%20node%20implementations)**