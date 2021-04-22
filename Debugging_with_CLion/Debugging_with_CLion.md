**Debugging in CLion**

In this page I describe one way to debug ROS nodes in CLion. I will demonstrate this on debugging **action_generator_node** located in the catkin workspace **planning_ws**. Make required changes to fit your ROS ecosystem and node you want to debug.

1. Edit CMakeLists.txt and instruct compiler to generate Debug symbols for the build target by setting CMAKE_BUILD_TYPE variable to Debug after defining a project name e.g.

        > rosed action_generator_node CMakeLists.txt
            cmake_minimum_required(VERSION 2.8.3)
            project(action_generator_node)
            SET(CMAKE_BUILD_TYPE Debug)


2. Build the ROS package(s)

    ```
        > catkin build
    ```

3. Start CLion from a terminal with ROS environment variables set

        > source `roscd; pwd`/setup.bash  (this loads planning_ws/devel/setup.bash)
        > clion.sh


4. Import project to debug into CLion. **Point to project's build directory of the catkin workspace that contains catkin generated Makefiles!**

    File -> Import Project

    ![CLion_import_project.png](../figures/CLion/CLion_import_project.png)

    ![CLion_import_project_select_project_files.png](../figures/CLion/CLion_import_project_select_project_files.png)

    ![open_source_files.png](../figures/CLion/open_source_files.png)

    *Project structure*
    
    ![project_structure.png](../figures/CLion/project_structure.png)


5. Run all nodes that are not being debugged and are required by the debugged one. Set the required ROS parameters. You can use launch files as usual, but you then need to exclude the node that you want to debug and those that need to be run after the one being debugged.

    e.g. for debugging action generator in a known map using planner unit tests one can run this launch file to set parameters and run visualization

    ``` #!xml
    
        <launch>
    
        <arg name="world_octomap" value="$(find action_generator_node)/worlds/willowgarage_center_21_0.bt"  />>
    
          <group ns="action_generator">
                   <param name="method" value="ompl" /> <!-- "ompl" | "interactive" | "mp" -->
                 <!-- If the method is OMPL, this world map will be used -->
                   <param name="world_octomap" value="$(arg world_octomap)" />
          </group>
    
          <include file="$(find action_generator_node)/launch/generate_actions_interactively.launch">
              <arg name="map" default="$(arg world_octomap)"/>
          </include>
    
          <group ns="planner">
            <param name="planner_type" value="cpp" /> <!-- "cpp" or "matlab" -->
            <param name="unit_tests" value="true" />
          </group>
    
    
        </launch>
    
    ```


5. Setup Debug configuration in CLion
    - Run -> Edit Configurations

        Select executable to debug (name of the ros node) and its arguments if any


    ![run_debug_configuration.png](../figures/CLion/run_debug_configuration.png)

6. Set the breakpoints

    ![breakpoint.png](../figures/CLion/breakpoint.png)

6. Run the debugger in CLion

    - Run -> Debug 'name of the configuration'
        
        e.g. Run -> Debug 'action_generator_node' or SHIFT+F9

7. You should now be in the debug mode stopped at the first breakpoint. Use CLion Debugger commands to execute commands step by step (e.g. F8)

    Usual use case would be to put the breakpoint in one of the callbacks to be triggered by ROS events.
    In the above example you can acomplish that by resuming program execution (F9) and set the breakpoint inside the service callback.

    ![debugging_active.png](../figures/CLion/debugging_active.png)

8. Run the rest of the nodes whose outputs are required by the debugged one

    ```
        > rosrun planner_node planner
    ```