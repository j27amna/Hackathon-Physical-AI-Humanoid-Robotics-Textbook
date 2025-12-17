---
sidebar_position: 11
---

# Week 10: Reinforcement Learning & Sim-to-Real

## Learning Objectives

- Train robots using Isaac Gym
- Understand domain randomization
- Implement sim-to-real transfer techniques
- Deploy trained policies to physical robots
- Iterate between simulation and reality

## The Sim-to-Real Challenge

**Problem**: Robots trained in perfect simulations often fail in the messy real world.

**Why?**
- **Simplified physics**: No friction variation, perfect contacts
- **Perfect sensors**: No noise, latency, or dropouts
- **Static environments**: Real world is dynamic and unpredictable
- **Model inaccuracies**: Simulator physics ≠ reality physics

**Solution**: Domain randomization + robust training + iterative refinement

## Isaac Gym Overview

**Isaac Gym** is NVIDIA's GPU-accelerated RL training platform:

- **Massive parallelization**: Train 1000s of robots simultaneously
- **GPU-to-GPU pipeline**: No CPU bottleneck
- **10,000+ FPS**: Simulation speed
- **PhysX on GPU**: All physics runs on GPU

### Performance Comparison

| Platform | Robots | FPS | Training Time (1M steps) |
|----------|--------|-----|-------------------------|
| CPU (Gazebo) | 1 | 100 | 2.7 hours |
| Isaac Gym | 4096 | 10,000 | 1.6 minutes |

**4096x parallel robots = 100x faster training!**

## Installation

### Prerequisites

- Ubuntu 20.04 or 22.04
- NVIDIA GPU (RTX 3060+)
- Miniconda/Anaconda

### Install Isaac Gym
```bash
# Download from NVIDIA
# https://developer.nvidia.com/isaac-gym

# Extract
tar -xf IsaacGym_Preview_4_Package.tar.gz
cd isaacgym

# Create conda environment
conda create -n isaacgym python=3.8
conda activate isaacgym

# Install
pip install -e python
```

### Verify Installation
```bash
cd python/examples
python 1080_balls_of_solitude.py

# You should see thousands of balls bouncing!
```

## Training a Humanoid to Walk

### The ANYmal Quadruped Example
```bash
cd python/rlgpu
python train.py task=Anymal
```

**What happens:**
1. Spawns 4096 ANYmal robots in parallel
2. Each robot tries random actions
3. Rewards for forward velocity, penalizes falling
4. After 5 minutes: Robots learn to walk!

### Humanoid Locomotion
```bash
# Train humanoid to walk
python train.py task=Humanoid
```

**Reward function:**
```python
def compute_reward(self):
    # Positive rewards
    forward_velocity_reward = self.root_vel[:, 0]  # Move forward
    upright_reward = self.root_rot[:, 2]  # Stay upright
    
    # Penalties
    energy_penalty = -0.01 * torch.sum(self.torques ** 2, dim=1)
    fallen_penalty = torch.where(
        self.root_pos[:, 2] < 0.5,  # If height < 0.5m
        -10.0,
        0.0
    )
    
    total_reward = (
        forward_velocity_reward +
        upright_reward +
        energy_penalty +
        fallen_penalty
    )
    
    return total_reward
```

### Monitor Training
```bash
# Training logs appear in real-time
# Tensorboard visualization
tensorboard --logdir=runs
```

**Metrics to watch:**
- `mean_reward`: Should increase over time
- `episode_length`: Longer = robot survives longer
- `forward_velocity`: Increases as robot learns to walk

## Domain Randomization

**Key idea**: Train on randomized simulations so the policy becomes robust to real-world variation.

### What to Randomize

1. **Physics Parameters**
   - Mass (±20%)
   - Friction (0.5 to 1.5)
   - Joint damping (±30%)
   - Motor strength (±15%)

2. **Sensor Noise**
   - IMU noise (Gaussian)
   - Joint encoder quantization
   - Camera latency (0-50ms)

3. **Environment**
   - Ground texture
   - Lighting conditions
   - Obstacle placement

4. **Actuation**
   - Control latency (10-30ms)
   - Action delay
   - Motor backlash

### Implementation
```python
class RandomizedHumanoid(VecTask):
    
    def _create_envs(self):
        # Randomize mass
        for i in range(self.num_envs):
            mass_scale = torch.rand(1) * 0.4 + 0.8  # 0.8 to 1.2
            self._bodies[i].set_mass(self._default_mass * mass_scale)
        
        # Randomize friction
        friction = torch.rand(self.num_envs) * 1.0 + 0.5  # 0.5 to 1.5
        self._ground.set_friction(friction)
        
        # Randomize action latency
        self._action_delay = torch.randint(1, 4, (self.num_envs,))  # 1-3 steps
    
    def pre_physics_step(self, actions):
        # Apply delayed actions
        self._action_buffer.append(actions)
        if len(self._action_buffer) > self._max_delay:
            delayed_actions = self._action_buffer.pop(0)
            self.apply_actions(delayed_actions)
```

## System Identification

**Before deploying**, measure real robot properties:

### Measure Mass Distribution
```python
# Weigh each link
link_masses = {
    'torso': 5.2,  # kg
    'upper_arm_left': 1.1,
    'upper_arm_right': 1.1,
    'forearm_left': 0.8,
    # ...
}

# Update simulation
for link_name, mass in link_masses.items():
    sim.set_link_mass(link_name, mass)
```

### Measure Friction
```python
# Place robot on different surfaces
# Push with known force, measure acceleration
# Calculate friction coefficient

measured_friction = {
    'concrete': 0.9,
    'carpet': 1.2,
    'tile': 0.7
}

# Use measured values in training
sim.set_ground_friction(measured_friction['concrete'])
```

### Measure Motor Response
```python
# Send step command, record actual response
# Fit transfer function

# Example: First-order lag
# Actual = Target * (1 - exp(-t / tau))

motor_tau = 0.05  # 50ms time constant
sim.set_motor_time_constant(motor_tau)
```

## Deploying to Real Robot

### 1. Export Trained Policy
```bash
# After training completes
python train.py task=Humanoid checkpoint=runs/Humanoid/nn/Humanoid.pth test=True num_envs=1

# Export to ONNX
python export_policy.py --checkpoint runs/Humanoid/nn/Humanoid.pth --output policy.onnx
```

### 2. Convert to TensorRT
```bash
# Optimize for Jetson
/usr/src/tensorrt/bin/trtexec \
    --onnx=policy.onnx \
    --saveEngine=policy.trt \
    --fp16
```

### 3. Deploy ROS 2 Node
```python
import rclpy
from rclpy.node import Node
import tensorrt as trt
import numpy as np
from sensor_msgs.msg import JointState
from std_msgs.msg import Float32MultiArray

class PolicyDeployment(Node):
    def __init__(self):
        super().__init__('policy_node')
        
        # Load TensorRT engine
        self.engine = self.load_engine('policy.trt')
        self.context = self.engine.create_execution_context()
        
        # Subscribe to robot state
        self.subscription = self.create_subscription(
            JointState,
            '/joint_states',
            self.state_callback,
            10
        )
        
        # Publish actions
        self.publisher = self.create_publisher(
            Float32MultiArray,
            '/joint_commands',
            10
        )
    
    def load_engine(self, engine_path):
        with open(engine_path, 'rb') as f:
            runtime = trt.Runtime(trt.Logger(trt.Logger.WARNING))
            return runtime.deserialize_cuda_engine(f.read())
    
    def state_callback(self, msg):
        # Prepare observation
        obs = np.array([
            msg.position,  # Joint positions
            msg.velocity,  # Joint velocities
            self.get_imu_data(),  # IMU orientation
        ]).astype(np.float32)
        
        # Run inference
        action = self.infer(obs)
        
        # Publish action
        action_msg = Float32MultiArray()
        action_msg.data = action.tolist()
        self.publisher.publish(action_msg)
    
    def infer(self, obs):
        # TensorRT inference
        # ... (setup input/output buffers, run inference)
        return action
```

### 4. Safety Checks
```python
class SafetyMonitor(Node):
    def __init__(self):
        super().__init__('safety_monitor')
        self.emergency_stop = False
    
    def check_safety(self, joint_positions, joint_velocities):
        # Check joint limits
        if np.any(np.abs(joint_positions) > self.joint_limits):
            self.emergency_stop = True
            self.get_logger().error('Joint limit exceeded!')
        
        # Check excessive velocity
        if np.any(np.abs(joint_velocities) > self.max_velocity):
            self.emergency_stop = True
            self.get_logger().error('Velocity too high!')
        
        # Check robot height (fallen detection)
        if self.robot_height < 0.3:
            self.emergency_stop = True
            self.get_logger().error('Robot fallen!')
        
        if self.emergency_stop:
            self.send_zero_torques()
```

## Iterative Refinement

### The Sim-to-Real Loop
```
1. Train in simulation (Isaac Gym)
   ↓
2. Test in simulation with randomization
   ↓
3. Deploy to real robot
   ↓
4. Collect real-world data
   ↓
5. Identify sim-real gap
   ↓
6. Update simulation parameters
   ↓
7. Re-train → Back to step 1
```

### Collecting Real-World Data
```python
class DataCollector(Node):
    def __init__(self):
        super().__init__('data_collector')
        self.data = []
        
    def collect_episode(self):
        episode = {
            'observations': [],
            'actions': [],
            'rewards': [],
            'success': False
        }
        
        # Run episode
        for t in range(500):
            obs = self.get_observation()
            action = self.policy(obs)
            reward = self.execute_action(action)
            
            episode['observations'].append(obs)
            episode['actions'].append(action)
            episode['rewards'].append(reward)
        
        # Save
        with open(f'episode_{len(self.data)}.pkl', 'wb') as f:
            pickle.dump(episode, f)
```

### Analyze Sim-Real Gap
```python
# Compare simulation vs reality
sim_data = load_sim_episodes()
real_data = load_real_episodes()

# Compare joint trajectories
plot_trajectories(sim_data['joint_positions'], real_data['joint_positions'])

# Identify discrepancies
friction_mismatch = analyze_friction(sim_data, real_data)
mass_mismatch = analyze_dynamics(sim_data, real_data)

# Update simulation
update_sim_params(friction=friction_mismatch, mass=mass_mismatch)
```

## Advanced Techniques

### 1. Privileged Learning

Train with extra information in simulation (e.g., terrain height map) but deploy without it.

### 2. Adversarial Training

Add adversarial forces in simulation to make policy robust.

### 3. Curriculum Learning

Gradually increase task difficulty:
- Week 1: Walk on flat ground
- Week 2: Walk on uneven terrain
- Week 3: Walk while carrying objects

## Practical Projects

### Project 1: Train a Reaching Task

Train a robot arm to reach random target positions.

### Project 2: Bipedal Walking

Train a humanoid to walk forward, backward, and turn.

### Project 3: Full Sim-to-Real

1. Train in Isaac Gym
2. Add domain randomization
3. Deploy to physical robot
4. Measure performance gap
5. Refine and re-deploy

## Summary

- ✅ Isaac Gym trains robots 100x faster with GPU parallelization
- ✅ Domain randomization creates robust policies
- ✅ System identification reduces sim-real gap
- ✅ Iterative refinement closes the loop
- ✅ Deploy policies to Jetson with TensorRT

## Next Module

In Module 4, we'll integrate everything with **Conversational AI** using GPT models for voice-to-action control!

## Resources

- [Isaac Gym Documentation](https://developer.nvidia.com/isaac-gym)
- [Domain Randomization Paper](https://arxiv.org/abs/1703.06907)
- [Learning Dexterous In-Hand Manipulation](https://arxiv.org/abs/1808.00177)