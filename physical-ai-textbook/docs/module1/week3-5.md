---
sidebar_position: 4
---

# Week 3-5: ROS 2 Architecture & Programming

## Learning Objectives

- Master ROS 2 nodes, topics, services, and actions
- Build ROS 2 packages with Python (rclpy)
- Understand launch files and parameter management
- Create robot descriptions using URDF

## ROS 2 Architecture

### The Computation Graph

ROS 2 uses a **graph architecture** where:
- **Nodes** are processes that perform computation
- **Topics** are named buses for message passing
- **Services** enable request-response interactions
- **Actions** handle long-running tasks with feedback
```
┌─────────┐      topic: /camera/image     ┌─────────┐
│ Camera  │─────────────────────────────>│ Vision  │
│  Node   │                               │  Node   │
└─────────┘                               └─────────┘
                                               │
                                               │ topic: /detected_objects
                                               ▼
                                          ┌─────────┐
                                          │ Control │
                                          │  Node   │
                                          └─────────┘
```

## Nodes: The Building Blocks

A **node** is a single-purpose process. Good practice: one node per sensor or actuator.

### Creating Your First Node
```python
import rclpy
from rclpy.node import Node

class MinimalNode(Node):
    def __init__(self):
        super().__init__('minimal_node')
        self.get_logger().info('Hello from ROS 2!')
        
        # Create a timer that calls a function every second
        self.timer = self.create_timer(1.0, self.timer_callback)
        self.counter = 0
    
    def timer_callback(self):
        self.counter += 1
        self.get_logger().info(f'Timer callback {self.counter}')

def main(args=None):
    rclpy.init(args=args)
    node = MinimalNode()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

**Run it:**
```bash
python3 minimal_node.py
```

## Topics: Publish-Subscribe Pattern

Topics enable **many-to-many** communication. Any node can publish or subscribe to a topic.

### Publisher Example
```python
from rclpy.node import Node
from std_msgs.msg import String

class PublisherNode(Node):
    def __init__(self):
        super().__init__('publisher_node')
        self.publisher = self.create_publisher(String, 'chatter', 10)
        self.timer = self.create_timer(0.5, self.publish_message)
        self.counter = 0
    
    def publish_message(self):
        msg = String()
        msg.data = f'Hello ROS 2: {self.counter}'
        self.publisher.publish(msg)
        self.get_logger().info(f'Publishing: "{msg.data}"')
        self.counter += 1
```

### Subscriber Example
```python
from rclpy.node import Node
from std_msgs.msg import String

class SubscriberNode(Node):
    def __init__(self):
        super().__init__('subscriber_node')
        self.subscription = self.create_subscription(
            String,
            'chatter',
            self.listener_callback,
            10
        )
    
    def listener_callback(self, msg):
        self.get_logger().info(f'I heard: "{msg.data}"')
```

### Real-World Example: Robot Odometry
```python
from rclpy.node import Node
from nav_msgs.msg import Odometry

class OdometryReader(Node):
    def __init__(self):
        super().__init__('odom_reader')
        self.subscription = self.create_subscription(
            Odometry,
            '/odom',
            self.odom_callback,
            10
        )
    
    def odom_callback(self, msg):
        x = msg.pose.pose.position.x
        y = msg.pose.pose.position.y
        self.get_logger().info(f'Robot position: ({x:.2f}, {y:.2f})')
```

## Services: Request-Response

Services are **synchronous** - the client waits for a response.

### Service Server Example
```python
from rclpy.node import Node
from example_interfaces.srv import AddTwoInts

class AddService(Node):
    def __init__(self):
        super().__init__('add_service')
        self.srv = self.create_service(
            AddTwoInts,
            'add_two_ints',
            self.add_callback
        )
    
    def add_callback(self, request, response):
        response.sum = request.a + request.b
        self.get_logger().info(f'{request.a} + {request.b} = {response.sum}')
        return response
```

### Service Client Example
```python
from rclpy.node import Node
from example_interfaces.srv import AddTwoInts

class AddClient(Node):
    def __init__(self):
        super().__init__('add_client')
        self.client = self.create_client(AddTwoInts, 'add_two_ints')
        
        while not self.client.wait_for_service(timeout_sec=1.0):
            self.get_logger().info('Waiting for service...')
        
        self.send_request(5, 7)
    
    def send_request(self, a, b):
        request = AddTwoInts.Request()
        request.a = a
        request.b = b
        future = self.client.call_async(request)
        future.add_done_callback(self.response_callback)
    
    def response_callback(self, future):
        result = future.result()
        self.get_logger().info(f'Result: {result.sum}')
```

## Actions: Long-Running Tasks

Actions are for **asynchronous** tasks that take time and provide feedback.

**Use cases:**
- Navigate to a goal position
- Pick and place objects
- Execute a motion plan

### Action Server Example
```python
import time
from rclpy.node import Node
from rclpy.action import ActionServer
from example_interfaces.action import Fibonacci

class FibonacciActionServer(Node):
    def __init__(self):
        super().__init__('fibonacci_action_server')
        self._action_server = ActionServer(
            self,
            Fibonacci,
            'fibonacci',
            self.execute_callback
        )
    
    def execute_callback(self, goal_handle):
        self.get_logger().info('Executing goal...')
        
        feedback_msg = Fibonacci.Feedback()
        feedback_msg.sequence = [0, 1]
        
        for i in range(1, goal_handle.request.order):
            feedback_msg.sequence.append(
                feedback_msg.sequence[i] + feedback_msg.sequence[i-1]
            )
            self.get_logger().info(f'Feedback: {feedback_msg.sequence}')
            goal_handle.publish_feedback(feedback_msg)
            time.sleep(1)
        
        goal_handle.succeed()
        result = Fibonacci.Result()
        result.sequence = feedback_msg.sequence
        return result
```

## Building a ROS 2 Package

### Package Structure
```
my_robot_package/
├── package.xml          # Package metadata
├── setup.py             # Python setup
├── my_robot_package/
│   ├── __init__.py
│   ├── my_node.py       # Your node code
│   └── my_library.py    # Helper functions
├── launch/
│   └── my_launch.py     # Launch files
└── config/
    └── params.yaml      # Parameters
```

### Create a Package
```bash
# Navigate to your workspace src directory
cd ~/ros2_ws/src

# Create package
ros2 pkg create my_robot_package --build-type ament_python --dependencies rclpy std_msgs

# Build the workspace
cd ~/ros2_ws
colcon build

# Source the workspace
source install/setup.bash
```

## Launch Files

Launch files start multiple nodes with configurations.
```python
from launch import LaunchDescription
from launch_ros.actions import Node

def generate_launch_description():
    return LaunchDescription([
        Node(
            package='my_robot_package',
            executable='publisher_node',
            name='publisher',
            parameters=[{'frequency': 10.0}]
        ),
        Node(
            package='my_robot_package',
            executable='subscriber_node',
            name='subscriber'
        ),
    ])
```

**Run launch file:**
```bash
ros2 launch my_robot_package my_launch.py
```

## Parameters

Parameters configure nodes at runtime without code changes.
```python
class ParameterNode(Node):
    def __init__(self):
        super().__init__('parameter_node')
        
        # Declare parameters with defaults
        self.declare_parameter('robot_name', 'my_robot')
        self.declare_parameter('max_speed', 1.0)
        
        # Get parameter values
        robot_name = self.get_parameter('robot_name').value
        max_speed = self.get_parameter('max_speed').value
        
        self.get_logger().info(f'Robot: {robot_name}, Max speed: {max_speed}')
```

**Set parameters:**
```bash
ros2 run my_package parameter_node --ros-args -p robot_name:=Atlas -p max_speed:=2.5
```

## URDF: Robot Description Format

**URDF** (Unified Robot Description Format) describes robot geometry, kinematics, and dynamics.

### Simple Robot Arm URDF
```xml
<?xml version="1.0"?>
<robot name="simple_arm">
  
  <!-- Base Link -->
  <link name="base_link">
    <visual>
      <geometry>
        <box size="0.1 0.1 0.05"/>
      </geometry>
      <material name="blue">
        <color rgba="0 0 1 1"/>
      </material>
    </visual>
  </link>
  
  <!-- Arm Link -->
  <link name="arm_link">
    <visual>
      <geometry>
        <cylinder length="0.5" radius="0.02"/>
      </geometry>
      <material name="red">
        <color rgba="1 0 0 1"/>
      </material>
    </visual>
  </link>
  
  <!-- Joint connecting base to arm -->
  <joint name="base_to_arm" type="revolute">
    <parent link="base_link"/>
    <child link="arm_link"/>
    <origin xyz="0 0 0.05" rpy="0 0 0"/>
    <axis xyz="0 0 1"/>
    <limit lower="-3.14" upper="3.14" effort="10" velocity="1"/>
  </joint>
  
</robot>
```

### Visualize URDF
```bash
# Install URDF tools
sudo apt install ros-humble-urdf-tutorial

# Visualize
ros2 launch urdf_tutorial display.launch.py model:=simple_arm.urdf
```

## Practical Projects

### Project 1: Temperature Monitor

Create a publisher that simulates temperature readings and a subscriber that alerts if temperature exceeds threshold.

### Project 2: Robot Service Calculator

Create a service that performs robotics calculations (e.g., convert degrees to radians, calculate joint torque).

### Project 3: Navigation Action

Create an action server that simulates robot navigation with feedback (percentage complete).

### Project 4: Humanoid URDF

Model a simple humanoid with:
- Torso
- Two arms (shoulder, elbow joints)
- Two legs (hip, knee joints)
- Head (neck joint)

## Summary

Week 3-5 covered the core of ROS 2:

- ✅ **Nodes**: Independent processes
- ✅ **Topics**: Many-to-many communication
- ✅ **Services**: Request-response pattern
- ✅ **Actions**: Long-running tasks with feedback
- ✅ **Packages**: Organizing ROS 2 code
- ✅ **Launch Files**: Starting multiple nodes
- ✅ **Parameters**: Runtime configuration
- ✅ **URDF**: Robot description format

## Next Module

In Module 2, we'll simulate these robots in **Gazebo** and **Unity**, creating digital twins where we can test behaviors safely before deploying to real hardware!

## Resources

- [ROS 2 Tutorials](https://docs.ros.org/en/humble/Tutorials.html)
- [rclpy API Documentation](https://docs.ros2.org/latest/api/rclpy/)
- [URDF Tutorials](http://wiki.ros.org/urdf/Tutorials)