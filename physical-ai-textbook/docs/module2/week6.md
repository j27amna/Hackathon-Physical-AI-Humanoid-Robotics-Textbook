---
sidebar_position: 6
---

# Week 6: Gazebo Simulation

## Learning Objectives

- Set up Gazebo simulation environment
- Understand physics engines and properties
- Simulate sensors (LIDAR, cameras, IMU)
- Create custom worlds and spawn robots
- Integrate Gazebo with ROS 2

## Getting Started with Gazebo

### Installation
```bash
# Install Gazebo Harmonic (latest stable)
sudo apt update
sudo apt install ros-humble-ros-gz

# Verify installation
gz sim --version

# Launch empty world
gz sim empty.sdf
```

### Gazebo Interface

- **Scene View**: 3D viewport showing the simulation
- **Entity Tree**: Hierarchical list of models in the world
- **Component Inspector**: Properties of selected entities
- **Play/Pause/Step**: Control simulation time

## Physics Simulation

### Physics Engines

Gazebo supports multiple physics engines:

| Engine | Pros | Cons |
|--------|------|------|
| **ODE** | Fast, stable | Less accurate for complex contacts |
| **Bullet** | Good for rigid bodies | Can be unstable |
| **DART** | Accurate, handles contacts well | Slower |

**Default**: ODE (Open Dynamics Engine)

### Physics Properties
```xml
<physics name="1ms" type="ode">
  <max_step_size>0.001</max_step_size>
  <real_time_factor>1.0</real_time_factor>
  <max_contacts>20</max_contacts>
  
  <ode>
    <solver>
      <type>quick</type>
      <iters>50</iters>
    </solver>
  </ode>
</physics>
```

**Key Parameters:**
- `max_step_size`: Physics update rate (1ms = 1000 Hz)
- `real_time_factor`: 1.0 = real-time, 0.5 = half speed
- `max_contacts`: Maximum collision points per body

### Material Properties
```xml
<collision name="collision">
  <geometry>
    <box size="1 1 1"/>
  </geometry>
  <surface>
    <friction>
      <ode>
        <mu>0.8</mu>      <!-- Friction coefficient -->
        <mu2>0.8</mu2>
      </ode>
    </friction>
    <bounce>
      <restitution_coefficient>0.0</restitution_coefficient>
    </bounce>
  </surface>
</collision>
```

## Creating a Custom World

### Basic World SDF
```xml
<?xml version="1.0"?>
<sdf version="1.8">
  <world name="robot_lab">
    
    <!-- Physics -->
    <physics name="1ms" type="ode">
      <max_step_size>0.001</max_step_size>
      <real_time_factor>1.0</real_time_factor>
    </physics>
    
    <!-- Lighting -->
    <light type="directional" name="sun">
      <pose>0 0 10 0 0 0</pose>
      <diffuse>0.8 0.8 0.8 1</diffuse>
      <specular>0.2 0.2 0.2 1</specular>
      <direction>-0.5 0.1 -0.9</direction>
    </light>
    
    <!-- Ground Plane -->
    <model name="ground_plane">
      <static>true</static>
      <link name="link">
        <collision name="collision">
          <geometry>
            <plane>
              <normal>0 0 1</normal>
            </plane>
          </geometry>
        </collision>
        <visual name="visual">
          <geometry>
            <plane>
              <normal>0 0 1</normal>
              <size>100 100</size>
            </plane>
          </geometry>
          <material>
            <ambient>0.8 0.8 0.8 1</ambient>
          </material>
        </visual>
      </link>
    </model>
    
    <!-- Add a box obstacle -->
    <model name="box">
      <pose>2 0 0.5 0 0 0</pose>
      <link name="box_link">
        <collision name="collision">
          <geometry>
            <box size="1 1 1"/>
          </geometry>
        </collision>
        <visual name="visual">
          <geometry>
            <box size="1 1 1"/>
          </geometry>
          <material>
            <ambient>1 0 0 1</ambient>
          </material>
        </visual>
      </link>
    </model>
    
  </world>
</sdf>
```

**Launch your world:**
```bash
gz sim robot_lab.sdf
```

## Sensor Simulation

### 1. Camera Sensor
```xml
<sensor name="camera" type="camera">
  <pose>0 0 0.1 0 0 0</pose>
  <camera>
    <horizontal_fov>1.047</horizontal_fov>
    <image>
      <width>640</width>
      <height>480</height>
    </image>
    <clip>
      <near>0.1</near>
      <far>100</far>
    </clip>
  </camera>
  <always_on>1</always_on>
  <update_rate>30</update_rate>
  <visualize>true</visualize>
</sensor>
```

### 2. LIDAR Sensor
```xml
<sensor name="lidar" type="gpu_lidar">
  <pose>0 0 0.2 0 0 0</pose>
  <lidar>
    <scan>
      <horizontal>
        <samples>640</samples>
        <resolution>1</resolution>
        <min_angle>-1.396263</min_angle>
        <max_angle>1.396263</max_angle>
      </horizontal>
      <vertical>
        <samples>16</samples>
        <resolution>1</resolution>
        <min_angle>-0.261799</min_angle>
        <max_angle>0.261799</max_angle>
      </vertical>
    </scan>
    <range>
      <min>0.1</min>
      <max>30.0</max>
      <resolution>0.01</resolution>
    </range>
  </lidar>
  <always_on>1</always_on>
  <update_rate>10</update_rate>
  <visualize>true</visualize>
</sensor>
```

### 3. IMU Sensor
```xml
<sensor name="imu" type="imu">
  <always_on>true</always_on>
  <update_rate>100</update_rate>
  <imu>
    <angular_velocity>
      <x>
        <noise type="gaussian">
          <mean>0.0</mean>
          <stddev>0.009</stddev>
        </noise>
      </x>
    </angular_velocity>
    <linear_acceleration>
      <x>
        <noise type="gaussian">
          <mean>0.0</mean>
          <stddev>0.017</stddev>
        </noise>
      </x>
    </linear_acceleration>
  </imu>
</sensor>
```

## Integrating Gazebo with ROS 2

### Launch Gazebo with ROS 2 Bridge
```python
from launch import LaunchDescription
from launch.actions import IncludeLaunchDescription
from launch_ros.actions import Node
from launch.launch_description_sources import PythonLaunchDescriptionSource
from ament_index_python.packages import get_package_share_directory
import os

def generate_launch_description():
    
    # Path to your world file
    world_file = os.path.join(
        get_package_share_directory('my_robot_package'),
        'worlds',
        'robot_lab.sdf'
    )
    
    # Launch Gazebo
    gazebo = IncludeLaunchDescription(
        PythonLaunchDescriptionSource([
            get_package_share_directory('ros_gz_sim'),
            '/launch/gz_sim.launch.py'
        ]),
        launch_arguments={'gz_args': f'-r {world_file}'}.items()
    )
    
    # Bridge Gazebo topics to ROS 2
    bridge = Node(
        package='ros_gz_bridge',
        executable='parameter_bridge',
        arguments=[
            '/camera@sensor_msgs/msg/Image@gz.msgs.Image',
            '/lidar@sensor_msgs/msg/LaserScan@gz.msgs.LaserScan',
            '/imu@sensor_msgs/msg/Imu@gz.msgs.IMU',
            '/cmd_vel@geometry_msgs/msg/Twist@gz.msgs.Twist',
        ],
        output='screen'
    )
    
    return LaunchDescription([
        gazebo,
        bridge
    ])
```

### Spawn a Robot in Gazebo
```python
from launch_ros.actions import Node

# Spawn robot from URDF
spawn_robot = Node(
    package='ros_gz_sim',
    executable='create',
    arguments=[
        '-name', 'my_robot',
        '-topic', '/robot_description',
        '-x', '0.0',
        '-y', '0.0',
        '-z', '0.5'
    ],
    output='screen'
)
```

### Control Robot from ROS 2
```python
import rclpy
from rclpy.node import Node
from geometry_msgs.msg import Twist

class RobotController(Node):
    def __init__(self):
        super().__init__('robot_controller')
        self.publisher = self.create_publisher(Twist, '/cmd_vel', 10)
        self.timer = self.create_timer(0.1, self.move_robot)
    
    def move_robot(self):
        msg = Twist()
        msg.linear.x = 0.5   # Move forward at 0.5 m/s
        msg.angular.z = 0.2  # Turn at 0.2 rad/s
        self.publisher.publish(msg)
        self.get_logger().info('Moving robot...')

def main():
    rclpy.init()
    controller = RobotController()
    rclpy.spin(controller)
    controller.destroy_node()
    rclpy.shutdown()
```

## Practical Exercises

### Exercise 1: Build an Obstacle Course

Create a Gazebo world with:
- Multiple boxes at different positions
- A ramp (inclined plane)
- A cylindrical pillar

### Exercise 2: Sensor Playground

Add a robot with:
- Front-facing camera
- 360° LIDAR
- IMU

Visualize sensor data in RViz2:
```bash
rviz2
```

### Exercise 3: Teleoperation

Create a teleop node that:
- Listens to keyboard input
- Publishes velocity commands to `/cmd_vel`
- Moves the robot in Gazebo

## Debugging Tips

### Check Available Topics
```bash
# List Gazebo topics
gz topic -l

# Echo a topic
gz topic -e -t /camera
```

### Performance Issues

If Gazebo is slow:
- Reduce sensor update rates
- Simplify collision geometries
- Lower physics update rate
- Use `real_time_factor < 1.0`

## Summary

- ✅ Gazebo simulates physics, sensors, and environments
- ✅ SDF format describes worlds and models
- ✅ Multiple physics engines available (ODE, Bullet, DART)
- ✅ Bridge Gazebo to ROS 2 for seamless integration
- ✅ Add realistic sensor noise for better sim-to-real transfer

## Next Week

In Week 7, we'll explore **Unity** for high-fidelity visualization and human-robot interaction scenarios!

## Resources

- [Gazebo Documentation](https://gazebosim.org/docs)
- [ROS 2 + Gazebo Tutorial](https://gazebosim.org/docs/latest/ros2_integration)
- [SDF Format Specification](http://sdformat.org/)