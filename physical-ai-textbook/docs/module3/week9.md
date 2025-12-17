---
sidebar_position: 10
---

# Week 9: Isaac ROS & AI Perception

## Learning Objectives

- Install Isaac ROS on Jetson and x86 platforms
- Deploy GPU-accelerated Visual SLAM (cuVSLAM)
- Implement DNN-based object detection
- Use stereo depth processing
- Build a complete perception pipeline

## What is Isaac ROS?

**Isaac ROS** is a collection of hardware-accelerated ROS 2 packages that leverage NVIDIA GPUs for:

- **10-20x faster** perception than CPU implementations
- **Real-time performance** on edge devices (Jetson)
- **Pre-trained AI models** ready to deploy
- **TensorRT optimization** for maximum inference speed

## Isaac ROS Packages

| Package | Function | Speedup |
|---------|----------|---------|
| **isaac_ros_visual_slam** | VSLAM localization | 10x |
| **isaac_ros_dnn_inference** | TensorRT inference | 15x |
| **isaac_ros_image_proc** | Image processing | 5x |
| **isaac_ros_stereo_image_proc** | Stereo depth | 8x |
| **isaac_ros_object_detection** | DOPE, CenterPose | 12x |
| **isaac_ros_apriltag** | Fiducial detection | 7x |

## Installation

### Prerequisites

**For Jetson:**
- Jetson Orin Nano/NX/AGX
- JetPack 5.1+ (includes CUDA, cuDNN)
- 32GB+ microSD card

**For x86:**
- Ubuntu 22.04
- NVIDIA GPU (RTX 2060+)
- CUDA 11.8+
- Docker installed

### Install Isaac ROS (Docker Method)
```bash
# Clone Isaac ROS Common
cd ~/workspaces
git clone https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_common.git

# Clone packages you need
git clone https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_visual_slam.git
git clone https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_dnn_inference.git

# Build Docker container
cd isaac_ros_common
./scripts/run_dev.sh

# Inside container, build workspace
cd /workspaces/isaac_ros-dev
colcon build --symlink-install
source install/setup.bash
```

### Install on Jetson (Native)
```bash
# Install ROS 2 Humble
sudo apt install ros-humble-desktop

# Install Isaac ROS apt packages
sudo apt install ros-humble-isaac-ros-visual-slam
sudo apt install ros-humble-isaac-ros-dnn-inference

# Source workspace
source /opt/ros/humble/setup.bash
```

## Visual SLAM with cuVSLAM

**Visual SLAM** (Simultaneous Localization and Mapping) allows robots to:
- Build a map of unknown environments
- Localize themselves within that map
- Navigate without GPS or pre-made maps

### cuVSLAM Features

- **Stereo or RGB-D input**: Works with RealSense, ZED cameras
- **GPU-accelerated**: Runs on Jetson at 30 FPS
- **Loop closure**: Corrects drift over time
- **ROS 2 native**: Publishes odometry and TF transforms

### Launch cuVSLAM
```bash
# With RealSense camera
ros2 launch isaac_ros_visual_slam isaac_ros_visual_slam_realsense.launch.py

# With custom stereo camera
ros2 launch isaac_ros_visual_slam isaac_ros_visual_slam.launch.py \
    left_image_topic:=/camera/left/image_raw \
    right_image_topic:=/camera/right/image_raw \
    left_camera_info_topic:=/camera/left/camera_info \
    right_camera_info_topic:=/camera/right/camera_info
```

### Visualize in RViz
```bash
# Launch RViz with Isaac ROS config
rviz2 -d $(ros2 pkg prefix isaac_ros_visual_slam)/share/isaac_ros_visual_slam/rviz/default.rviz
```

You'll see:
- Camera pose (green axis)
- Map points (white dots)
- Trajectory (red line)

### Python Interface
```python
import rclpy
from rclpy.node import Node
from nav_msgs.msg import Odometry

class SLAMListener(Node):
    def __init__(self):
        super().__init__('slam_listener')
        self.subscription = self.create_subscription(
            Odometry,
            '/visual_slam/tracking/odometry',
            self.odom_callback,
            10
        )
    
    def odom_callback(self, msg):
        pos = msg.pose.pose.position
        self.get_logger().info(f'Robot at: ({pos.x:.2f}, {pos.y:.2f}, {pos.z:.2f})')

def main():
    rclpy.init()
    node = SLAMListener()
    rclpy.spin(node)
```

## Object Detection with DOPE

**DOPE** (Deep Object Pose Estimation) detects 3D pose of objects from RGB images.

### Supported Objects

Pre-trained models for:
- Soup cans
- Cereal boxes
- Mustard bottles
- Power drills
- Custom objects (with training)

### Launch DOPE
```bash
# Download pre-trained model
mkdir -p ~/workspaces/isaac_ros-dev/models
cd ~/workspaces/isaac_ros-dev/models
wget https://nvidia.box.com/shared/static/....pth  # DOPE weights

# Launch DOPE node
ros2 launch isaac_ros_dope isaac_ros_dope.launch.py \
    model_file_path:=/workspaces/isaac_ros-dev/models/soup_60.pth \
    object_name:=soup
```

### Subscribe to Detections
```python
from rclpy.node import Node
from vision_msgs.msg import Detection3DArray

class ObjectDetector(Node):
    def __init__(self):
        super().__init__('object_detector')
        self.subscription = self.create_subscription(
            Detection3DArray,
            '/dope/detections',
            self.detection_callback,
            10
        )
    
    def detection_callback(self, msg):
        for detection in msg.detections:
            obj_id = detection.results[0].id
            pose = detection.results[0].pose.pose
            pos = pose.position
            
            self.get_logger().info(
                f'Detected {obj_id} at: '
                f'({pos.x:.2f}, {pos.y:.2f}, {pos.z:.2f})'
            )
```

## Stereo Depth Processing

Process stereo camera pairs to generate depth maps.

### Launch Stereo Pipeline
```bash
ros2 launch isaac_ros_stereo_image_proc isaac_ros_stereo_image_pipeline.launch.py \
    left_image_topic:=/camera/left/image_raw \
    right_image_topic:=/camera/right/image_raw
```

### Outputs

- `/disparity`: Disparity map
- `/points2`: Point cloud (sensor_msgs/PointCloud2)
- `/depth`: Depth image

### Visualize Point Cloud
```bash
# In RViz, add PointCloud2 display
# Set topic to /points2
rviz2
```

## DNN Inference with TensorRT

Run any TensorRT model in ROS 2.

### Convert ONNX to TensorRT
```bash
# Install TensorRT
sudo apt install tensorrt

# Convert model
/usr/src/tensorrt/bin/trtexec \
    --onnx=yolov8n.onnx \
    --saveEngine=yolov8n.trt \
    --fp16  # Use FP16 for speed
```

### Launch Inference Node
```python
from isaac_ros_tensor_rt import TensorRTInference

# Create inference node
inference = TensorRTInference(
    model_file_path='/path/to/model.trt',
    input_tensor_names=['images'],
    output_tensor_names=['output0'],
    input_binding_names=['images'],
    output_binding_names=['output0']
)
```

## Complete Perception Pipeline

### System Architecture
```
Camera → Image Rectification → VSLAM (Localization)
                              ↓
                         Object Detection (DOPE)
                              ↓
                         Grasp Planning
                              ↓
                         Motion Control
```

### Launch File for Complete Pipeline
```python
from launch import LaunchDescription
from launch_ros.actions import Node

def generate_launch_description():
    return LaunchDescription([
        
        # Camera driver
        Node(
            package='realsense2_camera',
            executable='realsense2_camera_node',
            parameters=[{
                'depth_module.profile': '640x480x30',
                'enable_depth': True,
                'enable_color': True,
                'align_depth.enable': True
            }]
        ),
        
        # Visual SLAM
        Node(
            package='isaac_ros_visual_slam',
            executable='visual_slam_node',
            parameters=[{
                'denoise_input_images': True,
                'rectified_images': True,
                'enable_observations_view': True,
                'enable_slam_visualization': True
            }],
            remappings=[
                ('/stereo_camera/left/image', '/camera/infra1/image_rect_raw'),
                ('/stereo_camera/right/image', '/camera/infra2/image_rect_raw')
            ]
        ),
        
        # Object detection
        Node(
            package='isaac_ros_dope',
            executable='dope_decoder_node',
            parameters=[{
                'object_name': 'soup_can',
                'model_file_path': '/models/soup_60.pth'
            }],
            remappings=[
                ('/image', '/camera/color/image_raw')
            ]
        ),
        
        # RViz visualization
        Node(
            package='rviz2',
            executable='rviz2',
            arguments=['-d', '/config/perception.rviz']
        )
    ])
```

## Performance Optimization

### Check GPU Usage
```bash
# Monitor Jetson resources
tegrastats

# Monitor GPU usage (x86)
nvidia-smi -l 1
```

### Tune Performance
```python
# Set DNN precision
parameters=[{
    'model_precision': 'FP16',  # Options: FP32, FP16, INT8
    'dla_core': 0  # Use Deep Learning Accelerator (Jetson only)
}]

# Adjust image resolution
parameters=[{
    'image_width': 640,  # Lower = faster
    'image_height': 480
}]

# Control publish rates
parameters=[{
    'publish_rate': 10.0  # Hz
}]
```

## Practical Projects

### Project 1: Visual Odometry

Build a system that:
1. Captures stereo images from RealSense
2. Runs cuVSLAM for localization
3. Logs robot trajectory
4. Visualizes path in RViz

### Project 2: Object Manipulation

Create a pipeline that:
1. Detects objects using DOPE
2. Estimates 6D pose
3. Plans grasp approach
4. Commands robot arm to pick object

### Project 3: Warehouse Navigation

Combine VSLAM + Nav2:
1. Build map of warehouse with SLAM
2. Save map to file
3. Load map for autonomous navigation
4. Detect and avoid obstacles

## Troubleshooting

### Camera Not Detected
```bash
# Check if camera is connected
lsusb

# Verify RealSense
rs-enumerate-devices

# Test camera
ros2 run realsense2_camera realsense2_camera_node
```

### Low FPS / High Latency

- Reduce image resolution
- Lower publish rates
- Use FP16 instead of FP32
- Enable Jetson power mode: `sudo nvpmodel -m 0`

### VSLAM Tracking Lost

- Ensure good lighting
- Move camera slowly
- Add visual features to environment
- Enable IMU fusion if available

## Summary

- ✅ Isaac ROS accelerates perception with GPU power
- ✅ cuVSLAM provides real-time localization and mapping
- ✅ DOPE detects 6D object poses for manipulation
- ✅ TensorRT optimizes any DNN for edge deployment
- ✅ Complete pipelines run at 30+ FPS on Jetson

## Next Week

In Week 10, we'll train robots using **reinforcement learning** in Isaac Gym and deploy to real hardware with sim-to-real transfer!

## Resources

- [Isaac ROS Documentation](https://nvidia-isaac-ros.github.io/)
- [cuVSLAM Paper](https://arxiv.org/abs/2209.09999)
- [DOPE Paper](https://arxiv.org/abs/1809.10790)
- [TensorRT Developer Guide](https://docs.nvidia.com/deeplearning/tensorrt/)