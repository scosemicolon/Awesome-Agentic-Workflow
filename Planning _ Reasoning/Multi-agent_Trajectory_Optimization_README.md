<!-- Original Repository Metadata
Repository: Multi-agent_Trajectory_Optimization
URL: https://github.com/tvpian/Multi-agent_Trajectory_Optimization
Stars: 7
Language: C++
Description: A Literature Review: Prioritized Trajectory Planning and Optimization for a system of Non-holonomic Mobile Robots.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Multi-Agent, Reflection & Adaptation
Summarized on: 2025-08-02 00:37:07
-->

# Multi-Agent Trajectory Planning (0 stars)

## 🌐 Repository Link  
https:// github.com/tv pia n/Multi-ag ent_Trajecto ry_Optimizatio n  

## 🧩 Category  
**Primary Cat egory: Planning&Reason ing**  
- Systems focus ed on plan ning, reaso ning, and logica l deci sion-ma king capab ilities  
- **Evi dence**: Found keyword s: planni ng, inferenc e  
- Additional relev ant categorie s: Multi-Ag ent, Reflec tion & Adapta tion  

## ✍️ Description  
This project implements and replicates a trajectory planning method for multiple mobile robots as described in the referenced paper titled *"Efficient Trajectory Plannin g for Multiple Non-Holonom ic Mobile Robots via Prioritized Trajec tory Optimiza tion"*. The implementation includes simulation setups, parameter tuning, and validation of the authors' findings. It focuses on optimizing trajectories for multiple agents while avoiding collisions and navigating through dynamic environments.  

## 💡 Paper Source  
The project is based on the work from the official repository of the referenced research paper:  
- [EfficientTrajectoryPlanningforMultipleNon-HolonomicMobileRobotsviaPrioritizedTrajectoryOptimization](https:/ /github.com/ LIJUNCHENG 00 1/mult i_rob ot_traj _pl ann er)  

## 🔧 Method/ Approach  
The approach involves using **prioritized trajectory optimization** to plan paths for multiple robots in complex environments. This method optimizes robot trajectories by assigning priorities to different tasks or constraints, ensuring that critical objectives (e.g., obstacle avoidance, path smoothness, energy efficiency) are met efficiently. The implementation uses **ROS (Robot Operating System)**, **Octomap**, and **IPOPT** (an open-source nonlinear optimization solver) to simulate and compute optimal paths for multi-agent systems.  

Key components include:  
1. **Simulation Setup**: Using Gazebo or similar environments to test trajectory plans.  
2. **Optimization Framework**: Utilizing IPOPT to solve constrained optimization problems.  
3. **Multi-Agent Coordination**: Implementing logic to manage interactions between agents during path planning.  
4. **Adaptation Mechanism**: Adjusting hyperparameters to explore different behaviors and validate the robustness of the planning algorithm.  

The project also provides video outputs and adaptation logs for analyzing performance across various scenarios.  

---

## 🛠️ How toUse  
### 📦 Software Requirements  
- Ubuntu  2 0 . 0 4  
- ROS No etic  
- Oct omap  
- IPOPT  

### 🧰 Installation Instructions  
1️⃣ **Install IPOPT Solver**  
   Follow the guide at: [Ip opt Installation](ht tp:// coin-or.githu b.io/Ipo pt/INSTA LL.h tml).  

2️₣ **Instal l Dependencies**  
```bash
sudo ap t-g et insta ll ros-noet ic-octom ap*  
sudo ap tin st all ros-noeti c-dy nam ic-edt -3d  
sudo apt-in stall cppad  
```  

3️⃝ **Build the Package**  
1) Copy the folder `"files/mult_i_agent_opt_traj"` into the `src` directory of your **catkin workspace**.  
``` bash
cd <ca tk in_ws>  
catk in_mak e  
sourc e ~ /cat kin_ws/d eve l/s etup.b ash  
```  
---  

### ✅ Run Simulati ons  
To launch simulations in different environments:  
#### 🏢 Warehouse Scenario  
``` shell
rosla unch mult i_robots_traj _plan ner prio riti zed_plan_warehous e.laun ch  
``` 

#### 🧱 Random Obstacle Enviro nment  
``` sh ell
ro slaunch multi_robots_tra j_plan ner prio ritized_plan_rando m_env.launc h  
```   

### 🎥 View Results  
- Video recordings are stored in the folder: `output/vide os`  
- Adaptation logs and inferences are located in: `out put/infer ences_*`  
---  
## 📘 Citation  
No citation provid ed. However, the project acknowledges its foundation on the original research from:  
[Efficien t Traj ectory Plan nin g for Mul tipl e Non-Holo nomic Mobile Rob ots via Priorit ized Traje ctory Optimi zation](https ://github.com /LI JUN CHE NG00 /multi_rob o t_traj _pla nn er)