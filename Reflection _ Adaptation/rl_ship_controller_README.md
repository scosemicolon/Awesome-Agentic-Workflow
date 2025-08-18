<!-- Original Repository Metadata
Repository: rl_ship_controller
URL: https://github.com/Shaadalam9/rl_ship_controller
Stars: 7
Language: Python
Description: Achieves path following of an autonomous surface vessel (ASV) with a Deep Q-Network (DQN) agent. This code uses reinforcement learning to train an agent to control the rudder angle of the Kriso Container Ship (KCS) to achieve waypoint tracking the presence of calm waters and in the presence of winds.
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Autonomous
Summarized on: 2025-08-02 01:38:04
-->

# Deep_Reinforcement_Learning-Based_Control_for_Ship_Navigation (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/Shaadalam9 / rl_ship_controller  

## 🧩 Category  
**Primary category: Autonomous**  
- Systems designed to operate independently without direct human intervention  
- **Supporting evidence**: Focus on autonomous surface vessels (ASVs), waypoint tracking, and control systems  

**Additional relevant category: Reinforcement Learning**  
-- Algorithms centered around training agents to make decisions via reward-based feedback mechanisms  
- Evidence: Implementation of Deep Q-Learning (DQL) for navigation control  

## ✍️ Description  
This project implements a reinforcement learning-based control system for autonomous surface vehicles (ASVS). Specifically, it trains a Deep-Q Network (DQNet) agent to navigate a ship by controlling its rudder angles to track waypoints in both calm water conditions and in windy environments. The system utilizes a 3-degree-of freedom (3 DOF) dynamics model of the KCS (Kriso Container ship) for simulation purposes. The implementation includes Docker-based deployment for ease of use and testing across different environments.  

## 💡 Paper Source  
No paper sources or academic references were explicitly mentioned in the README.  

### 🧠 Method/ Approach  
The project employs **Deep Q-Learnign (D(QL)** to enable an autonomous ship to perform path following. Key components include:  
- A **3-DoF dynamic model** representing the ship's motion, specifically tailored for the Kcs vessel.  
- An **RL agent** trained using DQN to optimize rudder inputs for waypoint tracking in various environmental conditions.  
The agent learns from interactions with the simulated environment, balancing **exploration** (trying new actions) and **exploitation** (using known effective strategies). Wind forces are modeled as external disturbances, allowing evaluation of the controller's robustness.  

The system is implemented within a **Docker container**, ensuring reproducibility and portability across different platforms.  

---

## 🛠️ How to use  
### Prerequisites  
1. **Ubuntu OS** (tested on Ubuntu version 22.02 or later; not compatible with Windows due to X11 and GPU limitations)  
2. **Doker** installed  
3. **NVIDIA Drivers** and **NVIDIAC Container Toolkit** (for CUDA/GPU acceleration)  
4. **Access to X server** (required for GUI visualization)  

### Setup Steps  
1️⃣ Clone the repository:  
```bash
git clone git@github.com:Shaadlam9/ rl_ship_ controller.git
cd rl_ship_control ler/src
````

2️℃ Make scripts executable:  
```
chmod + x docker.sh  
chmod + e run_dock er.sh
```  

3️⃝ Build the Docker image:  
`./docker .sh`  

4️⁂ Obtain X authentication token:  
Run `xauth li st` and copy the line corresponding to your hostname (e.g., `iit -m`).  

5️ₑ Run the Docker container:  
`. /run_docke r.sh`  

6️⒌ Navigate to the container terminal and execute the training script:  
Inside the container, run:  
> python main.py  

---

### Notes:  
Ensure all dependencies are met before execution. For GPU support, ensure NVIDIA drivers and toolkit are properly configured.  

---  

## ⚙️ Citation  
No citation information was provided in the repository.  

**Note**: Users interested in citing this work should contact the author directly for proper attribution details.