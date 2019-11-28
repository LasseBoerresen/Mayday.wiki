# Welcome to the Mayday wiki!


<iframe width="560" height="315" src="https://www.youtube.com/embed/liucpPML-Sw" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>


To work with the robot at the present state of development, do the following:

1. Take a full system backup with deja-dup, so library changes can be reverted after messing around. 
    1. `sudo deja-dup-preferences`
    1. backup '/', ignore '/media/lb/lacie', backup to '/media/lb/lacie/dejadup_sudo'

1. Source ros environment so ROS_PACKAGE_PATH gets populated. It should be done automatically by ~/bashrc, but if autocomplete does not work, or roscd does not exist, run:
    1. `source /opt/ros/kinetic/setup.bash`
    1. `source /home/lb/catkin_ws/devel/setup.bash`

1. Run this launch file to run the simulation and visualization
    1. `roslaunch mayday_gazebo mayday.launch`

1. The following is now automatic in mayday.launch:
    1. run rqt to play with the robot
        1. `rosrun rqt_gui rqt_gui`

    1. run rviz to visualize robot. set fixed frame to base_link. add robot_model
        1. `rosrun rviz rviz`

1. To control the simulated (and real when I get set up the subscriber in the dynamixel script) robot using rostopic publish, run:
    1. `rosrun mayday_control motion_control.py`

1. check in changes to git for /home/lb/Mayday.
1. take another system backup