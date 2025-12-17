---
sidebar_position: 14
---

# Week 13: Conversational Robotics & Capstone Project

## Learning Objectives

- Integrate GPT models for natural language understanding
- Implement speech recognition with OpenAI Whisper
- Build Voice-to-Action pipelines
- Create multi-modal interactions
- Complete the capstone: Autonomous humanoid assistant

## The Vision-Language-Action (VLA) Pipeline
```
Voice Input → Whisper (Speech-to-Text) → GPT-4 (Task Planning) 
→ Action Primitives → ROS 2 Controllers → Robot Execution 
→ Feedback (Speech Synthesis) → User
```

## OpenAI Whisper Integration

### Installation
```bash
pip install openai
pip install pyaudio  # For microphone input
```

### Basic Speech Recognition
```python
import os
import openai

class VoiceRecognition:
    def __init__(self, api_key):
        openai.api_key = api_key
        
    def record_audio(self, duration=5, filename="temp.wav"):
        """Record audio from microphone"""
        
        CHUNK = 1024
        FORMAT = pyaudio.paInt16
        CHANNELS = 1
        RATE = 16000
        
        p = pyaudio.PyAudio()
        
        stream = p.open(
            format=FORMAT,
            channels=CHANNELS,
            rate=RATE,
            input=True,
            frames_per_buffer=CHUNK
        )
        
        print("Listening...")
        frames = []
        
        for _ in range(0, int(RATE / CHUNK * duration)):
            data = stream.read(CHUNK)
            frames.append(data)
        
        print("Done listening.")
        
        stream.stop_stream()
        stream.close()
        p.terminate()
        
        # Save to file
        wf = wave.open(filename, 'wb')
        wf.setnchannels(CHANNELS)
        wf.setsampwidth(p.get_sample_size(FORMAT))
        wf.setframerate(RATE)
        wf.writeframes(b''.join(frames))
        wf.close()
        
        return filename
    
    def transcribe(self, audio_file):
        """Transcribe audio using Whisper"""
        
        with open(audio_file, 'rb') as f:
            transcript = openai.Audio.transcribe(
                model="whisper-1",
                file=f,
                language="en"
            )
        
        return transcript['text']

# Usage
recognizer = VoiceRecognition(api_key=os.environ.get("OPENAI_API_KEY"))
audio_file = recognizer.record_audio(duration=5)
text = recognizer.transcribe(audio_file)
print(f"You said: {text}")
```

### ROS 2 Voice Node
```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class VoiceCommandNode(Node):
    def __init__(self):
        super().__init__('voice_command_node')
        
        self.publisher = self.create_publisher(
            String, 
            '/voice_commands', 
            10
        )
        
        self.recognizer = VoiceRecognition(
            api_key=self.get_parameter('openai_api_key').value
        )
        
        # Listen continuously
        self.timer = self.create_timer(1.0, self.listen_callback)
    
    def listen_callback(self):
        """Listen for voice commands"""
        
        audio_file = self.recognizer.record_audio(duration=3)
        text = self.recognizer.transcribe(audio_file)
        
        if text:
            msg = String()
            msg.data = text
            self.publisher.publish(msg)
            self.get_logger().info(f'Voice command: {text}')

def main():
    rclpy.init()
    node = VoiceCommandNode()
    rclpy.spin(node)
```

## GPT-4 for Task Planning

### Natural Language to Robot Actions
```python
import openai

class TaskPlanner:
    def __init__(self, api_key):
        openai.api_key = api_key
        
        self.system_prompt = """
You are a robot task planner. Convert natural language commands into 
a sequence of robot actions. Available actions:
- navigate(location): Move to a location
- detect_object(object_name): Find an object
- pick(object_name): Pick up an object
- place(location): Place object at location
- say(text): Speak to the user

Return actions as a JSON list.
"""
    
    def plan_task(self, command):
        """Convert command to action sequence"""
        
        response = openai.ChatCompletion.create(
            model="gpt-4",
            messages=[
                {"role": "system", "content": self.system_prompt},
                {"role": "user", "content": command}
            ],
            temperature=0.0
        )
        
        plan = response['choices'][0]['message']['content']
        return json.loads(plan)

# Example usage
planner = TaskPlanner(api_key=os.environ.get("OPENAI_API_KEY"))

command = "Please bring me the red cup from the kitchen"
actions = planner.plan_task(command)

print("Action plan:")
for action in actions:
    print(f"  - {action}")

# Output:
# [
#   {"action": "say", "params": "Going to the kitchen"},
#   {"action": "navigate", "params": "kitchen"},
#   {"action": "detect_object", "params": "red cup"},
#   {"action": "pick", "params": "red cup"},
#   {"action": "navigate", "params": "user"},
#   {"action": "place", "params": "hand to user"},
#   {"action": "say", "params": "Here is your red cup"}
# ]
```

### Action Executor
```python
class ActionExecutor(Node):
    def __init__(self):
        super().__init__('action_executor')
        
        # Action clients
        self.nav_client = ActionClient(self, NavigateToPose, 'navigate_to_pose')
        self.pick_client = ActionClient(self, PickObject, 'pick_object')
        self.place_client = ActionClient(self, PlaceObject, 'place_object')
        
        # TTS for speaking
        self.tts = pyttsx3.init()
    
    def execute_action_sequence(self, actions):
        """Execute planned actions"""
        
        for action in actions:
            action_type = action['action']
            params = action['params']
            
            if action_type == 'navigate':
                self.navigate(params)
            elif action_type == 'detect_object':
                self.detect_object(params)
            elif action_type == 'pick':
                self.pick_object(params)
            elif action_type == 'place':
                self.place_object(params)
            elif action_type == 'say':
                self.speak(params)
    
    def navigate(self, location):
        """Navigate to location"""
        self.get_logger().info(f'Navigating to {location}')
        
        goal = NavigateToPose.Goal()
        goal.pose = self.get_location_pose(location)
        
        future = self.nav_client.send_goal_async(goal)
        rclpy.spin_until_future_complete(self, future)
    
    def pick_object(self, object_name):
        """Pick up object"""
        self.get_logger().info(f'Picking {object_name}')
        
        goal = PickObject.Goal()
        goal.object_name = object_name
        
        future = self.pick_client.send_goal_async(goal)
        rclpy.spin_until_future_complete(self, future)
    
    def speak(self, text):
        """Text-to-speech"""
        self.get_logger().info(f'Saying: {text}')
        self.tts.say(text)
        self.tts.runAndWait()
```

## Multi-Modal Interaction

### Combining Vision + Language
```python
import openai
import base64

class VisionLanguageRobot:
    def __init__(self, api_key):
        openai.api_key = api_key
    
    def analyze_scene(self, image_path, question):
        """Ask questions about what robot sees"""
        
        # Encode image
        with open(image_path, 'rb') as f:
            image_data = base64.b64encode(f.read()).decode('utf-8')
        
        response = openai.ChatCompletion.create(
            model="gpt-4-vision-preview",
            messages=[
                {
                    "role": "user",
                    "content": [
                        {"type": "text", "text": question},
                        {
                            "type": "image_url",
                            "image_url": f"data:image/jpeg;base64,{image_data}"
                        }
                    ]
                }
            ],
            max_tokens=300
        )
        
        return response['choices'][0]['message']['content']

# Example
vlm = VisionLanguageRobot(api_key=os.environ.get("OPENAI_API_KEY"))

answer = vlm.analyze_scene(
    "camera_view.jpg", 
    "What objects do you see on the table?"
)
print(answer)
# "I see a red cup, a book, and a laptop on the table."
```

### Gesture Recognition
```python
import cv2
import mediapipe as mp

class GestureRecognition:
    def __init__(self):
        self.mp_hands = mp.solutions.hands
        self.hands = self.mp_hands.Hands(
            min_detection_confidence=0.7,
            min_tracking_confidence=0.7
        )
    
    def detect_gesture(self, frame):
        """Detect hand gestures"""
        
        rgb_frame = cv2.cvtColor(frame, cv2.COLOR_BGR2RGB)
        results = self.hands.process(rgb_frame)
        
        if not results.multi_hand_landmarks:
            return None
        
        # Get hand landmarks
        landmarks = results.multi_hand_landmarks[0]
        
        # Detect pointing gesture
        if self.is_pointing(landmarks):
            direction = self.get_pointing_direction(landmarks)
            return {'gesture': 'pointing', 'direction': direction}
        
        # Detect wave gesture
        if self.is_waving(landmarks):
            return {'gesture': 'waving'}
        
        return None
    
    def is_pointing(self, landmarks):
        """Check if user is pointing"""
        # Index finger extended, others closed
        # (Simplified logic)
        return True  # Implement actual logic
    
    def get_pointing_direction(self, landmarks):
        """Get direction of pointing"""
        # Calculate from hand orientation
        return [1.0, 0.0, 0.0]  # Implement actual calculation
```

## Capstone Project: Autonomous Humanoid Assistant

### Complete System Architecture
```python
class HumanoidAssistant(Node):
    def __init__(self):
        super().__init__('humanoid_assistant')
        
        # Initialize subsystems
        self.voice = VoiceRecognition(api_key="...")
        self.planner = TaskPlanner(api_key="...")
        self.executor = ActionExecutor()
        self.vision = VisionLanguageRobot(api_key="...")
        
        # State
        self.current_task = None
        self.task_queue = []
    
    def run(self):
        """Main loop"""
        
        while rclpy.ok():
            # 1. Listen for command
            command = self.listen_for_command()
            
            if command:
                self.get_logger().info(f'Command: {command}')
                
                # 2. Plan actions
                actions = self.planner.plan_task(command)
                
                # 3. Execute actions
                self.executor.execute_action_sequence(actions)
                
                # 4. Confirm completion
                self.speak("Task completed!")
    
    def listen_for_command(self):
        """Listen and transcribe voice command"""
        audio = self.voice.record_audio(duration=3)
        text = self.voice.transcribe(audio)
        return text
    
    def speak(self, text):
        """Provide verbal feedback"""
        self.executor.speak(text)
```

### Launch File for Complete System
```python
from launch import LaunchDescription
from launch_ros.actions import Node

def generate_launch_description():
    return LaunchDescription([
        
        # Camera
        Node(
            package='realsense2_camera',
            executable='realsense2_camera_node',
            name='camera'
        ),
        
        # Visual SLAM
        Node(
            package='isaac_ros_visual_slam',
            executable='visual_slam_node',
            name='vslam'
        ),
        
        # Navigation
        Node(
            package='nav2_bringup',
            executable='bringup_launch.py',
            name='navigation'
        ),
        
        # Object Detection
        Node(
            package='isaac_ros_dope',
            executable='dope_decoder_node',
            name='object_detector'
        ),
        
        # Arm Control
        Node(
            package='moveit2',
            executable='move_group',
            name='arm_controller'
        ),
        
        # Voice Recognition
        Node(
            package='humanoid_assistant',
            executable='voice_node',
            name='voice_recognition',
            parameters=[{'openai_api_key': 'your-key'}]
        ),
        
        # Task Planner
        Node(
            package='humanoid_assistant',
            executable='planner_node',
            name='task_planner',
            parameters=[{'openai_api_key': 'your-key'}]
        ),
        
        # Action Executor
        Node(
            package='humanoid_assistant',
            executable='executor_node',
            name='action_executor'
        ),
        
        # Main Controller
        Node(
            package='humanoid_assistant',
            executable='main_controller',
            name='humanoid_assistant'
        )
    ])
```

## Deployment Checklist

### Pre-Deployment Testing

- [ ] Test voice recognition accuracy (>90%)
- [ ] Verify GPT-4 API connectivity
- [ ] Test navigation in environment
- [ ] Verify object detection works
- [ ] Test manipulation safety
- [ ] Implement emergency stop

### Safety Features
```python
class SafetyMonitor(Node):
    def __init__(self):
        super().__init__('safety_monitor')
        
        self.emergency_stop_pub = self.create_publisher(
            Bool, '/emergency_stop', 10
        )
    
    def check_safety(self):
        """Continuous safety monitoring"""
        
        # Check battery level
        if self.battery_level < 20:
            self.emergency_stop("Low battery")
        
        # Check for obstacles too close
        if self.min_obstacle_distance < 0.1:
            self.emergency_stop("Obstacle too close")
        
        # Check joint limits
        if self.joint_out_of_limits():
            self.emergency_stop("Joint limit exceeded")
        
        # Check if fallen
        if self.robot_height < 0.3:
            self.emergency_stop("Robot fallen")
    
    def emergency_stop(self, reason):
        """Trigger emergency stop"""
        self.get_logger().error(f'EMERGENCY STOP: {reason}')
        
        msg = Bool()
        msg.data = True
        self.emergency_stop_pub.publish(msg)
        
        # Stop all motors
        self.stop_all_motors()
```

## Demo Scenarios

### Scenario 1: Object Retrieval

**Command**: "Please bring me the blue book from the shelf"

**Execution**:
1. Robot says: "Going to the shelf"
2. Navigates to shelf location
3. Detects blue book with camera
4. Plans grasp approach
5. Picks up book
6. Returns to user
7. Hands over book
8. Says: "Here is your blue book"

### Scenario 2: Room Cleaning

**Command**: "Clean up the living room"

**Execution**:
1. Robot says: "Starting room cleanup"
2. Navigates around room
3. Detects objects on floor
4. Picks up each object
5. Places in designated containers
6. Returns to starting position
7. Says: "Living room is clean"

### Scenario 3: Conversational Assistance

**User**: "What's on the table?"
**Robot** (analyzes camera): "I see a laptop, coffee mug, and notebook"

**User**: "Bring me the coffee mug"
**Robot**: "Getting the coffee mug now"
(Executes pick and place)

## Evaluation Metrics

### Performance KPIs

1. **Voice Recognition Accuracy**: >90%
2. **Task Completion Rate**: >80%
3. **Navigation Success**: >95%
4. **Grasp Success Rate**: >75%
5. **Average Task Time**: <3 minutes
6. **User Satisfaction**: >4/5 stars

### Testing Protocol
```python
class CapstoneEvaluation:
    def __init__(self):
        self.test_commands = [
            "Bring me the red cup",
            "Navigate to the kitchen",
            "Pick up the book on the table",
            "Clean up the workspace",
            "Find my phone"
        ]
        
        self.results = []
    
    def run_evaluation(self):
        """Run all test scenarios"""
        
        for command in self.test_commands:
            result = self.test_command(command)
            self.results.append(result)
        
        self.print_summary()
    
    def test_command(self, command):
        """Test single command"""
        
        start_time = time.time()
        success = self.robot.execute_command(command)
        elapsed = time.time() - start_time
        
        return {
            'command': command,
            'success': success,
            'time': elapsed
        }
    
    def print_summary(self):
        """Print evaluation results"""
        
        total = len(self.results)
        successful = sum(1 for r in self.results if r['success'])
        avg_time = np.mean([r['time'] for r in self.results])
        
        print(f"Success Rate: {successful/total*100:.1f}%")
        print(f"Average Time: {avg_time:.2f}s")
```

## Summary

Congratulations! You've completed the Physical AI & Humanoid Robotics course!

### What You've Learned

- ✅ **Module 1**: ROS 2 fundamentals and robot control
- ✅ **Module 2**: Simulation in Gazebo and Unity
- ✅ **Module 3**: GPU-accelerated AI with NVIDIA Isaac
- ✅ **Module 4**: Humanoid development and conversational AI

### Your Capstone Achievement

You've built an autonomous humanoid robot that:
- Understands natural language commands
- Sees and interprets its environment
- Plans and executes complex tasks
- Interacts naturally with humans

### Next Steps

1. **Improve your robot**: Add more capabilities
2. **Deploy to hardware**: Test on physical robots
3. **Contribute to open source**: Share your work
4. **Join the community**: Attend robotics conferences
5. **Keep learning**: Physical AI is rapidly evolving!

## Congratulations! 🎉🤖

You're now equipped to build the next generation of intelligent, embodied AI systems. The future of robotics is in your hands!

## Resources

- [OpenAI API Documentation](https://platform.openai.com/docs)
- [Whisper Documentation](https://platform.openai.com/docs/guides/speech-to-text)
- [ROS 2 + GPT Integration Examples](https://github.com/ros-planning/moveit_gpt)
- [Physical AI Research Papers](https://arxiv.org/list/cs.RO/recent)