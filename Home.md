Welcome to the `ethz-asl/mav_dji_ros_interface` Wiki!

This repository contains a modified version of [DJI Onboard ROS SDK](https://github.com/dji-sdk/Onboard-SDK-ROS) (3.2) designed to give greater control over the DJI development platforms. We hope our framework helps you and please remember to [cite us](https://github.com/ethz-asl/mav_dji_ros_interface/wiki/Introduction#publications) in your work!

***

### Brief description

This repository presents a complete visual-inertial (VI-) odometry-aided MAV platform that makes use of off-the-shelf elements such as the device itself, a computer, and VI-sensor. In addition, complete documentation is provided which records every step taken to build the MAV. The fundamental idea underlying this project is to contribute to the robotics community by releasing the knowledge and skills that we have learned while running this project. Therefore, this project is completely open-source; including software packages, 3D models, and all parts.

Using our tools, researchers can perform their own system identification without a motion capture system. This is important to achieve decent control performance in case some property of the system has changed (e.g., the center of mass or the moment of inertia). An example dataset and code are provided as guidance on how to do this experiment. The identified dynamics model is utilized within a nonlinear MPC framework and pose-tracking errors prove that the estimated models are accurate. 

Moreover, this package provides a camera and multi-IMU calibration (intrinsic and extrinsic) example using a commercial VI-sensor and MAV. Visual-odometry estimates making use of the calibration validate that our calibration is precise and correct.

We wish to hear your feedback in order to improve this project and fix some possible bugs. Please let us know about your developments! - from the [Flourish](flourish-project.eu/) and MAV team at ETH ASL.

Use the sidebar on the right to navigate through the Wiki.
![](https://s21.postimg.org/j0yoo6v07/m_crop.png)

***
### Publications
If our work helps your works in an academic/research context, please cite the following publication(s):
* I. Sa, M. Kamel, R. Khanna, M. Popovic, J. Nieto and R. Siegwart, **"Dynamic System Identification, and Control for a cost-effective open-source VTOL MAV"**, 2017, Field of Service Robotics. ([PDF](https://arxiv.org/abs/1701.08623))

```bibtex
@inproceedings{sa2018dynamic,
  title={Dynamic System Identification, and Control for a cost-effective and open-source Multi-rotor MAV},
  author={Sa, Inkyu and Kamel, Mina and Khanna, Raghav and Popovi{\'c}, Marija and Nieto, Juan and Siegwart, Roland},
  booktitle={Field and Service Robotics},
  pages={605--620},
  year={2018},
  organization={Springer}
}
```

* I. Sa, M. Kamel, M. Burri, M. Bloesch, R. Khanna, M. Popovic, J. Nieto, and R. Siegwart, **"Build your own visual-inertial odometry aided cost-effective and open-source autonomous drone"**, 2017, IEEE Robotics & Automation Magazine. ([PDF](https://arxiv.org/abs/1708.06652))
```bibtex
@ARTICLE{8233182, 
author={I. Sa and M. Kamel and M. Burri and M. Bloesch and R. Khanna and M. Popovic and J. Nieto and R. Siegwart}, 
journal={IEEE Robotics Automation Magazine}, 
title={Build Your Own Visual-Inertial Drone: A Cost-Effective and Open-Source Autonomous Drone}, 
year={2017}, 
volume={PP}, 
number={99}, 
pages={1-1}, 
keywords={Aerodynamics;Calibration;Cameras;Documentation;Robot sensing systems;Vehicle dynamics}, 
doi={10.1109/MRA.2017.2771326}, 
ISSN={1070-9932}, 
month={},}
```