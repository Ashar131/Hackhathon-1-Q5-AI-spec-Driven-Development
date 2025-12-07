# 1. Building a Voice-to-Action Demo with Whisper and ROS 2

## Bridging Natural Language to Robot Actions: Vision-Language-Action (VLA)

The frontier of robotics lies in empowering robots to understand and execute commands given in natural language, much like interacting with another human. This is the essence of **Vision-Language-Action (VLA)**, a paradigm that combines advanced AI models for perception and language understanding with robotic control systems. This chapter focuses on building a Voice-to-Action (V2A) demo using **OpenAI Whisper** for speech-to-text conversion and **ROS 2** for orchestrating robot actions.

## The Voice-to-Action Pipeline

The V2A pipeline translates spoken commands into executable robot behaviors. A typical flow looks like this:

1.  **Speech Input**: A human speaks a command.
2.  **Speech-to-Text (STT)**: An STT model transcribes the speech into text. (e.g., OpenAI Whisper)
3.  **Natural Language Understanding (NLU)**: An NLU component (often a Large Language Model - LLM) interprets the textual command, extracts intent and entities, and potentially performs cognitive planning.
4.  **Action Planning**: Based on the NLU output, a robot-specific planner generates a sequence of discrete robot actions.
5.  **Action Execution**: The robot control system (e.g., ROS 2 action servers) executes the planned actions.

## OpenAI Whisper: Transcribing Voice Commands

**OpenAI Whisper** is a powerful general-purpose speech recognition model that can transcribe audio into text in multiple languages. It's an ideal candidate for the STT component of our V2A pipeline due to its high accuracy and robustness to various accents and background noise.

### Integrating Whisper into a ROS 2 Node (Conceptual)

While Whisper itself isn't a ROS 2 package, it can be easily integrated into a Python ROS 2 node. This node would:
1.  Subscribe to an audio input topic (e.g., from a microphone).
2.  Process the audio to match Whisper's input requirements.
3.  Call the Whisper model to get the transcription.
4.  Publish the transcribed text to a ROS 2 string topic.

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String
from audio_common_msgs.msg import AudioData # Assuming audio_common_msgs for microphone input
# import whisper # You would install this via pip install openai-whisper
import numpy as np
import io
import soundfile as sf

class WhisperSTTNode(Node):
    def __init__(self):
        super().__init__('whisper_stt_node')
        self.declare_parameter('whisper_model_size', 'base')
        self.model_size = self.get_parameter('whisper_model_size').value
        # self.whisper_model = whisper.load_model(self.model_size) # Load model once

        self.audio_subscription = self.create_subscription(
            AudioData,
            'audio_in',
            self.audio_callback,
            10
        )
        self.text_publisher = self.create_publisher(String, 'recognized_text', 10)
        self.get_logger().info('Whisper STT Node initialized.')

    def audio_callback(self, msg):
        # Convert audio data from ROS message to a format Whisper expects
        # This is a conceptual example; actual conversion might be more complex
        audio_np = np.frombuffer(msg.data, dtype=np.int16).astype(np.float32) / 32768.0

        # Save to a temporary WAV file-like object (Whisper expects file paths or file-like objects)
        temp_audio_file = io.BytesIO()
        sf.write(temp_audio_file, audio_np, samplerate=16000, format='WAV') # Assuming 16kHz
        temp_audio_file.seek(0)

        self.get_logger().info('Transcribing audio...')
        # result = self.whisper_model.transcribe(temp_audio_file)
        # recognized_text = result['text']
        recognized_text = "Simulated: Robot move forward" # Simulate transcription for now

        text_msg = String()
        text_msg.data = recognized_text
        self.text_publisher.publish(text_msg)
        self.get_logger().info(f'Recognized Text: "{recognized_text}"')

def main(args=None):
    rclpy.init(args=args)
    node = WhisperSTTNode()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```
*Note: The actual `whisper.load_model` and `transcribe` calls are commented out and simulated, as running a full Whisper model might be resource-intensive for a basic demo or require specific hardware setups. The `audio_common_msgs` package might need to be installed and a microphone node set up to publish `AudioData`.*

## Cognitive Planning: From Text to ROS 2 Actions

Once the speech is transcribed into text, the next challenge is to convert this natural language command into a series of robot-executable actions. This is the realm of **cognitive planning**, often achieved using Large Language Models (LLMs) which can:
1.  **Parse Intent**: Identify the core goal of the command (e.g., "move," "grasp," "search").
2.  **Extract Entities**: Identify relevant objects, locations, or parameters (e.g., "red ball," "table," "5 meters").
3.  **Decompose Task**: Break down complex commands into a sequence of simpler, atomic robot actions (e.g., "go to X", "pick up Y", "place at Z").
4.  **Generate ROS 2 Action Sequence**: Translate the atomic actions into calls to ROS 2 Action Servers (e.g., `navigate_to_pose`, `pick_object`, `move_joint`).

### Conceptual LLM-based Action Planner (ROS 2 Node)

An LLM-based action planner node would:
1.  Subscribe to the `recognized_text` topic from the WhisperSTTNode.
2.  Send the text to an LLM API (e.g., OpenAI, local LLM).
3.  Receive a structured output (e.g., JSON) from the LLM detailing the action sequence.
4.  Call appropriate ROS 2 Action Clients to execute these actions.

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String
from rclpy.action import ActionClient
from nav2_msgs.action import NavigateToPose # Example action for navigation

class LLMActionPlannerNode(Node):
    def __init__(self):
        super().__init__('llm_action_planner_node')
        self.text_subscription = self.create_subscription(
            String,
            'recognized_text',
            self.text_callback,
            10
        )
        self.nav_to_pose_client = ActionClient(self, NavigateToPose, 'navigate_to_pose')
        self.get_logger().info('LLM Action Planner Node initialized.')

    def text_callback(self, msg):
        command_text = msg.data
        self.get_logger().info(f'Received command: "{command_text}"')

        # --- Conceptual: Call LLM for planning ---
        # llm_response = self.call_llm_for_plan(command_text)
        # Example structured LLM response (simulated)
        if "move forward" in command_text.lower():
            action_sequence = [{'action': 'navigate_to_pose', 'pose_x': 1.0, 'pose_y': 0.0, 'pose_yaw': 0.0}]
        else:
            self.get_logger().warn("Unknown command. LLM would normally handle this.")
            return
        # --- End Conceptual LLM call ---

        self.execute_action_sequence(action_sequence)

    def execute_action_sequence(self, sequence):
        self.get_logger().info(f'Executing action sequence: {sequence}')
        for action_plan in sequence:
            if action_plan['action'] == 'navigate_to_pose':
                self.send_navigate_to_pose_goal(action_plan['pose_x'], action_plan['pose_y'], action_plan['pose_yaw'])
            # Add other action types (e.g., pick, place) here
            else:
                self.get_logger().error(f"Unknown action: {action_plan['action']}")

    def send_navigate_to_pose_goal(self, x, y, yaw):
        self.get_logger().info(f"Sending NavigateToPose goal: x={x}, y={y}, yaw={yaw}")
        goal_msg = NavigateToPose.Goal()
        goal_msg.pose.header.frame_id = 'map'
        goal_msg.pose.pose.position.x = x
        goal_msg.pose.pose.position.y = y
        # Quaternion from yaw (simplified for example)
        goal_msg.pose.pose.orientation.z = np.sin(yaw / 2.0)
        goal_msg.pose.pose.orientation.w = np.cos(yaw / 2.0)

        self.nav_to_pose_client.wait_for_server()
        self.nav_to_pose_client.send_goal_async(goal_msg) # Asynchronous goal

def main(args=None):
    rclpy.init(args=args)
    node = LLMActionPlannerNode()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```
*Note: The `call_llm_for_plan` function is conceptual. In a real application, you would make an API call to an LLM service with a carefully crafted prompt that asks the LLM to output a structured action plan (e.g., in JSON).*

## Capstone Autonomous Humanoid Project Workflow

The V2A pipeline forms a critical part of a Capstone Autonomous Humanoid project. The overall workflow for such a project might look like this:

1.  **Robot Hardware/Simulation Setup**: Configure a physical humanoid robot or a highly realistic simulation environment (e.g., Isaac Sim) with cameras and microphones.
2.  **ROS 2 Middleware**: Ensure all necessary ROS 2 nodes are running, including sensor drivers, joint state publishers, and navigation stack components (like Nav2).
3.  **V2A Integration**:
    *   **Whisper STT Node**: Deploys the node that transcribes voice commands to text.
    *   **LLM Action Planner Node**: Deploys the node that translates text commands into ROS 2 action sequences.
4.  **Humanoid Control**: Develop or integrate controllers that can execute the ROS 2 action commands (e.g., a walking controller for `NavigateToPose` actions, a grasping controller for `PickObject` actions).
5.  **User Interaction**: Provide a clear interface for users to give voice commands and receive feedback from the robot.

## Summary

By combining OpenAI Whisper for robust speech-to-text with LLM-driven cognitive planning and ROS 2 for action execution, we can enable humanoid robots to interpret and act upon natural language commands. This Voice-to-Action pipeline is a powerful step towards more intuitive and capable autonomous humanoid systems, forming the basis for advanced human-robot collaboration and interaction.
