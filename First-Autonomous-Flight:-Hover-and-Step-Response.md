For your first autonomous flight, please follow the procedures exactly as described below.

1. ssh to your on-board NUC computer and run the launch file:

``
$roslaunch dji_interface raven_indoor_rovio_nMPC_trj_realsense.launch
``

2. Initialize MSF by firing command
```
rosservice call /yourMavName/pose_sensor_rovio/pose_sensor/initialize_msf_scale 1.0
```


> **Checkpoint**: The ``world`` and ``state`` tfs from ``rviz`` should be aligned (x-axis pointing forward, y-axis pointing left). This could not be the case due to several reasons, such as inaccurate calibration. If only the yaw (heading) angle is offset, try to change it using the python script ``~/indigo_catkin_ws/src/rovio/src/init_rovio_enu.py``.

2. Check the gear switch is down (serial-off, see the picture below).
<p align="center"><img src="http://drive.google.com/uc?export=view&id=0B-0CTsFowMRVMnR5Vk5YSVNmc0E" width="300" /></p>

3. Switch to 'F' mode.

4. Turn on the motor

5. Push the gear switch up (serial-on, see the picture below).
<p align="center"><img src="http://drive.google.com/uc?export=view&id=0B-0CTsFowMRVNnY4YlFqRFVfQnM" width="300" /></p>

6. Now all modules are up and running in position control mode (i.e., you send position commands via the transmitter not attitude commands). Slowly increase desired z position.

7. Send a goal pose message using ``rqt`` (``rqt`` can be opened by just typing ``rqt`` in a terminal). The figure below shows how to add a message publisher and the command mode. For the first test, please set x=0, y=0, z=1 for position and x=0, y=0, z=0, w=1 for orientation.

<p align="center"><img src="http://i.imgur.com/4xN0FgG.png" width="1000" /></p>

(Note: To see the image above in higher resolution, right click and select 'View Image'.)

You can change the goal pose, but **make sure that the surroundings are free and safe**. Your MAV should now be flying at 1m height.

These videos provide demonstrations:

#### Hovering
<p align="center"><a href="https://www.youtube.com/watch?v=J1dylSGhj4M&feature=youtu.be
" target="_blank"><img src="http://i.imgur.com/IiE1jIv.png" 
alt="Demonstration video" width="600" border="10"/></a></p>

#### Step response
<p align="center"><a href="https://www.youtube.com/watch?v=00MRpd3VIMc&feature=youtu.be
" target="_blank"><img src="http://i.imgur.com/gMF2ruQ.jpg" 
alt="Demonstration video" width="600" border="10"/></a></p>

⇒ Having completed the step response tutorial, you can now move on to [following waypoints](https://github.com/ethz-asl/mav_dji_ros_interface/wiki/Waypoint-Following).