### Camera calibration

1. Print a [checkboard](http://wiki.ros.org/camera_calibration/Tutorials/MonocularCalibration?action=AttachFile&do=view&target=check-108.pdf).

2. Make 10-15 camera images in different angles, distance from camera and position in the image.

3. Run a simple [code](https://github.com/CatUnderTheLeaf/rosRoboCar/blob/main/additional_files/calibrate.py).

![checkboards](https://github.com/CatUnderTheLeaf/rosRoboCar/blob/main/additional_files/checkboards.png)

4. Camera matrix, projection matrix and distortion coefficients should be printed in terminal.

5. Now the image can be undistorted.

![Undistorted_image](https://github.com/CatUnderTheLeaf/rosRoboCar/blob/main/additional_files/Undistorted_image.png)