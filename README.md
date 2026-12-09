# Learn ROS 2

Personal notes for learning ROS 2 Humble, with Python and C++ examples.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Creating a Workspace](#creating-a-workspace)
- [Creating a Package](#creating-a-package)
- [Nodes](#nodes)
- [Topics](#topics)
- [Services](#services)
- [Interfaces](#interfaces)
- [Creating a Custom Interface](#creating-a-custom-interface)
- [Using Custom Interfaces](#using-custom-interfaces)
- [Parameters](#parameters)

## Prerequisites

This repository assumes:

- ROS 2 Humble is installed.
- The ROS 2 environment is configured in the terminal.
- `colcon` is available for building workspace packages.

```bash
source /opt/ros/humble/setup.bash
```

## Creating a Workspace

A workspace contains the packages for a ROS 2 project.

Create the workspace and its source directory:

```bash
mkdir -p ros2_ws/src
cd ros2_ws
```

Build all packages in the workspace:

```bash
colcon build
```

Source the workspace environment after building:

```bash
source install/setup.bash
```

## Creating a Package

Navigate to the `src` directory of the workspace before creating a package:

```bash
cd ros2_ws/src
```

### Python Package

Python packages use `ament_python`:

```bash
ros2 pkg create package_name \
  --build-type ament_python \
  --dependencies rclpy
```

### C++ Package

C++ packages use `ament_cmake`:

```bash
ros2 pkg create package_name \
  --build-type ament_cmake \
  --dependencies rclcpp
```

## Nodes

A node is an executable subpart of a ROS 2 application with a single purpose. An application usually contains several nodes, and those nodes are organized into packages.

Nodes communicate through mechanisms such as:

- Topics
- Services
- Parameters
- Actions

Run a node with `ros2 run`:

```bash
ros2 run package_name executable_name
```

For example:

```bash
ros2 run my_python_pkg py_node
```

### Renaming a Node at Runtime

Use `--ros-args` to remap the node name. This allows multiple instances of the same executable to run safely:

```bash
ros2 run my_python_pkg py_node \
  --ros-args --remap __node:=new_py_node
```

## Topics

A topic is a named bus over which nodes exchange messages. Topics are commonly used for continuous data streams and enable unidirectional publisher/subscriber communication.

Publishers and subscribers must use the same:

- Topic name
- Message type

### Remapping a Topic at Runtime

```bash
ros2 run package_name executable_name \
  --ros-args --remap topic_name:=new_topic_name
```

For example:

```bash
ros2 run my_python_pkg robot_news_station \
  --ros-args --remap robot_news:=news_station
```

When a topic is remapped, all publisher and subscriber nodes that need to communicate must use the same remapped name.

## Services

A service provides request/response communication between nodes:

- A service server handles requests and returns responses.
- One service server exists for a specific service name.
- Multiple clients may call the same service.
- Calls may be handled synchronously or asynchronously.

A service is defined by:

- A service name
- A request message type
- A response message type

### Python Service Server

```python
from rclpy.node import Node

node = Node("node_name")
server = node.create_service(srv_type, srv_name, callback)
```

### Python Service Client

```python
from rclpy.node import Node

node = Node("node_name")
client = node.create_client(srv_type, srv_name)

# request = ...

future = client.call_async(request)
rclpy.spin_until_future_complete(node, future)
```

### Remapping a Service at Runtime

```bash
ros2 run package_name executable_name \
  --ros-args --remap service_name:=new_service_name
```

For example:

```bash
ros2 run my_cpp_pkg add_two_ints_server \
  --ros-args --remap add_two_ints:=new_name
```

## Interfaces

Interfaces define the data structures and communication contracts used by ROS 2 nodes. They are described with Interface Definition Language (IDL) files:

- `.msg` files define topic messages.
- `.srv` files define service requests and responses.
- `.action` files define actions.

ROS 2 uses interface definitions to generate compatible code in supported languages.

### Topic Interface

A topic has a name and a message definition:

```text
Topic name: /number_count
Message type: example_interfaces/msg/Int64
```

### Service Interface

A service has a name and a service definition:

```text
Service name: /reset_number_count
Service type: example_interfaces/srv/SetBool
```

Topics and services define communication channels, while interfaces define the content exchanged through those channels.

## Creating a Custom Interface

Custom interfaces are commonly stored in a separate interface package.

### 1. Create the Interface Package

```bash
ros2 pkg create my_robot_interfaces
```

Remove the generated `include/` and `src/` directories because an interface-only package does not need them. Then create `msg/` and `srv/` directories.

The resulting structure can look like this:

```text
my_robot_interfaces/
├── msg/
│   ├── MessageInterface1.msg
│   └── MessageInterface2.msg
├── srv/
│   ├── ServiceInterface1.srv
│   └── ServiceInterface2.srv
├── CMakeLists.txt
└── package.xml
```

### 2. Configure `CMakeLists.txt`

Find `rosidl_default_generators` and list every custom interface:

```cmake
find_package(rosidl_default_generators REQUIRED)

rosidl_generate_interfaces(${PROJECT_NAME}
  "msg/MessageInterface1.msg"
  "msg/MessageInterface2.msg"
  "srv/ServiceInterface1.srv"
  "srv/ServiceInterface2.srv"
)

ament_export_dependencies(rosidl_default_runtime)
```

### 3. Configure `package.xml`

Add the interface-generation build tool and runtime dependencies:

```xml
<buildtool_depend>rosidl_default_generators</buildtool_depend>
<exec_depend>rosidl_default_runtime</exec_depend>
<member_of_group>rosidl_interface_packages</member_of_group>
```

### 4. Build the Interface Package

From the workspace directory:

```bash
colcon build --packages-select my_robot_interfaces
source install/setup.bash
```

## Using Custom Interfaces

### Python

Import a custom message:

```python
from my_robot_interfaces.msg import MessageInterface1
```

Import a custom service:

```python
from my_robot_interfaces.srv import ServiceInterface1
```

Add the interface package dependency to `package.xml`:

```xml
<depend>my_robot_interfaces</depend>
```

### C++

Include a custom message:

```cpp
#include "my_robot_interfaces/msg/MessageInterface2.hpp"
```

Include a custom service:

```cpp
#include "my_robot_interfaces/srv/ServiceInterface2.hpp"
```

Add the interface package dependency to `package.xml`:

```xml
<depend>my_robot_interfaces</depend>
```

Add the interface package to `CMakeLists.txt`:

```cmake
find_package(my_robot_interfaces REQUIRED)
```

Also add `my_robot_interfaces` to the executable's `ament_target_dependencies` call.

## Parameters
- Parameters provide configurable settings for a node. Each has a name and a data type.
- Parameters belong to a specific node. Their values can be provided at startup or changed while the node is running.
- Declare a parameter by specifying its name and default value:

  **Python**

  ```python
  self.declare_parameter("parameter_name", default_value)
  ```

  **C++**

  ```cpp
  this->declare_parameter("parameter_name", default_value)
  ```

- For example, declare a `speed` parameter with a floating-point default value measured in meters per second (m/s):

  **Python**

  ```python
  self.declare_parameter("speed", 0.0)
  ```

  **C++**

  ```cpp
  this->declare_parameter("speed", 0.0)
  ```

- Read the current value of `speed`:

  **Python**

  ```python
  self.speed = self.get_parameter("speed").value
  ```

  **C++**

  ```cpp
  double speed = this->get_parameter("speed").as_double();
  ```

- Set `speed` to 1.5 m/s when running the node. The parameter name must match one declared by the node:

  ```bash
  ros2 run my_pkg my_node --ros-args -p speed:=1.5
  ```