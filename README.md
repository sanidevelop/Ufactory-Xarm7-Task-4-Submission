# 🤖 UFactory Xarm7 – URDF Description

This project contains the **URDF model** of the **UFactory Xarm7**, a 7-axis collaborative robot arm built for flexibility, precision, and research applications.

---

## 🧠 Overview

The robotic arm was broken down into multiple **links** and designed using a **CAD SOFTWARE**, after which each part was exported as a `.stl` mesh file.  
These meshes were then combined in a **URDF (Unified Robot Description Format)** file to recreate the full robot structure inside ROS 2.

---

## 🧰 Tools Used

- ROS 2 (Humble)  
- RViz (for visualization)  
- CMake & XML (for building and defining the model)  
- Visual Studio Code (for editing and debugging)

---

## 🚀 How to View in RViz

1. Make sure **ROS 2** and **RViz** are installed.  
2. Clone this package into your workspace and build:

   ```bash
   colcon build
   source install/setup.bash
   ```
3. Launch the model in RViz:
   ```bash
   ros2 launch urdf_tutorial display.launch.py model:=$PWD/xarm7_description/urdf/xarm7.urdf
   ```
## ✅ Result
If everything is set up correctly, the Xarm7 model will appear in RViz with all its links and joints loaded.

Final Result:
![alt text](ufactory-xarm7/final_result/1.png)