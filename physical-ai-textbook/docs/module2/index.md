---
sidebar_position: 5
---

# Module 2: Gazebo & Unity Simulation

## The Digital Twin

Before deploying to expensive physical robots, we simulate! This module covers **Gazebo** (physics simulation) and **Unity** (high-fidelity visualization).

## Why Simulation?

- **Safety**: Test dangerous scenarios without risk
- **Speed**: Train 100x faster than real-time
- **Cost**: No hardware damage or wear
- **Iteration**: Rapid prototyping and testing
- **Scalability**: Run thousands of parallel simulations

## Module Overview

### Week 6: Gazebo Simulation
- Gazebo installation and setup
- Physics simulation (gravity, friction, collisions)
- Sensor simulation (LIDAR, cameras, IMU)
- URDF and SDF robot descriptions
- Spawning robots in custom worlds

### Week 7: Unity Integration
- Unity for robotics visualization
- High-fidelity rendering vs physics accuracy
- Unity Robotics Hub integration
- Human-robot interaction scenarios
- Importing URDF models into Unity

## What is Gazebo?

**Gazebo** is an open-source 3D robotics simulator that provides:
- **Physics Engine**: ODE, Bullet, Simbody, DART
- **Sensor Models**: Camera, LIDAR, IMU, GPS, contact sensors
- **Plugin System**: Extend functionality with C++ plugins
- **ROS 2 Integration**: Native support via `ros_gz_bridge`

### Gazebo vs Gazebo Classic

- **Gazebo Classic** (Gazebo 11): Older, stable, widely used
- **Gazebo** (Ignition/Modern Gazebo): Next-gen, better performance

We'll use **modern Gazebo** (Gazebo Sim).

## What is Unity for Robotics?

**Unity** provides photorealistic rendering for:
- Training computer vision models
- Human-robot interaction studies
- Marketing and demonstrations
- VR/AR robotics applications

**Note**: Unity is for visualization, not physics simulation. Use Gazebo for physics!

## Key Concepts

### SDF (Simulation Description Format)

SDF is an XML format for describing:
- Worlds (environments)
- Models (robots, objects)
- Physics properties
- Lighting and rendering
```

### Sensor Simulation

Simulated sensors mimic real-world sensors:
- **Camera**: RGB images with noise
- **Depth Camera**: Distance measurements
- **LIDAR**: Point cloud generation
- **IMU**: Acceleration and angular velocity
- **Contact Sensors**: Detect collisions

### Sim-to-Real Transfer

The challenge: Robots trained in simulation may fail in reality due to:
- Simplified physics
- Perfect sensors (no noise in sim)
- Different materials and friction
- Lighting conditions

**Solutions**: Domain randomization, realistic sensor noise, system identification.

## Hands-On Projects

1. Create a custom Gazebo world with obstacles
2. Spawn a robot and control it via ROS 2
3. Simulate camera and LIDAR sensors
4. Import URDF into Unity for visualization
5. Build a pick-and-place simulation

## Prerequisites

- ROS 2 Humble installed
- Basic understanding of URDF (from Module 1)
- Ubuntu 22.04 LTS

## Installation
```bash
# Install Gazebo Sim
sudo apt install ros-humble-ros-gz

# Install Unity Hub (for Week 7)
# Download from: https://unity.com/download
```

Let's dive into Week 6!