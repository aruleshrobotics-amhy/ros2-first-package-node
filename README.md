# 🚀 ROS 2 Beginner Guide --- Creating Your First Package & Node (Python)

This guide walks you step-by-step through creating your first ROS 2
package and node using Python.

------------------------------------------------------------------------

# 📦 What Is a ROS 2 Package?

In ROS 2, everything lives inside a **package**.

Think of a package as a **mini project folder** that contains: - Your
executable programs (nodes) - Configuration files - Dependencies -
Metadata

It helps ROS understand: - What your project needs - How to build it -
How to run it

------------------------------------------------------------------------

# 🏗 Step 1 --- Create a Workspace (If Not Already Created)

``` bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src
```

A workspace is the main development environment for ROS 2.

------------------------------------------------------------------------

# 🧱 Step 2 --- Create Your First Package

Inside `~/ros2_ws/src`, run:

``` bash
ros2 pkg create --build-type ament_python my_first_package
```

This creates:

    my_first_package/
     ├── package.xml
     ├── setup.py
     ├── setup.cfg
     ├── resource/
     └── my_first_package/
          └── __init__.py

## 📂 File Explanations

  File           Purpose
  
  -------------- ----------------------------

  package.xml    Lists dependencies

  setup.py       Defines executable nodes

  setup.cfg      Python setup configuration

  resource/      ROS metadata

  inner folder   Where your Python nodes go


------------------------------------------------------------------------

# ✍️ Step 3 --- Create Your First Node

Go inside:

``` bash
cd my_first_package/my_first_package
touch my_first_node.py
```

Open and paste:

``` python
import rclpy
from rclpy.node import Node

class MyFirstNode(Node):

    def __init__(self):
        super().__init__('my_first_node')
        self.get_logger().info("Hello! My first ROS 2 node is running!")

def main(args=None):
    rclpy.init(args=args)
    node = MyFirstNode()
    rclpy.spin(node)
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

------------------------------------------------------------------------

# 🧠 Code Explanation

-   `import rclpy` → ROS 2 Python library\
-   `class MyFirstNode(Node)` → Creates a node\
-   `super().__init__()` → Names the node\
-   `get_logger().info()` → Prints ROS-style log message\
-   `rclpy.spin()` → Keeps node alive

This is the **minimum working ROS 2 node**.

------------------------------------------------------------------------

# 🔧 Step 4 --- Make It Executable

Edit `setup.py` and modify the `entry_points` section:

``` python
entry_points={
    'console_scripts': [
        'my_first_node = my_first_package.my_first_node:main',
    ],
},
```

This tells ROS how to run your node.

------------------------------------------------------------------------

# 🏗 Step 5 --- Build the Package

Go to workspace root:

``` bash
cd ~/ros2_ws
colcon build
```

Then source it:

``` bash
source install/setup.bash
```

------------------------------------------------------------------------

# 🚀 Step 6 --- Run Your Node

``` bash
ros2 run my_first_package my_first_node
```

If successful, you will see:

    [INFO] Hello! My first ROS 2 node is running!

🎉 You just created a real ROS 2 node!

------------------------------------------------------------------------

# ⏱ Step 7 --- Using Timers (Print Every 2 Seconds)

Instead of printing once, we use a timer.

Replace your node code with:

``` python
import rclpy
from rclpy.node import Node

class MyFirstNode(Node):

    def __init__(self):
        super().__init__('my_first_node')

        # Create timer that runs every 2 seconds
        self.timer = self.create_timer(2.0, self.timer_callback)

    def timer_callback(self):
        self.get_logger().info("Hello! My first ROS 2 node is running!")

def main(args=None):
    rclpy.init(args=args)
    node = MyFirstNode()
    rclpy.spin(node)
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

------------------------------------------------------------------------

# 🧠 Timer Explanation

-   `create_timer(2.0, callback)` → Runs every 2 seconds\
-   `timer_callback()` → Function that repeats\
-   `self.timer =` → Prevents garbage collection

ROS 2 nodes are **event-driven**.\
Timers allow periodic execution like control loops.

------------------------------------------------------------------------

# 💡 Why Timers Matter in Robotics

Timers are used for: - Publishing sensor data - Sending velocity
commands - Running control loops - Monitoring system health

This concept is fundamental in robotics systems.

------------------------------------------------------------------------

# 🏁 Final Checklist

✅ Package created\
✅ Node written\
✅ entry_points configured\
✅ Built successfully\
✅ Node runs\
✅ Timer works

------------------------------------------------------------------------

# 🔥 Next Level

Next step: Publisher & Subscriber\
This is where real communication begins in ROS 2.
