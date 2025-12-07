# 2. ROS 2 Nodes, Topics, and Services for Humanoid Control

## The Language of the Robot Nervous System

In the previous chapter, we established ROS 2 as the nervous system for robots. Now, let's explore the fundamental building blocks of communication within this system: **Nodes**, **Topics**, and **Services**. These concepts form the vocabulary and grammar that allow different parts of a robot's "brain" and "body" to interact seamlessly.

## Nodes: The Organs of Computation

A **node** in ROS 2 is essentially an executable process that performs computation. Think of nodes as individual organs in the robot's nervous system—each with a specific function. For example, a robot might have:
*   A camera node that captures images.
*   A motor control node that sends commands to actuators.
*   A navigation node that calculates paths.
*   A perception node that processes sensor data.

Nodes are designed to be modular and reusable. A single robot application is typically composed of many nodes working together.

### `rclpy` Example: Creating a Simple Node

Here's how you might create a basic ROS 2 node in Python using `rclpy`:

```python
import rclpy
from rclpy.node import Node

class MinimalPublisher(Node):

    def __init__(self):
        super().__init__('minimal_publisher')
        # Node initialization logic here

def main(args=None):
    rclpy.init(args=args)
    minimal_publisher = MinimalPublisher()
    rclpy.spin(minimal_publisher) # Keep node alive
    minimal_publisher.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```
In this example, `MinimalPublisher` inherits from `rclpy.node.Node`, making it a ROS 2 node. The `super().__init__('minimal_publisher')` line gives the node its name.

## Topics: The Continuous Flow of Sensory Information

**Topics** are the most common way for nodes to exchange data asynchronously and continuously. Imagine topics as the sensory nerves carrying constant streams of information (e.g., visual input, joint states, force feedback) from one part of the robot to another.

*   A node **publishes** data to a topic.
*   Other nodes **subscribe** to that topic to receive the data.

This forms a many-to-many communication pattern: one publisher can send data to multiple subscribers, and one subscriber can receive data from multiple publishers (though typically, a single topic has a single conceptual publisher for consistent data streams). Data published on a topic has a specific message type, ensuring that publishers and subscribers understand the format.

### `rclpy` Example: Publishing and Subscribing

```python
# Publisher Node (e.g., a simple joint state publisher)
import rclpy
from rclpy.node import Node
from std_msgs.msg import Float32

class JointStatePublisher(Node):
    def __init__(self):
        super().__init__('joint_state_publisher')
        self.publisher_ = self.create_publisher(Float32, 'joint_angle', 10)
        timer_period = 0.5  # seconds
        self.timer = self.create_timer(timer_period, self.timer_callback)
        self.i = 0.0

    def timer_callback(self):
        msg = Float32()
        msg.data = self.i
        self.publisher_.publish(msg)
        self.get_logger().info(f'Publishing: "{msg.data}"')
        self.i += 0.1

def main_publisher(args=None):
    rclpy.init(args=args)
    node = JointStatePublisher()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()

# Subscriber Node (e.g., a simple joint state listener)
import rclpy
from rclpy.node import Node
from std_msgs.msg import Float32

class JointStateSubscriber(Node):
    def __init__(self):
        super().__init__('joint_state_subscriber')
        self.subscription = self.create_subscription(
            Float32,
            'joint_angle',
            self.listener_callback,
            10)
        self.subscription  # prevent unused variable warning

    def listener_callback(self, msg):
        self.get_logger().info(f'I heard: "{msg.data}"')

def main_subscriber(args=None):
    rclpy.init(args=args)
    node = JointStateSubscriber()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    # You would typically run these in separate terminals
    # For demonstration, you can comment one out and run the other
    # main_publisher()
    # main_subscriber()
    print("Run main_publisher() and main_subscriber() in separate processes/terminals.")
```
The `create_publisher` and `create_subscription` methods are used to set up topic communication. `std_msgs.msg.Float32` is a standard ROS 2 message type for single floating-point numbers.

## Services: The Request-Response System

**Services** are used for synchronous request-response communication between nodes. Unlike topics, which are continuous streams, services are for single, discrete interactions. Think of services as the robot's reflexes or specific queries:
*   "What is the current temperature?" (Request) → "25 degrees Celsius" (Response).
*   "Turn on the lights" (Request) → (Lights turn on) → "Lights are on" (Response).
*   "Calculate inverse kinematics for joint position X" (Request) → (Calculated joint angles) (Response).

A node **provides** a service, and other nodes **call** or **request** that service. A service definition includes both a request message type and a response message type.

### `rclpy` Example: Creating and Calling a Service

```python
# Service Server (e.g., a simple adder service)
import rclpy
from rclpy.node import Node
from example_interfaces.srv import AddTwoInts # A standard service type

class MinimalService(Node):
    def __init__(self):
        super().__init__('minimal_service')
        self.srv = self.create_service(AddTwoInts, 'add_two_ints', self.add_two_ints_callback)
        self.get_logger().info('AddTwoInts Service is ready.')

    def add_two_ints_callback(self, request, response):
        response.sum = request.a + request.b
        self.get_logger().info(f'Incoming request: a={request.a}, b={request.b} -> sum={response.sum}')
        return response

def main_service_server(args=None):
    rclpy.init(args=args)
    node = MinimalService()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()

# Service Client (e.g., calling the adder service)
import sys
import rclpy
from rclpy.node import Node
from example_interfaces.srv import AddTwoInts

class MinimalClientAsync(Node):
    def __init__(self):
        super().__init__('minimal_client_async')
        self.cli = self.create_client(AddTwoInts, 'add_two_ints')
        while not self.cli.wait_for_service(timeout_sec=1.0):
            self.get_logger().info('service not available, waiting again...')
        self.req = AddTwoInts.Request()

    def send_request(self, a, b):
        self.req.a = a
        self.req.b = b
        self.future = self.cli.call_async(self.req)
        rclpy.spin_until_future_complete(self, self.future)
        return self.future.result()

def main_service_client(args=None):
    rclpy.init(args=args)
    minimal_client = MinimalClientAsync()
    response = minimal_client.send_request(int(sys.argv[1]), int(sys.argv[2]))
    minimal_client.get_logger().info(
        f'Result of add_two_ints: for {sys.argv[1]} + {sys.argv[2]} = {response.sum}')
    minimal_client.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    # You would typically run these in separate terminals
    # For demonstration, you can comment one out and run the other
    # main_service_server()
    # main_service_client()
    print("Run main_service_server() in one terminal and main_service_client() in another (with arguments).")
```
The `create_service` and `create_client` methods are used for service communication. `example_interfaces.srv.AddTwoInts` defines the structure for the request (two integers `a` and `b`) and the response (an integer `sum`).

## Summary

Nodes, topics, and services are the core communication primitives in ROS 2. Understanding how to create nodes and utilize topics for continuous data flow and services for explicit request-response interactions is fundamental to building any ROS 2-based robotic system, especially for the complex needs of humanoid robots.
