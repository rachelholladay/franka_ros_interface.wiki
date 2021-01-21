
## Adding a Controller
(Need to add explanation)

Edit following files:

franka_interface/config/robot_config.yaml
franka_interface/include/franka_interface/motion_controller_interface.h
franka_interface/launch/interface.launch
franka_interface/src/motion_controller_interface.cpp
franka_interaface/src/franka_tools/controller_manager.py

franka_ros_controllers/CMakeLists.txt
franka_ros_controllers/config/ros_controllers.yaml
franka_ros_controllers/controller_plugins.xml

And add your controller here: 
franka_ros_controllers/include/franka_ros_controllers/example_controller.h
franka_ros_controllers/src/example_controller.cpp