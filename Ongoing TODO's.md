### General:
- Logger_flash_frequency

### Odometry:
- change odometry_laser to odometry_external

### Near future:
-  don’t need ICP in high rate, only btw keyframes

### Future improvements:
- reconstruct ROS parameters of an experiment
- odometry: sync btw external odometry and sensor (e.g. laser)
- keyframe: generalize pointcloud to 2D/3D
- possible double counting information in DA when generating multi robot factors due to parallelism
- consider sharing memory between centralized nodes since they exchange lots of data