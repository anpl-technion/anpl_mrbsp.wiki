# Visual SLAM using ORB-SLAM2 #

## Prerequisites ##
1. ORB-SLAM2 (with the GTSAM Transformer expansion). Can be found [here](https://bitbucket.org/ANPL/orb-slam2/src/master/). It should be installed in /usr/ANPLprefix/orb-slam2.
2. mrbsp_ros compiled with the branch **or-vi_project** 

## Introduction ##
In general, to use ORB-SLAM2 as a visual pipeline for keyframes and landmarks, we need 5 things:

1. Vision streaming source
2. TF between the optical frame of the streaming source and the it's camera link 
3. ORB-SLAM2 
4. Odometry source 
5. Centralize inference engine

An example can be found in the **orb_slam_passive** scenario.

The connection between the new extended version of ORB-SLAM2 and the ROS interface is through the **orb_slam2_wrapper** package. The ORB-SLAM2 provides method **GtsamTransformer::checkForNewData()** which returns a tuple as described here:

```
#!c++

  /**
   * Returns tuple contains:
   * 1. Boolean indicates if there is a new data or not
   * 2. Optional Boolean indicates if the data is incremental update
   * 3. Optional string contains graph of the added factors since the last call to the function (serialized)
   * 4. Optional vector contains the indices of the factors had removed since the last call to the function
   * 5. Optional GTSAM KeyList contains the keys of the added states (keyframes/landmarks) since the last call to the function
   * 6. Optional GTSAM KeyList contains the keys of the removed states (keyframes/landmarks) since the last call to the function
   * 7. Optional GTSAM Values object contains the values of entire graph (serialized)
   * 8. Optional tuple of the most recent keyframe symbol (serialized), its timestamp, and its Pose3 (serialized)
   */
```
The wrapper trying to get a new data in an infinite loop. Each time there is a new data, he publish it through ROS publishers. 

The pipeline of the keyframes and the landmarks is:

**ORB-SLAM2 -> orb_slam2_wrapper -> DA -> belief**
{EF: maybe add here a block diagram of how your work is infused in current infrastructure- similar to what we draw on the whiteboard}

Currently, the belief node is using Levenberg-Marquet algorithm to optimize the data.

## Vision streaming source ##
Any video stream from monocular/stereo camera (live or from bag file) can be used.
We can use the ZED stereo camera for our stream source using **zed_wrapper_anpl** package:

```
#!bash

roslaunch zed_wrapper_anpl camera_zed_nodelet.launch
```
or
```
#!bash

roslaunch zed_wrapper_anpl camera_zed_node.launch
```
The usage of [nodelets](http://wiki.ros.org/nodelet) are preferred so the heavy video data publishing to the different listeners can be done via shared pointers instead of the actual data.

Those launch files can be configured through argument.

## TF ##
In order to transform the data from the optical frame (X-right Y-down Z-forward) of the streaming source into the camera link (X-forward Y-left Z-up), we should provide a ROS TF between the two. 

We can do so using [joint_state_publisher](http://wiki.ros.org/joint_state_publisher) and [robot_state_publisher](http://wiki.ros.org/robot_state_publisher). 

For using the already defined robot description for the quad (dji f450) with the ZED camera:

```
#!bash

roslaunch odometry_node description.launch
```
More information about TFs can be found [here](http://wiki.ros.org/tf).

## ORB-SLAM2 ##
To run ORB-SLAM2:

```
#!bash

roslaunch orb_slam2_wrapper orb_slam2_nodelet.launch
```
or
```
#!bash

roslaunch orb_slam2_wrapper orb_slam2.launch
```
Again, it is preferred to work with the nodelet (it is possible only if using the ZED as the streaming source in its nodelet version).

ORB-SLAM2 needs the following arguments:

* method (STEREO/MONO)

* camera_frame (same name as provided by the TF)

* optical_frame (same name as provided by the TF)

* pose_topic (the topic which ORB-SLAM2 will publish its output)

* left_camera_topic

* right_camera_topic

* path_settings (default file located in orb_slam2_wrapper/config/zed_orb_slam2.yaml)

In case of **MONO** stream, just the **left_camera_topic** argument is matter.

In addition, all of the camera parameters (intrinsic parameters, resolution, fps, etc.) needs to be set in the **path_settings** yaml file.

The **left_camera_topic** and **right_camera_topic** should provide already rectified images. In case the streaming source provide unrectified images, there is a ROS package [image_proc](http://wiki.ros.org/image_proc) to create the rectified images.

The **zed_wrapper_anpl** provides rectified images.

## Odometry source ##
In order to run the ANPL inference system, we must provide an odometry source. It can be any odometry source (ZED visual-inertial odometry, wheels encoders, IMU) or any combination of them (using ekf - extended kalman filter). The only rule is to provide the odometry in **nav_msgs::Odometry** ROS msg type.

If we want to use combined odometry from different sources, we can [robot_localization](http://wiki.ros.org/robot_localization) ROS package by launching:

```
#!bash

roslaunch odometry_node ekf.launch
```
which will use odometry_node/config/ekf.yaml configuration file. All we need to set is the sources we want to combine. Each input should provide its data together with a covariance matrix, so the kalman filter will be able to handle it. The possible inputs:

* nav_msgs::Odometry

* geometry_msgs::PoseWithCovarianceStamped

* geometry_msgs::TwistWithCovarianceStamped

* sensor_msgs::Imu

By default, the output topic of the kalman filter is /odometry/filtered


In the **orb_slam_passive** scenario we are using the odometry from the ZED camera. Since it arrives in **geometry_msgs::PoseWithCovarianceStamped** type, we are converting it using **odom_converter_node** located in the **odometry_node** package. To add it to a launch file:

```
#!xml

<node pkg="odometry_node" type="odom_converter_node" name="odom_converter_node" >
    <rosparam>
      input_topic: "/zed/odom"
      output_topic: "/zed/odom/odometry"
    </rosparam>
</node>
```
**input_topic** is the topic of the type **geometry_msgs::PoseWithCovarianceStamped**

**output_topic** is the topic of the type **nav_msgs::Odometry**

The topic of the odometry needs to be set in the scenarios/orb_slam_passive/config_files/robot_A.yaml in the **topics->odom** parameter. The initial position and orientation should all be set to zeros.

Eventually, to run the odometry node:

```
#!bash

roslaunch orb_slam_passive robot_A_setup.launch
```

In our case, the odometry node needs to be passive, in the manner that the ORB-SLAM2 is the one who declare when a new keyframe is created. Thus, the **odometry_node_as_slave** parameter needs to be **True**. In the **orb_slam_passive** scenario, this parameter is located in scenarios/orb_slam_passive/config_files/visual_slam.yaml

## Centralize inference engine ##
All the building blocks for the inference,

* DA

* Belief

* Map

can be run together:

```
#!bash

roslaunch orb_slam_passive centralized_passive_demo.launch
```

## Summary ##
In case we want to use the pre-configured **orb_slam_passive** scenario, where the robot is the quad, equipped with ZED camera that also provides the odometry:

```
#!bash

roslaunch odometry_node description.launch
```
```
#!bash

roslaunch zed_wrapper_anpl camera_zed_node.launch
```
```
#!bash

roslaunch orb_slam_passive centralized_passive_demo.launch
```
```
#!bash

roslaunch orb_slam_passive robot_A_setup.launch
```
It will use the ZED camera as a STEREO input. The updates from the ORB-SLAM2 will arrive in batch mode, which each update contains the whole factor graph.

The relevant configuration files are:

* scenarios/orb_slam_passive/config_files/visual_slam.yaml

* scenarios/orb_slam_passive/config_files/robot_A.yaml

* orb_slam2_wrapper/config/zed_orb_slam2.yaml

* the launch files themselves (there are arguments inside)

IMPORTANT - all the factor graphs remain in optical frame. To transform gtsam::Pose3 we can use the function transformPose3To(...) from the belief node:


```
#!c++

gtsam::Pose3 RobotBeliefIsam2::transformPose3To(const gtsam::Pose3 &original_pose, std::string from_frame, std::string to_frame) {
  gtsam::Matrix3 Rwc = original_pose.rotation().transpose();
  gtsam::Vector3 twc = -Rwc * original_pose.translation().vector();
  Eigen::Quaterniond orientation(Rwc);

  geometry_msgs::PoseStamped original_pose_msg, transformed_pose_msg;
  original_pose_msg.header.frame_id = from_frame;
  original_pose_msg.header.stamp = ros::Time::now();
  original_pose_msg.pose.position.x = twc.x();
  original_pose_msg.pose.position.y = twc.y();
  original_pose_msg.pose.position.z = twc.z();
  original_pose_msg.pose.orientation.x = orientation.x();
  original_pose_msg.pose.orientation.y = orientation.y();
  original_pose_msg.pose.orientation.z = orientation.z();
  original_pose_msg.pose.orientation.w = orientation.w();

  gtsam::Pose3 out_pose;
  try {
    m_tf_listener.transformPose(to_frame, original_pose_msg, transformed_pose_msg);
    gtsam::Quaternion quat(transformed_pose_msg.pose.orientation.w,
                           transformed_pose_msg.pose.orientation.x,
                           transformed_pose_msg.pose.orientation.y,
                           transformed_pose_msg.pose.orientation.z);
    gtsam::Point3 point(transformed_pose_msg.pose.position.x, transformed_pose_msg.pose.position.y, transformed_pose_msg.pose.position.z);
    out_pose = gtsam::Pose3(quat, point);
  }
  catch (tf::TransformException &e) {
    ROS_WARN_STREAM("tf exception: " << e.what());
    return original_pose;
  }
  return out_pose;
}
```