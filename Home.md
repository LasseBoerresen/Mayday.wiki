# Welcome to the Lumos wiki!

To work with the robot at the present state of development, do the following:

1. Take a full system backup with deja-dup, so library changes can be reverted after messing around. 
`sudo deja-dup-preferences 
* backup '/', ignore '/media/lb/lacie', backup to '/media/lb/lacie/dejadup_sudo'`

2. source ros environment so ROS_PACKAGE_PATH gets populated. It should be done automatically by ~/bashrc, but if autocomplete does not work, or roscd does not exist, run:

`source /opt/ros/kinetic/setup.bash`

`source /home/lb/catkin_ws/devel/setup.bash`

3. Run this launch file to run the simulation and visualization

`roslaunch mayday_gazebo mayday.launch`

The following is now automatic in mayday.launch:

1. run rqt to play with the robot

`rosrun rqt_gui rqt_gui`

2. run rviz to visualize robot. set fixed frame to base_link. add robot_model

`rosrun rviz rviz`


4. To control the simulated (and real when I get set up the subscriber in the dynamixel script) robot using rostopic publish, run:

`rosrun mayday_control motion_control.py`

6. check in changes to git for /home/lb/Mayday.
7. take another system backup