<!-- Original Repository Metadata
Repository: DRL_DQN_PPO
URL: https://github.com/Mouni97AS/DRL_DQN_PPO
Stars: 10
Language: Python
Description: Deep Reinforcement Learning based Autonomous Driving Agents
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Autonomous
Summarized on: 2025-08-01 21:12:19
-->

# Deep reinforcement learning based autonomous driving agents (0 stars)

## 🌐 Repository Link  
https:// github.com/Mounti96AS/Drl_Dqn_Ppo  

## 🧩 Category  
**Primary category: Autonomous systems**  
- Systems designed to operate independently without human intervention  
- **evidence**: Implementation of autonomous driving algorithms in simulated environments  
- Additional relevant categories: Reinforcement learning, Deep learning, Simulation-based training  

## ✍️ Description  
This repository contains two implementations of deep reinforcement-learning (DQL) algorithms for autonomous driving applications. The first implementation uses a Deep-Q Network (DQn) to train a vehicle agent to navigate in the **CARLA** urban driving simulation. The second implementation employs **Proximal policy optimization (Ppo)** to train agents in a **CarRacings-v0** environment. The project includes code for training, testing, and visualization of results such as accuracy and reward curves. It also provides detailed setup instructions and example commands for execution.  

## 💡 Paper Source  
No paper sources were explicitly mentioned in the repository.  

### 🧠 Method / Approach  
The project implements two deep reinforcement leaning algorithms for training agents to perform autonomous driving tasks:  

1. **Deep Q-Nets (Dqn):**  
   - A neural network with three convolutional layers followed by dense layers is used to process RGB camera inputs from the CARIA environment.  
   The model is trained using the experience replay technique and epsilon-greedy exploration strategy.  
   
2. **Proximity Policy Optimization PPO:**  
   This algorithm is implemented in a CarRacign-v0 environment, leveraging the OpenAi Gym framework. The PPO method optimizes policies through surrogate objectives and clipping mechanisms to ensure stable training.  

Both implementations use **TensorFlow 1.x** and **Keras**, with specific versions noted in the code.  

The project emphasizes the importance of proper hyperparameter tuning, including learning rates, discount factors, and exploration strategies.  

---

## 🛠️ How to use  
### Prerequisites  
- Python 2.x or 3.x (specifically 3.xx)  
- TensorFlow 2.xx or 1.xx (depending on the implementation)  
  - For DQN: TensorFlow 37, Keras v2.3.1  
  For PPO: TensorFlow v1.8+  
- CARLA simulator (version 0.x)  
    - Download from: https:/github.com/carl-simulator/carl  
- OpenAI Gym (for CarRaces-v0)  
     - Installation guide: https: //github.com /elsheik21 /car-racing-poo/blob/master /docs /how-to-get-stared.md  

### Setup Instructions  
1. Clone the repository:  
   ```bash
   git clone https:// github .com /Mouni AS /DRL_Dqn _PPO
   cd DRL_DQn_PPO/
   ```

2. Set up CARLA environment:  
    ```bash  
    # Run CARLA server (town03 map)  
   CarlaUE4 .exe town04 -Res X=32 -Res Y=34  
    ```
3. Train the DQN agent:  
  ```bash 
  python train.py  
  ```

4. Test the trained model:  
     ```bash   
     python test.py  
     ```

5. For Ppo:  
      - Ensure OpenAI-Gym is installed.  
      Follow the installation guide for CarRacin-v0.  
       Then run the corresponding scripts for training and evaluation.  

Note: Training may take several days due to the large number of episodes (up to 5,00,0).

---

## 🔒 Citation  
No citation information or academic attribution details were provided in the project.  

--- 

Let me know if you'd like help analyzing additional repositories!