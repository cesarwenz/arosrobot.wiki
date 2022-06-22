The simulation of the AROSrobot allows you to prototype and test developing algorithms. In this guide, we will show you how to simulate the robot in Gazebo, test different localization regimes, and test control systems. 

# Robot Simulation
To simulate the robot you must first launch the Gazebo environment. To do this you may choose one of the three worlds available:
1. Clearpath's map

`roslaunch arosrobot_gazebo clearpath_world.launch`

2. Empty world

`roslaunch arosrobot_gazebo empty_world.launch`

3. Orchard world

`roslaunch arosrobot_gazebo orchard_world.launch`

# Localization Methodologies

After simulating the environment, you may choose the localization regime.
In the repository, there are three methodologies to choose from.

1. SLAM-based localization

This method of localization first requires the mapping of the map and then the global localization of the robot improves. Once the map is fully mapped, the AMCL package may be used to always refer to the previously built map. Note that when using AMCL, you will be required to start at the same location where the mapping started. TO achieve the following you can launch the stack of packages in:

`roslaunch arosrobot_navigation slam_navigation.launch`

The launch file contains three different launch files namely the local localization (local_localization.launch in arosrobot_control), the SLAM navigation (gmapping.launch), and move base navigation (move_base.launch). The local localization provides the dead reckoning location of the robot using solely the encoders and IMU of the robot. This is set such that the SLAM package can use this local localization to later build the map and simultaneously localize its global position as well. The move base package provides the autonomous navigation execution of the robot by providing an embedded global planner that defines the path and a local planner that executes the path. You can observe the map, path, and the location of the robot with respect to the map using rviz.

`roslaunch arosrobot_rviz slam_rviz.launch`


2. GPS-based localization

`roslaunch arosrobot_control gazebo_gps_localization.launch`

Typically, SLAM-based localization is used in indoor environments as the SLAM may refer to more static structures such as walls, desks, etc. However, for outdoor localization, it is best to use GPS. Since the outdoors has limited static structures, the SLAM does not work as well. Instead, we rely on the GPS readings to update the global portion of the EKF. Note that the GPS is already a high-resolution RTK-GPS that provides estimates of +/- 10cm. Therefore, the EKF covariances are set to rely more on the GPS readings for updates. 



 

