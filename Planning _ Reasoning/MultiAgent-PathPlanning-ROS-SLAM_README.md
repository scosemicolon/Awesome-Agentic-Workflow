<!-- Original Repository Metadata
Repository: MultiAgent-PathPlanning-ROS-SLAM
URL: https://github.com/srijanpal07/MultiAgent-PathPlanning-ROS-SLAM
Stars: 7
Language: Python
Description: ROS-based multi-agent system for path planning and LiDAR SLAM mapping in dynamic environments.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Autonomous, Multi-Agent
Summarized on: 2025-08-02 00:33:10
-->

# Multi Agent Path Planning with ROS and SLAM (MultiAgent-ROS) (0 stars)

## 🌐 Repository Link  
https:// github.com/s rijanpal 07 / MultiAgent - PathPlanning - ROS - SLAM  

## 🧩 Category  
**Primary category: Planning and Reasoning**  
- Systems that focus on planning and reasoning capabilities  
- ** Evidence:** Keywords such as *planning*, *path planning*, and *navigation* indicate a strong focus on algorithmic decision-making processes  
- Additional relevant categories: **Autonomous**, **Multi-Agent**

## 📘 Description  
This repository implements a **multi-agent system** for **autonomous navigation** in **unknown environments** using **ROS (Robot Operating System)** and **SLAM (Simultaneous Localization and Mapping)**. The project explores various **path planning algorithms** like **A***, **Dijkstra's**, and **RRT*** to enable **Turtlebot robots** to navigate dynamically changing terrains while avoiding both **static and dynamic obstructions**. It also includes a **centralized communication framework** that integrates **LiDAR-based SLAM** data for environment mapping and collaborative exploration. Two key visualizations show single-robot and multi-robot path planning results using **Rapidly-exploring Random Trees (RRT*)**.

## 🖋️ Paper Source  
No paper sources or academic references were explicitly mentioned in the README or repository content.

## 🔍 Method/ Approach  
The project employs **ROS-based systems** to simulate and implement **multi-robot autonomous navigation**. Key components include:

- **Path Planning Algorithms**: Implementation of **A***, **Dijkstras**, and advanced **R* Tree variants (R* and R* Star)** for efficient route generation.
- **SL AM Integration**: Utilizes **Li DAR sensor data** for real-time mapping and localization within unknown environments.
- Communication Strategy: Implements a ** centralized coordination mechanism** where multiple agents share **SLA M maps** and **path plans** to avoid collisions and optimize coverage during exploration.
- Simulation Environment: Likely uses **Gazebo** or similar tools for testing multi- robot interactions and path execution in simulated spaces.

## 💡 How to use  
To use this repository, follow these general steps:

1. **Clone the Repository**:
   ```bash
   git clone https:// github .com / srij anpal  0 7 / Mult iAgent - P athPlanning - RO S - SL AM
   ```

2. **Install Dependencies**:
    Ensure you have **ROS** installed along with required packages such as `turtlebot`, `slam_gmapping`, and `move_base`.

3. **Launch Simulation**:
     Run simulation scripts to bring up the **multiagent system** in a virtual environment:
     ```bash 
     roslaunch multi_agent_path_planning.launch
     ```

4. **Run Path Planning**:
      Execute individual path planning nodes using:
      ```bash  
      rosrun path_planner rrt_star_planner.py
      ```

5. **Visualize Results**:
       Use **RViz** to visualize the **SL A M map**, **path trajectories**, and agent positions.

## ✅ Citation  
No citation information was provided in the repository. For academic credit, consider citing the **advisor** (Prof. Maria Gi ni) or referencing the **course** (ROB59 94 - Robotics Directed Resear ch).