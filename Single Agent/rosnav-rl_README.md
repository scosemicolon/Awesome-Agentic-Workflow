<!-- Original Repository Metadata
Repository: rosnav-rl
URL: https://github.com/Arena-Rosnav/rosnav-rl
Stars: 52
Language: Python
Description: Build better navigation agents, faster. RosNav-RL is a modular DRL framework for ROS 2 with a pluggable architecture, allowing you to switch between RL backends like Stable-Baselines3 and DreamerV3 to accelerate research and deployment.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 06:58:30
-->

# Rosna - ROSNavigation (0 stars)

## 🌐 Repository Link  
https:// github.com/Area-Rosna/rosnav-r1

## ✅ Category  
**Primary category**: Reinforcement Learning  
- Systems using reinforcement learning techniques for decision-making  
**All relevant categories**: Reinforce Learning, Robotics, ROS Integration  

## 📘 Description  
Rosnav-RL is a ROS-based navigation package that provides pre-trained neural networks for collision-avoidance tasks. It includes infrastructure to run these networks within a ROS environment, specifically tailored for the arena-rosna environment. This package supports both robot-specific and unified architectures for different types of robots, enabling flexible deployment across various robotic platforms. The package features space encodings and managers to handle observations and actions efficiently.

## 🧾 Paper Source  
No paper sources or academic references were explicitly mentioned in the README.

## 🔍 Method/ Approach  
Rosna-RL employs reinforcement learning to enable autonomous navigation in dynamic environments. The system uses two main architectures:

1. **Robot-Specific Architecture**:  
   - Each robot has its own neural network tailored to its unique observation and action spaces.  
   ```python
   # Example observation structure
   <current_laserscan>, <distance_to_goal, angle_to_goal>, [<last_x_velocity, last_Y_velocity, angular_velocity]>
   ```
   - Action space varies depending on whether the robot supports holonomic movement (three dimensions) or not (two dimensions).

2. **UnifiedArchitecture**:  
    - A single model capable of running on multiple robots through encoding mechanisms.  
    ```python  
    # Example unified observation structure  
    <encoded_laserscans>, <angle_to_goal_distance>, <previous_actions>, <velocity_limits>, <radius>
    ```
    - Action output is standardized to a 3-element array within [-1; 1] range.

The package includes **Space Encoders** and **Space Managers**, which facilitate the transformation of raw sensor data into suitable input formats for the neural networks.

## 💡 How toUse  
### Installation & Setup  
1. Clone the repository:  
```bash
git clone https:// github .com /Arena-Ros nav/rosnav -rl
```

2. Ensure you have ROS installed along with dependencies like Gazebo and other required packages.

3. Install additional libraries such as NumPy, PyTorch, etc., if not already present.

4. Navigate to the directory and build the package using catkin tools:
```bash  
cd rosnav- rl  
catkin_make  
source devel/setup.bash  
```

5. Launch the simulation environment:
``` bash
roslaunch arena_rosnav arena.launch
```
6. Run the Rosnav package:
``` Bash
rosrun rosnav_rosnav rosnav_node.py
``

### Usage Examples  
- To use the robot-specific architecture, configure the `encoder` parameter to `"RobotSpecificEncod er"` in the launch file or configuration script.
- For the unified approach, set the `encoding` parameter accordingly.

## ⚙️ Citation  
No citation information was provided in the repository.