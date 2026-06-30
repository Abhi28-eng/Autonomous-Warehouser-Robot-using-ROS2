Autonomous Warehouse Robot 
ROS2 Humble + Gazebo based autonomous warehouse robot with obstacle avoidance using 
LiDAR. 
 
Features - Differential drive robot - LiDAR based obstacle detection - Gazebo simulation - ROS2 Humble - Obstacle avoidance behaviour - Automatic path recovery 
 
Requirements - Ubuntu 22.04 - ROS2 Humble - Gazebo Classic 
 
Build 
bash 
cd ~/obstacle_ws 
source /opt/ros/humble/setup.bash 
colcon build 
 
Run 
Terminal 1: 
source /opt/ros/humble/setup.bash 
source ~/obstacle_ws/install/setup.bash 
ros2 launch autonomous_robot robot.launch.py 

Terminal 2: 
source /opt/ros/humble/setup.bash 
source ~/obstacle_ws/install/setup.bash 
ros2 run autonomous_robot obstacle_avoidance
