### Make bagfiles

1. If not already, setup [ROS across machines](https://github.com/CatUnderTheLeaf/rosRoboCar/wiki/Running-ROS-across-multiple-machines)

2. Launch donkeycar on the car
"""
roslaunch donkeycar donkey.launch simulation:=0
"""

3. On PC go to the folder `robocar_ws/src/path_from_image/bagfiles/` and record `image` topic
"""
rosbag record -O subset /raspicam/image/compressed
"""