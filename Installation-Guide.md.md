clone the repository in wsl here: 
- git clone -b neptr git@github.com:kryzical/neptr2_ws.git

go the the root of the repository and reopen the container

enable permission for the .sh file
- chmod +x autoign.sh

source with the following: 
- source /opt/ros/humble/setup.bash

run the .sh file
- ./autoign.sh

------------
at the root (home/ws)

run: colcon build
this will build your packages and stuff thats in the repo

ros2 launch ros_gz_example_bringup neptr.launch.py

this will launch a gazebo sim, non-working rviz2 and non-working control panel 

