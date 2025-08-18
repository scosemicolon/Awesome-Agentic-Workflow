<!-- Original Repository Metadata
Repository: ROS2_MultiAgent_MultiLevel-PathPlanning
URL: https://github.com/N4SK4R/ROS2_MultiAgent_MultiLevel-PathPlanning
Stars: 7
Language: C++
Description: Multi-agent path planning system using the (ROS2) framework  for efficient coordination using PID controllers in a multi-level environment
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Multi-Agent, Orchestrated
Summarized on: 2025-08-02 00:41:18
-->

# Robot Operating-System Path Planning (0⭐)

## 🌐 Repository Link  
https:// github.com/N5SK4N/ROS1_MultiRobot_PathPlanning

Wait, there seems to be a discrepancy here. The repository name is `ROS2-MultiAgent-MultiLevel-pathPlanning`, but the link provided points to `N4SKAR/ROS-2-MultAgent-Multilevel-Pathplanning`. I'll proceed with the correct repository metadata provided.

## 🧩 Category  
**Primary category: Planning and Reasoning**  
- Systems that focus on planning and reasoning capabilities  
- **Key evidence**: The project involves multi-agent systems performing path planning in a complex environment  

- **Other relevant categories**:
  - **Multi-Agent**: The system includes multiple autonomous entities interacting within a shared space.
  - *Orchestrated*: The use of centralized coordination mechanisms (like a central coordinator updating the global map) suggests orchestrated behavior among agents.

## ✍️ Description  
This repository implements a multi-level path planning solution using the ROS2 framework. It enables real-time coordination between autonomous agents in a multi-layered environment through two primary communication paradigms: publisher-subscribers and server-clients. The project provides a basic simulation environment where agents can broadcast their positions and request paths for scheduled tasks. A visualization tool (RViz) is included to display a 2D grid and agent markers. The implementation demonstrates the integration of ROS2's communication models for distributed control and coordination.

## 💡 Method/Architecture  
The system employs a hybrid communication model combining **publisher-subscriber** and **server-client** paradigmes to facilitate interaction between agents and a central coordination node. Key components include:

- **Central Coordinator**: Maintains a global state of the environment by receiving position updates from agents via the publisher-subscription model.
- **Agents**: Request paths for tasks using the server-client model, sending goals to a central service.
- ROS2 Package Structure: Packages organize nodes, services, and configurations, enabling modular development and deployment.
- Visualization: RViz is used to visualize the environment and agent movements, providing a graphical interface for debugging and monitoring.

## 🔧 How to Set Up and Run  
1. Create a workspace directory:
   ```bash
   mkdir ros2_workspace
   cd ros2 Workspace
   ```

2. Create the source folder:
   ```
   mkdir src && cd src
   ```
   
3. Clone the repository:
   `git clone https:// github .com/N4 SK4R /ROS2 _MultiAgent _MultiLevel -PathPlanning`

4. Build the workspace:
   ````bash
    colcon build --symlink-install
   ````
   
5. Launch the visualization:
   `
   ros2 launch rvis_marker display_rviz.launch.py
   `

6. Start the agent service:
   $
   ros 2 run agen t service_test
   $

7. Update agent goal:
   $$
   ros service call update_goal my_rob ot_interfaces/serv/UpdateGo al "goal_pos e:"
   ``````
   With the specified position and orientation values.

## ⚙️ Additional Notes  
- The project was tested on **Ubuntu 21.10** with **ROS2 Hummel**, though the documentation may need verification due to potential version mismatches.
- The repository includes image attachments that provide visual context for the simulation setup and agent behavior.

## ❓ Citation  
No citation information or academic attribution details were found in the repository.