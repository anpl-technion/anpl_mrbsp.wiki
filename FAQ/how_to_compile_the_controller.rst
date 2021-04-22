**Change the config:**

**1**.open a new workspace folder:
i.e. mkdir ~/ANPL/infrastructure/matlab_ws
(no need to initilize the workspace, simulink will do it)

**2**.copy 'convert_to_anpl_ros_pkg.sh' and 'Pure_Pursuit_With_VFH.slx' to matlab_ws

**3**.open .slx file in simulink
go to "Code->C/C++ Code->Code Generation Options..."

**4**.choose "Hardware Implementation"
click Target hardware resources"
in "Device parameters":
change 'Device address' and 'Username' to your address and username
i.e. aevadim-16 && ANPL_ws
then in "Build options":
choose 'Build and Run', the ros folder in your system
and in 'Catkin workspace' put the path to the new workspace you created, i.e. ~/ANPL/infrastructure/matlab_ws

**To compile:**

**5**.open a terminal and run 'roscore'

**6**.in simulink press Ctrl+B or go to "Code->C/C++ Code->Deploy to Hardware"

**7**.an error will appear in Diagnostic Viewer:
"Folder '~/ANPL/infrastructure/matlab_ws' does not contain a valid Catkin workspace. Click the 'Fix' button to initialize the Catkin workspace.".
Click on 'Fix'

**To copy back to mrbsp_ws:**

**8**.open a terminal and go to the new workspace (i.e. maltab_ws)

**9**.run ./convert_to_anpl_ros_pkg.sh Pure_Pursuit_With_VFH src ~/ANPL/infrastructure/mrbsp_ws/src/mrbsp_ros/controller_node

**10**.go to mrbsp_ws and run 'catkin build'