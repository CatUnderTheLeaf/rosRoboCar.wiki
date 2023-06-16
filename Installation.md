### Installation on PC

[ROS1 Noetic](http://wiki.ros.org/noetic/Installation) should be installed.

> Windows users read first [Instruction for Windows users](https://github.com/CatUnderTheLeaf/rosRoboCar/wiki/Instruction-for-Windows-users) and then continue

```
# Download this repository
git clone --recurse-submodules https://github.com/CatUnderTheLeaf/rosRoboCar.git

source /opt/ros/noetic/setup.bash
cd /path/to/robocar_ws

# Install dependencies
rosdep update
rosdep install --from-paths src --ignore-src --rosdistro noetic

# Building packages
# Add CATKIN_IGNORE to robot_only packages, e.g. raspicam_node
catkin_make -DPYTHON_EXECUTABLE=/usr/bin/python3

# Source this workspace
source devel/setup.bash

```

### Installation on a car

1. A DonkeyCar has RaspberryPi, so first make it [work](https://docs.donkeycar.com/guide/robot_sbc/setup_raspberry_pi/). If there are problems check [resolve connectivity problems](https://github.com/CatUnderTheLeaf/rosRoboCar/wiki/Connectivity-problem)
2. Install ROS1 Noetic from [sources](http://wiki.ros.org/noetic/Installation/Source). In the `catkin_make_isolated` step add `-j2` flag, so it will not stuck.
3. Install libs for [i2cpwm_board node](https://github.com/CatUnderTheLeaf/rosRoboCar/wiki/i2cpwm_board)
4. Download this repository.
5. Unfortunately dependencies can not be resolved, as there are no binary packages. So download in `~/ros_catkin_ws/src` following repositories: [image_transport](https://github.com/ros-perception/image_transport_plugins.git), replace [image_common](https://github.com/ros-perception/image_common.git), [image_pipeline](https://github.com/ros-perception/image_pipeline.git), replace [vision_opencv](https://github.com/ros-perception/vision_opencv.git).
6. Install `compressed_image_transport`, `image_transport_plugins`, `camera_calibration_parsers`, `camera_info_manager`, `image_geometry`, `image_proc` with a command
```
./src/catkin/bin/catkin_make_isolated -j2 --install -DCMAKE_BUILD_TYPE=Release -DPYTHON_EXECUTABLE=/usr/bin/python3 --install-space /opt/ros/noetic --pkg YOUR_PACKAGE_NAME
```