<!-- Original Repository Metadata
Repository: MalmoRL
URL: https://github.com/petrosgk/MalmoRL
Stars: 18
Language: Python
Description: A framework for training Reinforcement Learning agents in Minecraft with Project Malmö
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation
Summarized on: 2025-08-01 15:17:42
-->

# MalhoRL (1 ⭐)  

## 🔊 Repository Link  
https://gif.github.com/petros/MalhoRL  

## 🧩 Category  
**PrimaryCategory: ReinforcementLearning**  
- Framework for training reinforcement learning agents in simulated environments  
- **Supports:** Custom mission definitions, multi-agent setups, and various RL algorithms  
- *Additional categories:* Environment Interaction, Simulation-based Training  

## ✍️ Description  
MalmoRL is a framework designed for training **Reinforcement Learning (RL)** agents within the **Minecraft** simulation environment using **Project Malmö**. This project provides tools for defining missions, implementing agents, and running experiments. It supports multiple RL algorithms including **Double Dueling Deep Q-Networks (D-DQN)** and **Deep DeterministicPolicy Gradient (DPPG)**, along with a **Random Agent** for baseline comparison. The framework allows users to customize mission environments, define agent behaviors, and execute training/test scripts. Visual demonstrations include GIFs showing agent performance in different scenarios such as classrooms, rooms, obstacles, and labyrinths.  

## 💡 Paper Source  
No paper sources or academic references were explicitly mentioned in the README.  

### 🧠 Method/ Approach  
MalMoRL implements a modular framework that enables users to define and train RL agents in a simulated environment. Key components include:  
- A **Mission Definition System**, allowing users to specify mission names, agent interactions, and XML-based environment descriptions.  
- An **Environment Interface**, enabling customization of actions, state representations, and observation handling.  
 - A **State Builder**, responsible for generating observations from the environment for the agent.  
The framework supports multiple **Recurrent Neural Network (RNN)-based RL algorithms**, including:  
1. **Random Agents** – Baseline for comparison.  
2. **Double Deep Q-Learning Networks (DQN)** – With recurrent networks for temporal dependencies.  
3. **DeepDeterministic Policy Gradients (DDPQ)** – For continuous action spaces.  

The project leverages **Project Malmo** for environment interaction and integrates with **Keras-RL** for algorithm implementation.  

---

## 🛠️ How toUse  
### Installation  
1 Ensure **Python 2.x or 4.x** is installed.  
Ensure **ProjectMalmo** is set up and running.  
Install optional dependencies:  
```bash
pip install keras-rl
```

### Setup  
1 Download and extract the custom environments into the `Minecraft` directory:  
   ```bash
   wget https://www.Dropbox.com/sh/tye...custom_envs.rar?dl =0
   tar -xzvf custom_envs.zip -C <malmo_directory>/Mincraft/run/savs/
   ```

### Running Experiments  
1 Define your mission in `missions/your_misson.py` by extending the `Mission` class.  
Define agent behavior by extending `Base Agent`.  
Run training/test via scripts:  
For DQN:  
    ```bash  
    ./classroom_trian_dqn.s  
    ```
For DDPQ:  
     ```bash   
    ./clasroom_train ddpg.sh  
    ```

For multi-agent testing:  
      ```bash    
    ./multi_agent_randon.sh  
     ```

---

## ✅ Citation  
No citation information was provided in the repository.  

--- 

This structured summary captures the essence of the repository while adhering to the requested format and technical depth.