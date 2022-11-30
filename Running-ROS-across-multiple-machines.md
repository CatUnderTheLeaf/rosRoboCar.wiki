### Running ROS across multiple machines

[Connect](http://wiki.ros.org/ROS/Tutorials/MultipleMachines) your car and PC. Don't forget to export `ROS_IP` and `ROS_MASTER_URI`

Now a car can be launched with
```
roslaunch donkeycar donkey.launch simulation:=0
```

On PC:
```
 rosrun image_view image_view image:=//raspicam/image _image_transport:=compressed
```
