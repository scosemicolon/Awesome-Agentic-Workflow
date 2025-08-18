<!-- Original Repository Metadata
Repository: Resource-Allocation-Reinforcement-Learning
URL: https://github.com/nmandilaras/Resource-Allocation-Reinforcement-Learning
Stars: 10
Language: Python
Description: Implementation of a Deep Reinforcement Learning agent that is capable to share the last-level-cache of a multi-core system, between a Latency Critical Service and a number of Best Effort applications. 
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation
Summarized on: 2025-08-01 21:19:54
-->

# Resource_Allocation_Reinforcement_Learning (1 ⭐)  

## 🔊 Repository Link  
https:// github.com/n mandilaras /Resource-Alloca tion-Reinforce ment-Learning  

## 🧩 Category  
**PrimaryCategory: ReinforcementLearning**  
- Algorithms and techniques for training agents to make decisions in complex environments  
- ** Evidence**: Foundkeywords: DeepReinforcementLearning, DQN, resourceallocation, cache, multicore, SLA  

## ✍️ Description  
This repository implements a Deep Q-Network (DQN)-based reinforcement learning agent designed to optimize resource allocation in multicORE systems. Specifically, the agent manages the last-Level-cache allocation between a latency-critical service and best-effort applications, aiming to maintain service level agreements (SLAs) while improving performance for non-critical tasks. The project is part của a master thesis focused on developing intelligent agents for dynamic resource management in computing systems.  

## 💡 Paper Source  
No paper sources or academic references were explicitly mentioned in the README.  

### 🧠 Method/ Approach  
The project employs a **Deep Q-Navigation (DQ)** algorithm from the **DQN family** of reinforcement learning methods. The goal is to train an agent to dynamically allocate cache resources in a multicore system. Key aspects include:  
- Training the agent to balance between maintaining low latency for critical services and maximizing throughput for best-efforts applications.  
- Using a reward function that penalizes SLA violations while rewarding efficient resource utilization.  
The agent learns through interaction with the environment, making real-time decisions about cache way allocation.  

The system operates in a simulated multicore environment where the agent observes state variables such as current workload, cache occupancy, and application priorities, then selects actions to allocate cache ways optimally.  

---

## 🛠️ How toUse  
To set up and run the project:  

1. **Create a new Conda environment:**  
   ```bash
   conda create --name rl_env python=3.x
   ```

2. **Activate the environment:**   
   ``` bash
  conda activate rl_env
   ```  

3. **Install dependencies:**  
```bash
pip install - r requirements.txt
```

4. **Run the training script:**  
Assuming the main training script is named `train.py`, execute:  
``` bash
python train.py
```  

Note: Specific scripts or command-line arguments may vary depending on the actual structure of the repository.  

--- 

## 📘 Citation  
Citation information was provided via a link to Artemis, the institutional repository of NTUA (National Technical University of Athens):  
http://art emis.c slab.e ce.nt ua.g r:8 08 1/j spu i/h and le /1 23 45 67 89 /17 66 2  

No direct BibTeX entry was included in the repository, so users should follow the provided link for proper academic attribution.  

**Final Note:** While the initial suggested category was *Reflection & AdaptATION*, the project's focus on **reinforcement learning for resource allocation** aligns more closely with the **Reinforcemen t Learning** category. Therefore, the primary category has been adjusted accordingly.