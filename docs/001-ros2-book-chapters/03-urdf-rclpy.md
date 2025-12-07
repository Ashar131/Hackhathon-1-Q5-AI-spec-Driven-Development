# 3. URDF & `rclpy`: Bridging Python Agents to Humanoid Robot Controllers

## Defining the Robot's Body: URDF

To control a robot, especially a complex humanoid, we first need a precise description of its physical structure. This is where **URDF (Unified Robot Description Format)** comes in. URDF is an XML format used in ROS to describe all aspects of a robot's kinematics (how its parts move) and dynamics (how forces affect its motion).

A URDF file defines:
*   **Links**: The rigid bodies of the robot (e.g., torso, upper arm, forearm, hand).
*   **Joints**: The connections between links, specifying their type (revolute, prismatic, fixed) and motion limits.
*   **Visual Properties**: The CAD models, colors, and textures that define how the robot looks.
*   **Collision Properties**: Simplified shapes used for collision detection.
*   **Inertial Properties**: Mass, center of mass, and inertia tensors, crucial for physics simulations.

### Why URDF for Humanoids?

For humanoid robots, URDF is invaluable. It allows developers to:
*   **Model complex anatomies**: Accurately represent the many links and joints that make up a humanoid form.
*   **Perform kinematics and dynamics calculations**: Essential for controlling posture, balance, and movement.
*   **Visualize the robot**: Display the robot in simulation environments (like Gazebo) or Rviz (ROS Visualization tool).
*   **Share robot models**: URDF is a standard, making it easy to share and reuse robot descriptions across different projects and research groups.

## Controlling Joints: From Python to Robot Motion with `rclpy`

Once a humanoid robot's structure is defined using URDF, the next step is to control its movement programmatically. In ROS 2, `rclpy` (the Python client library) provides the interface to send commands to the robot's joints, effectively bringing the URDF description to life.

Typically, a robot's joints are controlled by publishing messages to specific ROS 2 topics. For instance, a common approach is to use the `JointState` message type or a custom message for `JointCommand` to specify target positions, velocities, or efforts for each joint.

### `rclpy` Example: Publishing Joint Commands

Let's consider a simplified scenario where we want to control a specific joint (e.g., a shoulder joint) of a humanoid robot. Assume the robot's low-level controller is subscribed to a `/joint_commands` topic, expecting a `Float32` message for a single joint's target angle.

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import Float32
import time

class HumanoidJointController(Node):
    def __init__(self):
        super().__init__('humanoid_joint_controller')
        self.publisher_ = self.create_publisher(Float32, '/shoulder_joint_command', 10)
        self.get_logger().info('Humanoid Joint Controller Node started.')

    def send_joint_command(self, angle):
        msg = Float32()
        msg.data = angle
        self.publisher_.publish(msg)
        self.get_logger().info(f'Sending command for shoulder joint: {angle} radians')

def main(args=None):
    rclpy.init(args=args)
    controller_node = HumanoidJointController()

    try:
        # Example: Move shoulder joint from 0 to 1.5 radians and back
        target_angle = 0.0
        while rclpy.ok():
            controller_node.send_joint_command(target_angle)
            time.sleep(2) # Wait for 2 seconds

            if target_angle == 0.0:
                target_angle = 1.5
            else:
                target_angle = 0.0

    except KeyboardInterrupt:
        pass
    finally:
        controller_node.destroy_node()
        rclpy.shutdown()

if __name__ == '__main__':
    main()
```

In this example:
1.  We create a `HumanoidJointController` node that publishes `Float32` messages to the `/shoulder_joint_command` topic.
2.  The `send_joint_command` method encapsulates the logic for creating and publishing the message.
3.  The `main` function demonstrates a simple loop that alternates the target angle, simulating basic joint movement.

This code snippet illustrates how a Python-based agent (running as a ROS 2 node) can send high-level commands to control the joints of a humanoid robot, whose physical limits and structure are defined by its URDF.

## Bridging the Gap

By combining the structural definition of URDF with the programmatic control capabilities of `rclpy`, AI agents can effectively "understand" and "manipulate" the complex physical reality of humanoid robots. This foundation is critical for developing advanced behaviors like grasping, walking, and human-robot interaction, which we will explore in subsequent modules.
