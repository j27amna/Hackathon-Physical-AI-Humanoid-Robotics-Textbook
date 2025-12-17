---
sidebar_position: 9
---

# Week 8: NVIDIA Isaac Sim

## Learning Objectives

- Install and configure Isaac Sim
- Understand USD (Universal Scene Description)
- Create photorealistic environments
- Simulate sensors with high fidelity
- Generate synthetic data for AI training

## What is Isaac Sim?

**Isaac Sim** is NVIDIA's robotics simulator built on Omniverse. It leverages:

- **RTX Ray Tracing**: Photorealistic rendering
- **PhysX 5**: Accurate physics simulation
- **USD Format**: Industry-standard 3D scene description
- **Replicator**: Synthetic data generation engine

## Installation

### Step 1: Install Omniverse Launcher
```bash
# Download from NVIDIA
wget https://install.launcher.omniverse.nvidia.com/installers/omniverse-launcher-linux.AppImage

# Make executable
chmod +x omniverse-launcher-linux.AppImage

# Run
./omniverse-launcher-linux.AppImage
```

### Step 2: Install Isaac Sim

1. Open Omniverse Launcher
2. Go to **Exchange** tab
3. Search "Isaac Sim"
4. Click **Install** (Latest: 2023.1.1)
5. Wait for download (~10GB)

### Step 3: Launch Isaac Sim

From Omniverse Launcher:
- Go to **Library** → **Isaac Sim**
- Click **Launch**

**First launch takes 5-10 minutes** (shader compilation).

## Isaac Sim Interface

### Main Windows

1. **Viewport**: 3D scene view (RTX rendering)
2. **Stage**: Hierarchical scene tree (USD prims)
3. **Property**: Inspector for selected objects
4. **Content Browser**: Asset library
5. **Console**: Python scripting and logs

### Navigation

- **Pan**: Middle mouse button
- **Rotate**: Alt + Left mouse button
- **Zoom**: Scroll wheel
- **Focus**: F key (focus on selected object)

## USD: Universal Scene Description

**USD** is Pixar's open-source format for 3D scenes. Think of it as "Git for 3D."

### Key Concepts

- **Prim**: Basic element (mesh, light, camera)
- **Stage**: Container for all prims
- **Layer**: Composable scene modifications
- **Reference**: Link to external USD files

### Creating a Simple Scene
```python
from pxr import Usd, UsdGeom, Gf

# Create a new stage
stage = Usd.Stage.CreateNew("my_scene.usd")

# Add a sphere
sphere = UsdGeom.Sphere.Define(stage, "/World/Sphere")
sphere.GetRadiusAttr().Set(1.0)
sphere.AddTranslateOp().Set(Gf.Vec3f(0, 0, 1))

# Add a ground plane
plane = UsdGeom.Mesh.Define(stage, "/World/Ground")
# ... define mesh geometry

# Save
stage.Save()
```

## Building Environments

### 1. Import Assets

Isaac Sim includes asset library:
- **Isaac/Environments**: Pre-built scenes
- **Isaac/Robots**: Robot models (Carter, Franka, UR10)
- **Isaac/Props**: Objects (boxes, shelves, tables)

**Import an asset:**
1. Content Browser → Isaac Assets
2. Drag asset into viewport
3. Adjust position/rotation in Property panel

### 2. Create Custom Environment
```python
import omni.isaac.core.utils.stage as stage_utils
from omni.isaac.core.objects import DynamicCuboid, GroundPlane

# Create ground
ground = GroundPlane("/World/Ground", size=10.0, color=(0.5, 0.5, 0.5))

# Add obstacles
box1 = DynamicCuboid(
    prim_path="/World/Box1",
    position=(2, 0, 0.5),
    size=(1.0, 1.0, 1.0),
    color=(1.0, 0.0, 0.0)
)

box2 = DynamicCuboid(
    prim_path="/World/Box2",
    position=(-2, 0, 0.5),
    size=(0.5, 0.5, 2.0),
    color=(0.0, 1.0, 0.0)
)
```

### 3. Lighting Setup
```python
from pxr import UsdLux

# Add distant light (sun)
light = UsdLux.DistantLight.Define(stage, "/World/Sun")
light.CreateIntensityAttr(1000.0)
light.CreateAngleAttr(0.53)  # Sun angular size
light.AddRotateXYZOp().Set(Gf.Vec3f(-45, 30, 0))

# Add dome light (environment lighting)
dome = UsdLux.DomeLight.Define(stage, "/World/DomeLight")
dome.CreateIntensityAttr(1.0)
dome.CreateTextureFileAttr("omniverse://localhost/NVIDIA/Assets/Skies/Clear/champagne_castle_1_4k.hdr")
```

## Robot Simulation

### Import a Robot
```python
from omni.isaac.core.robots import Robot
from omni.isaac.core.utils.nucleus import get_assets_root_path

# Get Isaac Sim assets
assets_root = get_assets_root_path()
robot_usd = assets_root + "/Isaac/Robots/Franka/franka_alt_fingers.usd"

# Add robot to stage
robot = Robot(
    prim_path="/World/Franka",
    usd_path=robot_usd,
    position=(0, 0, 0)
)
```

### Control Robot Joints
```python
import numpy as np

# Get articulation controller
articulation = robot.get_articulation_controller()

# Set joint positions (7-DOF arm + 2 gripper)
joint_positions = np.array([0, -1.0, 0, -2.2, 0, 2.4, 0.8, 0.04, 0.04])
articulation.set_joint_positions(joint_positions)

# Apply joint velocities
joint_velocities = np.array([0.1, 0, 0, 0, 0, 0, 0, 0, 0])
articulation.set_joint_velocities(joint_velocities)

# Apply joint efforts (torques)
joint_efforts = np.array([0, 0, 0, 0, 0, 0, 0, 0, 0])
articulation.set_joint_efforts(joint_efforts)
```

## High-Fidelity Sensors

### RGB Camera
```python
from omni.isaac.core.utils.stage import add_reference_to_stage
from omni.isaac.sensor import Camera

# Create camera
camera = Camera(
    prim_path="/World/Camera",
    position=(3, 0, 2),
    frequency=30,
    resolution=(1280, 720)
)

# Get camera data
rgb_data = camera.get_rgba()
```

### Depth Camera
```python
from omni.isaac.sensor import Camera

# Camera with depth
camera = Camera(
    prim_path="/World/DepthCamera",
    position=(2, 0, 1.5),
    frequency=20,
    resolution=(640, 480)
)

# Capture depth
camera.add_depth_to_frame()
depth_data = camera.get_depth()
```

### LIDAR
```python
from omni.isaac.range_sensor import _range_sensor

# Create rotating LIDAR
lidar_path = "/World/Lidar"
_range_sensor.acquire_lidar_sensor_interface()

# Configure LIDAR
result, lidar = omni.kit.commands.execute(
    "RangeSensorCreateLidar",
    path=lidar_path,
    parent=None,
    min_range=0.4,
    max_range=100.0,
    draw_points=True,
    draw_lines=False,
    horizontal_fov=360.0,
    vertical_fov=30.0,
    horizontal_resolution=0.4,
    vertical_resolution=4.0,
    rotation_rate=20.0,
    high_lod=True,
    yaw_offset=0.0
)
```

## Synthetic Data Generation

### Using Replicator
```python
import omni.replicator.core as rep

# Randomize object positions
def randomize_boxes():
    boxes = rep.get.prims(path_pattern="/World/Box*")
    with boxes:
        rep.modify.pose(
            position=rep.distribution.uniform((-5, -5, 0.5), (5, 5, 2)),
            rotation=rep.distribution.uniform((0, 0, 0), (0, 0, 360))
        )

# Randomize lighting
def randomize_light():
    light = rep.get.prims(path_pattern="/World/Sun")
    with light:
        rep.modify.attribute("intensity", rep.distribution.uniform(500, 2000))

# Create writer for saving data
writer = rep.WriterRegistry.get("BasicWriter")
writer.initialize(output_dir="output", rgb=True, bounding_box_2d_tight=True)

# Run randomization
with rep.trigger.on_frame(num_frames=1000):
    randomize_boxes()
    randomize_light()
    rep.randomizer.camera(
        position=rep.distribution.uniform((-5, -5, 1), (5, 5, 3)),
        look_at="/World/Sphere"
    )
```

### Generate Training Dataset

This creates 1000 images with:
- Randomized object positions
- Varied lighting conditions
- Different camera angles
- Bounding box annotations

Perfect for training object detection models!

## Physics Simulation

### PhysX Settings
```python
from pxr import PhysxSchema

# Get physics scene
physicsScene = PhysxSchema.PhysxSceneAPI.Apply(stage.GetPrimAtPath("/physicsScene"))

# Configure simulation
physicsScene.CreateGpuMaxRigidContactCountAttr(1024 * 1024)
physicsScene.CreateGpuMaxRigidPatchCountAttr(1024 * 1024)
physicsScene.CreateEnableCCDAttr(True)  # Continuous Collision Detection
```

### Material Properties
```python
from pxr import UsdPhysics, PhysxSchema

# Create physics material
material = UsdPhysics.MaterialAPI.Apply(stage.GetPrimAtPath("/World/Materials/Rubber"))

# Set friction and restitution
material.CreateStaticFrictionAttr(0.9)
material.CreateDynamicFrictionAttr(0.8)
material.CreateRestitutionAttr(0.1)  # Bounciness
```

## Practical Exercises

### Exercise 1: Warehouse Environment

Create a warehouse with:
- 10x10m floor
- 5 shelving units
- 20 boxes at random positions
- Overhead lighting

### Exercise 2: Robot Pick-and-Place

1. Import Franka robot
2. Add a table and target object
3. Write script to move robot to object
4. Implement grasp using gripper joints

### Exercise 3: Synthetic Data

Generate 500 images of objects for training:
- Vary object positions
- Randomize colors
- Change lighting
- Export with bounding boxes

## Summary

- ✅ Isaac Sim provides photorealistic robot simulation
- ✅ USD format enables collaboration and asset reuse
- ✅ RTX ray tracing creates realistic images for AI training
- ✅ Replicator generates synthetic datasets at scale
- ✅ PhysX 5 delivers accurate physics simulation

## Next Week

In Week 9, we'll deploy **Isaac ROS** to Jetson devices for real-time, GPU-accelerated perception on physical robots!

## Resources

- [Isaac Sim Documentation](https://docs.omniverse.nvidia.com/isaacsim/latest/index.html)
- [USD Documentation](https://graphics.pixar.com/usd/docs/index.html)
- [Replicator Tutorials](https://docs.omniverse.nvidia.com/extensions/latest/ext_replicator.html)