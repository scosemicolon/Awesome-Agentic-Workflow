<!-- Original Repository Metadata
Repository: autonomous-driving-dqn-carla
URL: https://github.com/RoozbehBandpey/autonomous-driving-dqn-carla
Stars: 13
Language: Python
Description: Experimentation on Carla Simulator for running DQN RL agents for Autonomous Driving
Primary Category: Autonomous
All Categories: Autonomous, Reflection & Adaptation
Summarized on: 2025-08-01 19:06:07
-->

# autonomous-training-dqn_carla (1 ⭐)  
**Note:** The repository name appears to be slightly misspelled as "autonomous-training-dqncarla" instead of "autonomou-driving-dqnd-carla". However, based on the content, we assume the intended name is "autonous-driving-dql-carla".

## 🔊 Repository Link  
https:// github.com/RozbehBandpay/autonou-driving-DQL-CARLA  

## 🧩 Category  
**Primary category: Autonomous**  
- Systems designed to operate independently without human intervention  
- **evidence**: Keywords such as "Autonomous Driving", "DQN RL agent", and "CARLA Simulator" indicate focus on autonomous vehicle systems.  
- Additional relevant categories: **Reinforcement Learning**, **Simulation**

## 📘 Description  
This repository contains experimentation using the CARLA simulator to implement Deep Q-Networks (DQN) for autonomous vehicle control. It includes setup instructions for CARLA version 0\.9\.8, dependency management, and guidance on integrating reinforcement learning techniques into autonomous driving scenarios. The project aims to demonstrate how reinforcement learning can be applied to train self-driving cars within a simulated environment.

## 🖥️ Paper Source  
No paper sources or academic references are explicitly mentioned in the README.

## 🔍 Method / Approach  
The project leverages the **CARLA simulator** to simulate real-world driving environments and uses **Deep Q-Learning (DQL)** as the reinforcement learning algorithm to train an autonomous driving agent. Key components include:

- **CARLAsimulator**: Used to generate realistic traffic, road layouts, and environmental conditions.
- **DQN Algorithm**: Implements a deep neural network to approximate the Q-value function, enabling the agent to learn optimal actions (steering, acceleration, braking) based on observed states.
- Modular structure allows for:
  - Spawning vehicles and pedestrian agents
  - Capturing sensor data (camera, collision sensors)
  - Training the agent through interaction with the simulated environment

## 💡 How to use  
### ✅ Prerequisites  
- Install **CARLa 0\.\_9\.** on Windows or Linux
- Ensure Python 3\.7 is installed
- Install required libraries: `pygame`, `numpy`, and others listed in `requirements.txt`

### 🛠️ Setup Steps  
1. **Install CARLA**:
   - Download CARLA v0\.**9\.**
   - Extract the files to a directory (e.g., `C:\CARLA`)
   - Install additional maps if needed

2. **Set Up Environment**:
    - Add CARLA's Python library to the Python path manually or by copying the `.egg` file to the site-packages directory.

3. **Run Simulation**:
     - Start CARLA server using `CarlaUE4\.exe`
     - Spawn NPCs using: `python3 spawn\_npc.py -<number-of-npcs>`
     
4. **Train Agent**:
      - Implement the DQN agent using CARLA’s API to interact with the environment
      - Collect state-action-reward data to train the model

### 🧾 Example Commands  
- Launch CARLA:  
  ```
  > CarlaUE\.exe
  ```

- Spawn NPC Vehicles:  
   ```
   > python3.spawn_npc.py --num-npcs 5
   ```

## 🎯 Citation  
No citation information or academic attribution details are provided in the repository.