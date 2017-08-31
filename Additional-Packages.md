This page describes to install additional packages for use with the DJI ROS SDK framework.

### ROVIO

The [ROVIO installation wiki](https://github.com/ethz-asl/rovio) provides detailed instructions on how to set-up our visual-inertial odometry framework. For reference, we provide the commends used for cloning and building:

```
$cd ~/indigo_catkin_ws/src
$git clone --recursive https://github.com/ethz-asl/rovio -b fix/MalfunctioningPoseUpdate
$cd rovio
$git reset --hard 230ae42c89014c911b88d0510b7334db2ee7ad65
$catkin build rovio --cmake-args -DCMAKE_BUILD_TYPE=Release
```

To verify that ROVIO is running properly, you can run the command below in a separate terminal:
```
$roslaunch realsense_ros/launch/realsense_rovio_test.launch
```

The rviz visualization tool shows the estimated state as shown:

<p align="center"><img src="http://i.imgur.com/yWp9XCL.png" width="800" /></p>

Calibration instructions for ROVIO can be found on this [page](https://github.com/ethz-asl/mav_dji_ros_interface/wiki/Sensor-Calibration).

### node_manager (recommended)

The [node manager](http://wiki.ros.org/node_manager_fkie) package provides easy tools for monitoring topics and running nodes. It can be installed directly:

```
$sudo apt-get install ros-indigo-multimaster-fkie ros-indigo-multimaster-msgs-fkie
$node_manager
```

The following interface should appear:

<p align="center"><img src="http://i.imgur.com/L9Lgfq9.png" width="800" /></p>

More information can be found in the package [documentation](http://fkie.github.io/multimaster_fkie/node_manager.html).