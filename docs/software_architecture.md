# Software Architecture

## ROS 2 Package Overview

```
ros2_ws/src/
+-- atr_bringup/        # Launch files and configuration
+-- atr_navigation/     # Path planning and Nav2 integration
+-- atr_control/        # Motor and actuator control
+-- atr_sensors/        # Sensor driver nodes
```

---

## Node Graph

| Node | Package | Publishes | Subscribes |
|------|---------|-----------|-----------|
| lidar_node | atr_sensors | /scan | - |
| gps_node | atr_sensors | /gps/fix | - |
| imu_node | atr_sensors | /imu/data | - |
| odom_node | atr_control | /odom | - |
| obstacle_node | atr_navigation | /cmd_vel | /scan |
| nav_node | atr_navigation | /cmd_vel | /gps/fix, /odom |
| control_node | atr_control | - | /cmd_vel |

---

## Launch File

```python
from launch import LaunchDescription
from launch_ros.actions import Node

def generate_launch_description():
    return LaunchDescription([
        Node(package='rplidar_ros', executable='rplidar_composition',
             parameters=[{'serial_port': '/dev/ttyUSB0'}]),
        Node(package='atr_sensors', executable='gps_node'),
        Node(package='atr_sensors', executable='imu_node'),
        Node(package='atr_navigation', executable='obstacle_node'),
        Node(package='atr_control', executable='control_node'),
    ])
```
