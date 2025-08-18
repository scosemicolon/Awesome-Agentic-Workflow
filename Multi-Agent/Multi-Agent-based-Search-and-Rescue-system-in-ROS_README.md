<!-- Original Repository Metadata
Repository: Multi-Agent-based-Search-and-Rescue-system-in-ROS
URL: https://github.com/naitri/Multi-Agent-based-Search-and-Rescue-system-in-ROS
Stars: 8
Language: C++
Description: Multi-Agent Search and Rescue Robot in ROS
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 23:52:24
-->

# Multi Agent-based Search-and- Rescue System in ROS (0 stars)

## 🌐 Repository Link  
https:// github.com/nai tri/Multi -Agent -based -Search -and -Rescue -system -in -ROS  

## 🧩 Category  
**Primary category: Multi-Agents**  
- Multi-Agent systems with coordinated agents performing tasks collaboratively  
- **Key evidence**: The project title explicitly mentions "Multi-Agent" and focuses on collaborative search and recovery operations using multiple robotic units.  

## ✍️ Description  
This project implements a **multi-agent-based search and-rescue system** designed to operate in hazardous environments. It aims to assist firefighters by detecting humans through advanced perception modules and guiding them to safe exits. The system integrates several technologies such as **LiDAR**, **RGB cameras**, and **ROS/Gazebo simulations** to enable autonomous navigation and real-time decision-making. The project includes simulation setups, UML diagrams, and developer-level documentation. Visual aids such as GIFs and maps are included to illustrate the system's functionality and performance.  

The system uses **Move_base** for path planning, **Acme Robotics' human detection module** for identifying targets, and **Gazebo** for testing and simulation. It supports scalability to accommodate multiple robots depending on environmental conditions.  

---

## 📘 Paper Source  
No paper sources or academic references were mentioned in the README.  

---  

## 🔍 Method / Approach  
The system employs a **distributed multi-agent architecture** where individual agents perform specific roles such as human detection, navigation, and obstacle avoidance. Key components include:  

- **Human Detection Module**: Utilizes computer vision techniques via RGB cameras and possibly machine learning models to identify individuals in the scene.  
- Navigation: Implements **move_base** with **LiDar** for dynamic object avoidance and path planning.  
  - Uses **ROS** for communication between nodes.  
    - Includes **Gazebosimulations** for environment modeling and testing.  
      - A custom Gazeboo world is created to replicate disaster scenarios.  
        - Binary occupancy grids are generated and displayed in **RVIZ** for visualization.  
          - Map data is stored and accessible for further processing.  
            - Static code analysis tools like **CppCheck** and **Cppllint** ensure code quality.  
              - Agile development practices are followed, with sprint planning and task management documented in Google Sheets and Docs.  

Overall, the system combines **perception**, **navigation**, and simulation to achieve efficient search and retrieval in complex environments.  

---
## 🛠️ How to use  
To set up and run the system, follow these steps:  

### 1. Install Dependencies  
Run the following command to install required packages:  
```bash
bash ros_ requirements.bash  
run requirements .sh  
```  

### Step-by-step Setup:  
#### 1) Clone the Repository  
Navigate to your workspace directory and clone the repository:  
```
mkdir -p ~/finderbot_ws src  
cd finder bot_ws /src  
git clone https:// github .com/nait ri/project_finder  
```  
Ensure you have **ROS Noetic** installed and properly configured.  

#### 2) Build the Workspace  
After cloning, build the workspace using catkin:  
`catkin_make`  

#### Run the Simulation  
Launch the Gazeboy simulation with the custom environment:  
- Start Gazeboom: `roslaunch project_finder gazebo.launch`  
- View the RVIZ map: `rosrun rviz rviz`  

For more details, refer to the **developer documentation** and the **Agile process spreadsheet** linked in the repository.  

### Usage Examples:  
Once running, the robot should autonomously navigate the environment, detect humans, and guide them toward the nearest exit. You can monitor its behavior in **GZ** and visualize the map in **rviz**.  

Note: Ensure all dependencies are correctly installed and the workspace is built successfully before launching the simulation.  

----  
## 🎯 Citation  
No citation information or BibTeX entry was provided in the project.  

-----  
## ✅ Summary  
This repository presents a **research-oriented multi-agent search and resuce system** implemented within the **ROS framework**. It leverages **computer vision**, **LiDaR**, and advanced robotics tools to support emergency response in hazardous settings. The implementation includes **simulation capabilities**, **code quality checks**, and agile development practices, making it suitable for both educational and applied robotics projects.