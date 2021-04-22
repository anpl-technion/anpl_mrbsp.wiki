In the scenario's <world_name>.world (should be located in "anpl_inf/gazebo_worlds") file you should have the following line in between your <world>..</world> tags, which loads the octomap plugin:
<plugin name='gazebo_octomap' filename='librotors_gazebo_octomap_plugin.so'/>

Launch gazebo with your world, if there are robots on the map move them away from it (or they will be shown as walls in the octomap).

Make a service call as follows, to create an octomap:
rosservice call /world/get_octomap '{bounding_box_origin: {x: <num>, y: <num>, z: <num>}, bounding_box_lengths: {x: <num>, y: <num>, z: <num>}, leaf_size: 0.1, filename: <name>.bt}'

example:

rosservice call /world/get_octomap '{bounding_box_origin: {x: -3.0, y: 0.0, z: 0.4}, bounding_box_lengths: {x: 20, y: 16, z: 0.5}, leaf_size: 0.1, filename: ANPL_Lab_real_test.bt}'
will generate a box sized 20x16x0.5 which origin in (-3,0,0.4) with file name: ANPL_Lab_real_test.bt

A file named <name>.bt will be created in "~/.ros", move it to "action_generator_node/worlds".
Don't forget to change in the launch file the value of world_octomap to match <name>.