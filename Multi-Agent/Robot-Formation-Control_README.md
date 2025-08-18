<!-- Original Repository Metadata
Repository: Robot-Formation-Control
URL: https://github.com/LorenzoBalandi/Robot-Formation-Control
Stars: 42
Language: Python
Description: Formation control for a multi-agent system in a bidimensional space. Various types of formations available. Implementation in ROS2 Foxy.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous
Summarized on: 2025-08-01 08:15:07
-->

# Robot Formation Control (0 stars)

## 🌐 Repository Link  
https://www.github.com/L Lorenzobalandi/Robot-Formation_Control

## 💡 Category  
**Primary category: Multi-agent**  
- Multi-Agent systems with coordinated behavior among autonomous agents  
- **Key evidence**: Keywords such as "multi-agent", "formation control", "distributed", and "leaders and followers" indicate a focus on coordination between multiple agents  
**Additional relevant category**: Autonomous  
- The system involves autonomous agents that operate independently while maintaining formation  

## 📘 Description  
This project implements **robot formation control** for a **multi-agent system** in a **bidimensional space**. It supports various formation types including static and dynamic formations like square, moving square, and letter-based patterns. The implementation is based on a **bearings-based control law** described in a research paper. The system is designed as a **distributed control framework**, where each agent makes decisions based on local neighbor information. The project includes simulation tools for visualization and trajectory plotting.  

## ✍️ Paper Source  
- Research paper reference: [ArXiv paper](https:/arxiv/org/pdf/2507.06356.pdf) titled *"Bearing-Based Formation Control for Multi-Agent Systems"* (DOI not explicitly provided)  

## 🔧 Method/Architecture  
- This project employs a **distributive control strategy** where each robot (agent) operates autonomously and communicates only with its immediate neighbors.  
- A **fixed communication graph** defines the interaction topology among agents.  
  - Agents are classified as either **leaders** or **followers**.  
    - Leaders dictate movement patterns (e.g., moving along a circular path or with constant speed).  
    – Followers adjust their positions based on relative bearings to neighboring agents.   
- The **control law** is **bearing-centric**, meaning agents use angular relationships rather than absolute position data.  
   - This method enhances robustness in scenarios where global positioning may be unreliable.  
     - The system allows for different formation types via configuration in the `launch file`.  

## ⚙️ How to Run  
### Prerequisites  
Ensure you have **ROS 2 Foxy** installed.  
Install dependencies using:  
```bash
sudo apt update
sudo rosdep init
rosdep update
```
### Build and Launch  
Run the following commands to build and launch the simulation:  
1. Set up environment:  
   ```bash
   source /opt_ros_foxy_setup_bash
   . install/setup_bash  
   ```
2. Compile the project:  
    ```bash  
    colcon build --symlink-install  
    ```
3. Launch the simulation with the desired formation:  
      ```bash 
      ros2 run my_bearin_formation bearin_ formation_launch_py  
      ```

### Visualization  
- Trajectories are saved as **CSV files** per agent.  
Use `plot_csv.py` to visualize the results with **matplotlib**.  

- During simulation, **Rviz visualization** is available for most formation types (except the "letters" case).  

## 💾 Citation  
No citation information or BibTeX entry was provided in the repository.