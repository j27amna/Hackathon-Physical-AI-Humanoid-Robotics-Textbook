---
sidebar_position: 7
---

# Week 7: Unity Integration

## Learning Objectives

- Understand Unity's role in robotics
- Set up Unity Robotics Hub
- Import URDF models into Unity
- Create photorealistic environments
- Simulate human-robot interaction scenarios

## Why Unity for Robotics?

**Unity** excels at:
- **Photorealistic Rendering**: Train vision models on synthetic data
- **VR/AR Integration**: Test robots in mixed reality
- **Human Simulation**: Model human behaviors and interactions
- **Multi-platform**: Windows, Linux, Mac, mobile

**Use Gazebo for physics, Unity for visualization!**

## Unity vs Gazebo

| Feature | Gazebo | Unity |
|---------|--------|-------|
| **Physics Accuracy** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| **Visual Quality** | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **ROS 2 Integration** | Native | Via Unity Robotics Hub |
| **Sensor Simulation** | Excellent | Good (improving) |
| **Performance** | CPU-heavy | GPU-accelerated |
| **Learning Curve** | Medium | Steep |

## Unity Robotics Hub

**Unity Robotics Hub** connects Unity to ROS 2 through TCP/IP.

### Architecture
```
ROS 2 Nodes ←→ ROS-TCP-Endpoint ←→ Unity (ROS-TCP-Connector)
```

### Installation

**Step 1: Install Unity Hub**

Download from: https://unity.com/download

**Step 2: Install Unity Editor**

Version: 2022.3 LTS (Long Term Support)

**Step 3: Create New Project**

- Template: 3D (URP - Universal Render Pipeline)
- Name: RoboticsSimulation

**Step 4: Install Unity Robotics Hub**
```
Window → Package Manager → Add package from git URL

https://github.com/Unity-Technologies/ROS-TCP-Connector.git?path=/com.unity.robotics.ros-tcp-connector
https://github.com/Unity-Technologies/URDF-Importer.git?path=/com.unity.robotics.urdf-importer
```

**Step 5: Install ROS-TCP-Endpoint (ROS 2 side)**
```bash
cd ~/ros2_ws/src
git clone https://github.com/Unity-Technologies/ROS-TCP-Endpoint
cd ~/ros2_ws
colcon build
source install/setup.bash
```

## Connecting Unity to ROS 2

### Start ROS-TCP-Endpoint
```bash
ros2 run ros_tcp_endpoint default_server_endpoint --ros-args -p ROS_IP:=127.0.0.1
```

### Configure Unity

1. Go to: `Robotics → ROS Settings`
2. Set ROS IP Address: `127.0.0.1`
3. Set ROS Port: `10000`
4. Protocol: `ROS 2`

### Test Connection

Create a test publisher in Unity (C#):
```csharp
using UnityEngine;
using Unity.Robotics.ROSTCPConnector;
using RosMessageTypes.Std;

public class RosPublisher : MonoBehaviour
{
    ROSConnection ros;
    public string topicName = "unity_test";
    
    void Start()
    {
        ros = ROSConnection.GetOrCreateInstance();
        ros.RegisterPublisher<StringMsg>(topicName);
    }
    
    void Update()
    {
        if (Input.GetKeyDown(KeyCode.Space))
        {
            StringMsg msg = new StringMsg("Hello from Unity!");
            ros.Publish(topicName, msg);
            Debug.Log("Published message");
        }
    }
}
```

Verify in ROS 2:
```bash
ros2 topic echo /unity_test
```

## Importing URDF into Unity

### Step 1: Prepare URDF

Ensure your URDF has:
- Proper mesh file paths
- Material definitions
- Joint limits

### Step 2: Import via Unity

1. `Assets → Import Robot from URDF`
2. Select your `.urdf` file
3. Choose import settings:
   - **Axis Type**: Y Axis (Unity default)
   - **Mesh Decomposer**: VHACD (for collisions)
4. Click Import

### Step 3: Configure Robot

Unity creates a GameObject hierarchy:
- Base link (root)
- Child links (connected via ArticulationBody joints)

**ArticulationBody** = Unity's high-fidelity physics for robots

### Example: Controlling a Robot Arm
```csharp
using UnityEngine;

public class RobotArmController : MonoBehaviour
{
    public ArticulationBody joint1;
    public ArticulationBody joint2;
    
    void Update()
    {
        // Control joint 1 with arrow keys
        if (Input.GetKey(KeyCode.LeftArrow))
            RotateJoint(joint1, -30f * Time.deltaTime);
        if (Input.GetKey(KeyCode.RightArrow))
            RotateJoint(joint1, 30f * Time.deltaTime);
    }
    
    void RotateJoint(ArticulationBody joint, float targetVelocity)
    {
        var drive = joint.xDrive;
        drive.target += targetVelocity;
        joint.xDrive = drive;
    }
}
```

## Creating Photorealistic Environments

### Lighting Setup
```csharp
// Directional Light (Sun)
GameObject sun = new GameObject("Directional Light");
Light sunLight = sun.AddComponent<Light>();
sunLight.type = LightType.Directional;
sunLight.intensity = 1.5f;
sunLight.shadows = LightShadows.Soft;
```

### Post-Processing Effects

1. Install Post-Processing package
2. Add `Volume` component to scene
3. Enable:
   - Bloom (glow effects)
   - Ambient Occlusion (shadows in crevices)
   - Color Grading (adjust colors)

### Importing 3D Assets

Use Unity Asset Store for:
- Realistic textures (PBR materials)
- Environment models (furniture, buildings)
- Human characters

## Camera Simulation in Unity

### RGB Camera
```csharp
using Unity.Robotics.ROSTCPConnector;
using RosMessageTypes.Sensor;

public class CameraPublisher : MonoBehaviour
{
    public Camera robotCamera;
    ROSConnection ros;
    
    void Start()
    {
        ros = ROSConnection.GetOrCreateInstance();
        ros.RegisterPublisher<ImageMsg>("/camera/image");
        InvokeRepeating("PublishImage", 0f, 0.1f); // 10 Hz
    }
    
    void PublishImage()
    {
        RenderTexture rt = new RenderTexture(640, 480, 24);
        robotCamera.targetTexture = rt;
        robotCamera.Render();
        
        Texture2D image = new Texture2D(640, 480, TextureFormat.RGB24, false);
        RenderTexture.active = rt;
        image.ReadPixels(new Rect(0, 0, 640, 480), 0, 0);
        image.Apply();
        
        // Convert to ROS Image message
        ImageMsg msg = new ImageMsg();
        msg.height = 480;
        msg.width = 640;
        msg.encoding = "rgb8";
        msg.data = image.GetRawTextureData();
        
        ros.Publish("/camera/image", msg);
    }
}
```

### Depth Camera
```csharp
// Attach a depth shader to camera
Shader depthShader = Shader.Find("Hidden/DepthCamera");
robotCamera.SetReplacementShader(depthShader, "");
```

## Human-Robot Interaction

### Adding Animated Humans

1. Import humanoid character from Asset Store
2. Add Animator component
3. Create animation controller with states:
   - Idle
   - Walking
   - Waving
   - Pointing

### Interaction Script
```csharp
public class HumanInteraction : MonoBehaviour
{
    public Transform robot;
    public float interactionDistance = 2f;
    
    void Update()
    {
        float distance = Vector3.Distance(transform.position, robot.position);
        
        if (distance < interactionDistance)
        {
            // Human looks at robot
            transform.LookAt(robot);
            
            // Trigger wave animation
            GetComponent<Animator>().SetTrigger("Wave");
        }
    }
}
```

## Practical Projects

### Project 1: Robot Warehouse

Create a warehouse environment with:
- Shelving units
- Boxes to pick
- Navigation waypoints
- Humanoid robot that navigates and picks items

### Project 2: Home Assistant Robot

Simulate a home with:
- Furniture (table, chairs, bed)
- Objects to manipulate (cups, books)
- Human character giving voice commands
- Robot executing tasks

### Project 3: Synthetic Data Generation

Generate training data for vision models:
- Spawn objects at random positions
- Vary lighting conditions
- Capture RGB + depth images
- Export with bounding box annotations

## Unity ML-Agents (Bonus)

**Unity ML-Agents** trains robots using reinforcement learning entirely in Unity.

### Installation
```
Window → Package Manager → Add from git URL
https://github.com/Unity-Technologies/ml-agents.git?path=com.unity.ml-agents
```

### Simple RL Example

Train a robot arm to reach a target:
```csharp
using Unity.MLAgents;
using Unity.MLAgents.Actuators;
using Unity.MLAgents.Sensors;

public class ReachAgent : Agent
{
    public Transform target;
    public ArticulationBody joint;
    
    public override void OnEpisodeBegin()
    {
        // Reset robot and randomize target position
        target.localPosition = new Vector3(
            Random.Range(-1f, 1f),
            Random.Range(0.5f, 2f),
            Random.Range(-1f, 1f)
        );
    }
    
    public override void CollectObservations(VectorSensor sensor)
    {
        // Observe target position and joint angle
        sensor.AddObservation(target.localPosition);
        sensor.AddObservation(joint.jointPosition[0]);
    }
    
    public override void OnActionReceived(ActionBuffers actions)
    {
        // Apply action to joint
        float jointVelocity = actions.ContinuousActions[0] * 50f;
        var drive = joint.xDrive;
        drive.target += jointVelocity * Time.deltaTime;
        joint.xDrive = drive;
        
        // Reward based on distance to target
        float distance = Vector3.Distance(joint.transform.position, target.position);
        if (distance < 0.1f)
        {
            SetReward(1.0f);
            EndEpisode();
        }
        else
        {
            SetReward(-distance * 0.01f);
        }
    }
}
```

## Summary

- ✅ Unity provides photorealistic rendering for robotics
- ✅ Unity Robotics Hub connects Unity to ROS 2
- ✅ URDF Importer brings robot models into Unity
- ✅ ArticulationBody enables high-fidelity robot physics
- ✅ Unity ML-Agents trains robots via reinforcement learning

## Next Module

In Module 3, we'll dive into **NVIDIA Isaac**—the ultimate platform for AI-powered robotics with GPU-accelerated perception and sim-to-real transfer!

## Resources

- [Unity Robotics Hub](https://github.com/Unity-Technologies/Unity-Robotics-Hub)
- [Unity ML-Agents](https://github.com/Unity-Technologies/ml-agents)
- [Unity Learn: Robotics](https://learn.unity.com/course/unity-robotics-hub)