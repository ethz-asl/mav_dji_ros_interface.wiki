## Hardware
* DJI Matrice 100
    * Firmware version:V1.3.1.00 (Release date: 2016.04.13)

PLEASE MAKE SURE THIS VIA DJI ASSISTANT2. Otherwise, our package won't work.

![M100 firmware version](https://drive.google.com/uc?export=view&id=0B-0CTsFowMRVMEtRcGx3Ri0xU1k)



* Intel NUC 5i7RYH (i7-5557U, 3.1GHz, 16GB RAM, SSD)

* Intel Realsense ZR300
    * Firmware version:Intel RealSense ZR300 (DS4.1) Rev11 G sensor camera 
[DS4.1 Firmware 4.1 2.0.71.28, Adapter Board Firmware (CX3) 1.29, Motion Module Firmware 1.25.0.0](MM# 951805). 
More information is available at https://click.intel.com/intelr-realsensetm-development-kit-featuring-the-zr300.html

Source from [here](https://github.com/IntelRealSense/realsense_samples_ros/releases)

## Software
* Ubuntu 14.04
* ROS Indigo
It is recommended to clone the exact same version of software packages that we used for all experiments for the first time (for verification reasons).
The following is an example of cloning the same commit version given $REPO_RUL, $BRANCH_NAME, and $SHA.

```shell
    $git clone $REPO_URL -b $BRANCH_NAME
    $git reset --hard $SHA
```
* Librealsense
    * git repo: https://github.com/IntelRealSense/librealsense
    * branch: **TODO(Inkyu)**
    * SHA: **TODO(Inkyu)**

* Robust Visual Inertial Odometry 
    * git repo: https://github.com/ethz-asl/rovio
    * branch: fix/MalfunctioningPoseUpdate
    * SHA: 230ae42c89014c911b88d0510b7334db2ee7ad65


* Multi Sensor Fusion 
    * git repo: https://github.com/ethz-asl/ethzasl_msf
    * branch: master
    * SHA: 44ef3efe6de6dd5cb9866cabdef9769bbcc00d77

* MAV DJI ROS interface
    * git repo: https://github.com/ethz-asl/mav_dji_ros_interface
    * branch: fix/serial_bug
    * SHA: b2bf7a2453f666a1c4ecd7fc68418f29f6b60030

* MAV Trajectory generation
    * git repo: https://github.com/ethz-asl/mav_trajectory_generation
    * branch: master
    * SHA: cc59cf81c0f9e94a386f7b925ccc69a41e3a8e8b

* MAV Control RW (Rotary Wing)
    * git repo: https://github.com/ethz-asl/mav_control_rw
    * branch: master
    * SHA: 2c4a0547f760dfb806d0b607d1ef088d31f5340f

* Realsense ROS (Private)
    * git repo: https://github.com/ethz-asl/realsense_ros
    * branch: feature/buffer_images_with_imu
    * SHA: 4dd9950163d6e75149fe593fc8bde9b3cd124638

* MAV Tools (Private)
    * git repo: https://github.com/ethz-asl/mav_tools
    * branch: feature/raven
    * SHA: eee6a656492ee31c177a473caa0e972e410498b3

Note that there are a few private repos (Realsense ROS and MAV Tools) and we are now working on this to release only necessary portions of these private repos. Please stay tuned.
