Code of this package was copied from [this](https://github.com/tizianofiorenzani/ros_tutorials.git) tutorial, because original was deleted(?).

To make it work `libi2c-dev` should be installed.

That tutorial was made when `libi2c-dev` was version 3. Now it is version 4 and some big changes were made. To make it work:
1. add to `i2cpwm_controller.cpp`
 ```
extern "C" {
    #include <unistd.h>
    #include <fcntl.h>
    #include <sys/ioctl.h>
    #include <linux/i2c-dev.h>
    #include <i2c/smbus.h> // additional header file
}
```
2. add `target_link_libraries(i2cpwm_board i2c)` to `CMakeLists.txt`