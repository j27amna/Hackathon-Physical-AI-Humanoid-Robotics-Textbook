---
sidebar_position: 2
---

# Module 1: ROS 2 Fundamentals

## The Robotic Nervous System

Welcome to Module 1! Over the next 5 weeks, you'll master ROS 2 (Robot Operating System 2) - the middleware that connects a robot's brain (AI) to its body (motors, sensors, actuators).

## Module Overview

### Week 1-2: Introduction to Physical AI
- Foundations of Physical AI and embodied intelligence
- Transition from digital AI to robots that understand physical laws
- Overview of humanoid robotics landscape
- Sensor systems: LIDAR, cameras, IMUs, force/torque sensors

### Week 3-5: ROS 2 Core Concepts
- ROS 2 architecture and design philosophy
- Nodes, topics, services, and actions
- Building ROS 2 packages with Python (rclpy)
- Launch files and parameter management
- URDF (Unified Robot Description Format)

## Why ROS 2?

ROS 2 is the industry standard for robotics because it provides:

- **Modularity**: Break complex robots into manageable nodes
- **Real-time Performance**: Critical for control loops
- **Cross-platform**: Works on Linux, Windows, macOS
- **Language Flexibility**: Python, C++, and more
- **Massive Ecosystem**: Thousands of packages available

## Key Concepts Preview

### Nodes
Independent processes performing specific tasks (e.g., read camera data, control motor).

### Topics
Communication channels where nodes publish and subscribe to data streams using a publish-subscribe pattern.

### Services
Request-response communication for one-time operations (e.g., "What's your battery level?").

### Actions
Long-running tasks with feedback and ability to cancel (e.g., "Navigate to position X").

## Hands-On Projects

Throughout this module, you'll build:

1. Your first ROS 2 "Hello World" node
2. A publisher-subscriber temperature monitoring system
3. A service-based calculator robot
4. An action server for robot navigation
5. A complete URDF model of a humanoid robot

## Prerequisites

- Basic Python programming knowledge
- Ubuntu 22.04 LTS installed
- ROS 2 Humble or Iron distribution

## Installation
```bash
# Add ROS 2 apt repository
sudo apt update && sudo apt install curl -y
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg

# Install ROS 2 Humble
sudo apt update
sudo apt install ros-humble-desktop python3-colcon-common-extensions

# Source ROS 2
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

Let's dive into Week 1! 🤖