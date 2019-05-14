Intel ZR300 visual-inertial sensor.

![Intel ZR300](https://drive.google.com/uc?export=view&id=0B-0CTsFowMRVakloOEhGQkJHTU0)

Unfortunately, Intel discontinued manufacturing this sensor.

An alternative would be [Loitor Cam2pc Visual-Inertial SLAM Sensor](https://www.robotshop.com/en/loitor-cam2pc-visual-inertial-slam-sensor.html?gclid=CjwKCAjwgYPZBRBoEiwA2XeupSSwkOklBXtg1yz2Y7qdqO-8TgNIR3VsPJ4o_NPxjCCH2l9cyb-JzRoCbw0QAvD_BwE) or [Optor Visual-Inertial sensor](https://www.robotshop.com/en/optor-visual-inertial-camera.html).

You could build your own VI sensor as instructed [here](http://grauonline.de/wordpress/?page_id=1951).

![Homebrew VI sensor](https://drive.google.com/uc?export=view&id=1-bp3hpThzrgCkiH9KHaRNwvmPbILiASH)

Note that we haven't tested these sensors with our full stacks. However, it is proven that these sensors work properly with [ROVIO](https://github.com/ethz-asl/rovio) which is our main VI-odometry. It is therefore likely to work fine with our packages. We are looking forward to hearing about your experiences and would like to support in case you are trying to use another VI-sensor.
## Update!
* We have a nice tutorial page for building your own [VI-sensor](https://github.com/ethz-asl/mav_tools_public/wiki/Visual-Inertial-Sensors).
* Recently (as of May/2019), Intel released a new VI-sensor named T265 that embedded Vision Processing Unit (VPU) so that the camera is able to directly output odometry as ROS odom message! More detail about this $199 camera, please have a look here [T265](https://www.intelrealsense.com/tracking-camera-t265/?utm_source=idz_website&utm_medium=banner&utm_campaign=day-to-day&utm_content=learn-more_button&_ga=2.74390162.1238990198.1557832002-387955130.1557832002)