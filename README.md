# ROS 2 Communication Demo

A simple ROS 2 Jazzy Python package demonstrating the core communication mechanisms in ROS 2.

## Features

- Publisher Node
- Subscriber Node
- Topic Communication
- Service Server
- Add Two Integers Service

## Technologies Used

- ROS 2 Jazzy
- Python (rclpy)
- Ubuntu 24.04

## Package Structure

```
demo_py/
│── publisher.py
│── subscriber.py
│── service_server.py
```

## Build

```bash
source /opt/ros/jazzy/setup.bash

cd ~/ros2_ws

colcon build

source install/setup.bash
```

## Run Publisher

```bash
ros2 run demo_py publisher
```

## Run Subscriber

```bash
ros2 run demo_py subscriber
```

## Run Service Server

```bash
ros2 run demo_py service_server
```

## Call Service

```bash
ros2 service call /add_two_ints example_interfaces/srv/AddTwoInts "{a:10, b:20}"
```

## Concepts Demonstrated

- Nodes
- Topics
- Services
- Publisher/Subscriber Communication

## Author

Gaurav
