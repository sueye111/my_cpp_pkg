## How to Run

Build the package:

    cd ~/ros2_ws
    colcon build --packages-select my_cpp_pkg
    source install/setup.bash

Run the node:

    ros2 run my_cpp_pkg cpp_node
