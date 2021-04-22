## How to generate a new scenario: ##

- Open a new terminal and go to mrbsp_ros location
```
cd [WORKSPACE_PATH]/src/anpl_mrbsp
```
- Go to scenarios folder
```
cd scenarios
```
- Create new catkin package with the scenario name
```
catkin create pkg {NEW_SCENARIO_NAME}
```
- Build the new package 
```
catkin build {NEW_SCENARIO_NAME}
```
- Load the environment variables
> * This can be done for the specific terminal you are using with
>
>```
> source [WORKSPACE_PATH]/devel/setup.bash                                                     (1) 
>```
>
> * Or this line can be added directly to the end of **.bashrc** file, which in term makes new terminals opened with your path environment variables.
This can be done by opening **.bashrc** file with any text editor of your choice and manually adding (1) at the end. 
> * Example:
>
>```
> gedit ~/.bashrc                                                
>```
>
> * Or using the following command in terminal:
>
>```
>echo 'source [WORKSPACE_PATH]/devel/setup.bash' >> ~/.bashrc                                                
>```
- Go to the new scenario
```
roscd {NEW_SCENARIO_NAME}
```
- Create sub-folders for different file types
```
mkdir launch config_files rviz scripts
```
##   Generating Launch Files    

- In launch folder, create new launch files for each participating machine (robot or centralized station)
- *The Next Lines are example:*
```
cd launch
gedit robot_A.launch
gedit robot_B.launch
gedit centralized_machine.launch
...
```
[Launch file example](https://bitbucket.org/ANPL/anpl_mrbsp/wiki/Generate_new_scenario/Launch%20file%20example)

- Go back to the scenario folder
```
cd ..
```
- In config_files folder, create configuration files for each node you intend to run
- *The Next Lines are example:*
```
cd config_files
gedit node1.yaml
gedit node2.yaml
gedit node3.yaml
...
```
**note:** When copy paste configuration from scenarios that are already exists, check if the loaded parameters fit your needs!

[Configuration file example](https://bitbucket.org/ANPL/anpl_mrbsp/wiki/Generate_new_scenario/Configuration%20file%20example)

- Run the launch files (Its recommended to run each launch file in separate terminal)
```
roslaunch {NEW_SCENARIO_NAME} {launch_file_name}
```

-----

**[Back to anpl_mrbsp wiki home](https://bitbucket.org/ANPL/anpl_mrbsp/wiki/Home)**