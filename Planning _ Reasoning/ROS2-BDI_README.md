<!-- Original Repository Metadata
Repository: ROS2-BDI
URL: https://github.com/devis12/ROS2-BDI
Stars: 13
Language: C++
Description: A MAS (Multi Agent System) framework aiming to run on top of ROS2 Foxy, emulating the BDI architecture for implementing the agents' behaviour. The framework makes usage of an automated PDDL planner for computing plans in the means-end reasoning phase. Specifically it uses PlanSys2.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Hybrid
Summarized on: 2025-08-01 18:45:49
-->

# ROS12-BD (0 stars)

## 🌐 Repository Link  
https:// github.com/de vis12 /ROS2 -BDI

## 💡 Category  
**Primary category: Planning and Reasoning**  
- Systems focusing on planning and reasoning capabilities  
- ** Evidence:** Found keywords such as "planning", "reasoning", "PDDL planner", and "BDI architecture"  
- Additional relevant categories: Hybrid  

## 📘 Description  
This repository contains a Multi-Agent System (MAS) framework designed to operate on top của ROS2, specifically targeting the implementation of the Belief-Desire-Intention (BDI) architecture for agent behavior. The system leverages an automated **PDDL (Planning Domain Definition Language)** planner for executing plans during the means-ends reasoning phase, utilizing the **PlanSys**2 framework. A demo video is linked for visualization purposes, showcasing the framework in action.  

## ✍️ Paper Source  
No paper sources or academic references were explicitly mentioned in the README.  

### 🧠 Method/ Approach  
The framework implements a **multi-agent system** built upon the **BDI architectural model**, where agents reason about their environment, goals, and actions. Key components include:  
- Integration with **ROS2** for real-time robotic applications  
- Utilization of **Plan Sys2** as a PDDL-based planner for generating and executing plans  
- Support for **means-end reasoning** to translate high-level goals into low-level actions  
- Customizable agent behaviors through modular design  
- Emphasis on **hybrid systems** combining planning and reactive execution  

The system allows for tight integration between planning (high-level goal setting) and execution (low-level task fulfillment), making it suitable for dynamic and complex environments.  

---

## 🛠️ How to use  
### Prerequisites  
Ensure the following are installed:  
1. **ROS 2 Fo xy**  
2. **Plan sys2** (recommended to use a forked variant: [RTI - BDI / ros2_planing_system](https:/ /github.com /RTI- BDI/ ros2_planing_system))  
3. **Boost libraries**  
4. **YAML-CPP 0. 6. 0** (compiled as a shared library)  

### Installation Steps  
1) Clone the repository into your ROS 2 workspace:  
```bash
cd <your_ros2_workspace>/src
git clone https:// github. com /de vis1 2 /RO S2 - B DI
````

2) Install dependencies:  
Use the provided guide: [ros2_p sys2_setup. pdf](https: //github.com/d evi s12/R OS2 - BD I/blob/m ain/ros2_ps ys2_setu p.pdf)  
Install Boost and YAML-CPP via apt (Ubuntu 2 0 . 0 4):  
``` bash
sudo apt insta ll libboost - dev libyaml - cpp0. six
``

3) Disable Groot Monitoring in Plan Sys2:  
Edit the `execut or_launch.py` file in the `plan sys2_executor ` package and add:  
```
' enable_groot_monito ring ': False
``  
to the `ex ecut or_cmd` node parameters.

### Build Instructions  
Build only the necessary packages:  
 ```bash
colcon buil d --packages -select ros2 _bdi_inter faces ros2_ bdi_utils ros2_bd i_skills ros 2_b di_bri ngup ros  2_ bd i_c ore && col con build -- symlink -install -- packages -ignore ros2_bi d_tests
 ```

### Launch Demo  
After sourcing the setup:  
 ```
source / opt / ros / foxy/setup. bash
 ```
Launch the demo:  
 ```
ros2 launch ros2-bdi-tests demo.launch.py
 ``

---

## ✅ Citation  
No citation information was provided in the repository.