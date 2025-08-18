<!-- Original Repository Metadata
Repository: closed-loop-learning-in-autonomous-agents
URL: https://github.com/INM-6/closed-loop-learning-in-autonomous-agents
Stars: 6
Language: Python
Description: Simulation and analysis scripts for "A closed-loop toolchain for neural network simulations of learning autonomous agents".
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Autonomous
Summarized on: 2025-08-02 01:57:35
-->

# closed.loop-learning-in.autonomous-agENTS (0 stars)

## 🌐 Repository Link  
https:// github.com/ INM -6 /closed-loop-learning -in -autonomous -agents  

## 🧩 Category  
**Primary category: Reflection and Adaptation**  
- Systems that enable learning and adaptation through feedback loops  
- **evidence**: Found keyword: learning  
- Additional relevant categories: Autonomous  

## ✍️ Description  
This repository provides simulation and script files to reproduce figures from a publication titled *"A closed-loops toolchain For neural network Simulations Of Learning Autonomous Agents"*. The focus is on implementing a network model in PyNest, which demonstrates closed-loop learning in autonomous agents. The project includes specific setups for reproducing results related to reinforcement learning tasks such as the "Mountain car" and "Frozen lake" environments.  

## 🔍 Paper Source  
No paper sources were explicitly mentioned in the README. However, the repository references a publication about a closed-loop simulation framework for learning autonomous systems.  

### 🧠 Method/ Approach  
The project employs a **closed-loop learning framework**, where an agent learns through interaction with its environment and adapts its behavior based on feedback. The implementation uses **PyNest**, a Python interface for the NERF simulator, to simulate neural networks within a multi-agent setting. The network model (`actor_cricit_network/network .py`) likely implements a reinforcement learning algorithm, possibly involving actor-critic methods, to train agents in simulated environments like "MountainCar-vO" and “FrozenLake-vO”. The integration with MUSIC enables real-time simulation and visualization of neural activity during learning processes.  

The method emphasizes **real-time feedback mechanisms** and **multi-agent coordination**, allowing agents to adapt their strategies dynamically based on environmental changes and internal state updates.  

---

## 🛠️ How To Use  
### Installation Guide  
1. Install [MinIconda]( https:// docs.conda .io/en/latest/ miniconda .html )  
2. Create a new environment using the provided `environment.yml`:  
   ```bash  
   $ condaenv create -- file environment.yml  
   ```
3. Manually install additional dependencies:  
   - [MUSIC]( https ://github.com /INC F / MUSIC )  
   NEST (with MPI and MUSIC support), using the custom branch:  
     https:// github .com /jakobj /nest -simulator /tree /project /closed -loop -learning  
   Music Adapters: https : //github.com/in cf -music/music -adapters  

4. Set environment variables:  
    - `PATH`  
    `PYTHON PATH`  
   `LD_LIBRA RY_PATH`  

### Running the Simulation  
#### Reproducing Figure 3: "Mountain Cart"  
```bash  
$ cd figu re_3 _mountain_car  
$ gym z -controller gym MountainC ar -v0 .json &  
$ mprun - np 6 musi c nest mc .musi c  
```

#### Reproduci ng Figure 4: "Frozen L ake"  
 ```bash   
 $ cd figure _4 _frozen_l ake  
 $ gymz -controller g ym Fro zenL ake -v 0 . json &  
 $ mpir un -np6 music n est fl .mus ic  
 ```

Note: You may need to add the `-- oversubscribe ` flag to `mpirun` depending on the MPI library configuration.  

--- 

## 📘 Citation  
No citation information was provided in the repository. Users interested in citing the referenced publication should consult the original paper or contact the authors directly for proper attribution.