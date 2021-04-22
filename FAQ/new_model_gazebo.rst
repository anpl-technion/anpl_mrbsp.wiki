In '~/.bashrc' add the following line:

export GAZEBO_MODEL_PATH=<path_to_directory_of_the_model>:$GAZEBO_MODEL_PATH



Now gazebo will also load models/worlds from the directory you added to the env variable.