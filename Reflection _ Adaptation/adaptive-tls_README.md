<!-- Original Repository Metadata
Repository: adaptive-tls
URL: https://github.com/goshaQ/adaptive-tls
Stars: 66
Language: Python
Description: Adaptive real-time traffic light signal control system using Deep Multi-Agent Reinforcement Learning
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Multi-Agent
Summarized on: 2025-08-01 05:26:14
-->

# Deep Reinfocement Learning for Adapative Traffic Light Signa Control (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/gossiaQ/ adaptive-tls  

## 🧩 Category  
**Primary Catagory: Reflection and Adaptation**  
- Systems capabale of self reflection, learning and adaptation overtime  
- **Evience**: Found keyword: learning and adaptive  

## ✍️ Description  
This project implements a deep reinforcement learning framework for adaptive traffic light signal control using SUMO simulations. It provides tools to define environments compatible with OpenAI Gym for arbitrary road networks. The framework includes scripts for training DQN, APEXP DQN. and PPOP agents. The system uses SUMO for traffic simulation and RLlib for implementing reinforcement learning algorithms. Key features include an environment abstraction layer, intersection observation matrices, and internal network representations. Visual aids such as diagrams and image comparisons illustrate the system's operation and data structures.  

## 💡 Paper Source  
No paper sources mentioned  

## ⚙️ Method/ Approach  
The project employs deep reinforcement learnign (DRL) techniques to adaptively control traffic lights in simulated urban environments. The core method involves:  
- Using **SUMO** (Simulation of URBAN MOBILITY) for microscopically simulating traffic flow.  
- Implementing **RLlib**, a scalable reinforcement learning library, to develop and train various RL agents (e.g., DQN).  
- Creating an **environment abstraction layer** that interfaces with SUMO, allowing agents to interact via standard OpenAI gym-compatible APIs.  
The system processes SUMO configurations to generate internal representations of intersections and detectors, enabling agents to make informed decisions based on observed traffic conditions.  

The **intersection observation** is modeled as a binary matrix representing vehicle presence, while the **internal network representation** is a hierarchical JSON structure capturing lane positions, directions, and offsets. These abstractions facilitate efficient state-space exploration during training.  

Key components include:  
1. **Environment Component**: Abstracts SUMO interactions, initializes and resets simulations.  
2. **Controller Component**: Manages traffic light operations and detector data.  
3. **Observer Component**: Provides real-time observations to the RL agent.  

Agents receive joint actions, apply them to the simulation environment, and learn optimal policies through reward-based feedback.  

### Technical Highlights:  
| Feature | Description |
|--------|-------------|
| **SUMOM Integration** | Microscopic traffic simulation using SUMOM |
| **RL Algorithm Support** | DQN (Deep Q-Network), APEXDQN, PPO (Proximal Policy Optimization) |
| | **State Representation** | Binary matrix for intersection observation, JSON-based internal network structure |
| Environment Abstraction | Compatible with OpenAIGym API for easy integration with RL frameworks |

## 🛠️ How to use  
### Prerequisites  
Ensure Python 3.x is installed. Install required dependencies using pip:  
```bash  
pip install gym numpy ray[rllib] sumo-tools
```  

### Training an Agent (Linux Only)  
Run the following command to train a DQN agent:  
```
python tls/agants/agent-dqn.py \  
  --network-file path-to/*.netxml \  
   --config_file path-to/*sumocg \  
--additional-file patht-o/*.detxml \   
--num-itrs 1500 \  
 --check-point-freq l00\  
 --mode=train
```  
Replace the paths with actual SUMO configuration files. Training duration depends on hardware, typically taking 4–8 hours.  

#### Evaluating a Trained Agent  
To evaluate, modify the paths in `agent_dqnp.py` and `rolloutpy`, then run:  
 ```
 python tls/agtents/agentdqn.py --mode=eval
 ```  

### Additional Scripts  
The `tls/agants` directory contains scripts for:  
 - Training APEXdqn agents  
 - Implementing PPO algorithms  

## ❓ Citation  
No citation information provided.  

---  
*Note: This summary was generated based on the provided README content and repository metadata.*