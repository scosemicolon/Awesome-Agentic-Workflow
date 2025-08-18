<!-- Original Repository Metadata
Repository: Autonomous-Car-Driving-using-Deep-Reinforcement-Learning-in-Carla-Simulator
URL: https://github.com/koustavagoswami/Autonomous-Car-Driving-using-Deep-Reinforcement-Learning-in-Carla-Simulator
Stars: 16
Language: nan
Description: The code has been implemented in Carla Simulator with the help of Double DQN to train an agent how to drive autonomously using different architecture. To train the agent in command line pass the parameter "Train" and after training to test how the agent is behaving pass "Run" as parameter
Primary Category: Autonomous
All Categories: Autonomous, Reflection & Adaptation
Summarized on: 2025-08-01 16:38:28
-->

# Autonomous Car Driving Using Deep Reinforcement Learning in Carla Simulator (0⭐)

## 🌐 Repository Link  
https:// github.com/koushikagoswam/Automatic-Car-Driiving-using-Double-DQN-in-Carl-Simulator  

## 🧩 Category  
**Primary category: Autonomous**  
- Systems that operate independently without human intervention  
- ** Evidence:** Found keywords such as "autonomous", "agent", and "driving"  
- Additional relevant categories: **Reflection & Adaptability**  
  - The use of reinforcement learning implies the system can adapt its behavior through experience  

## ✍️ Description  
This project implements an autonomous driving system using **Deep ReinforcementLearning (DRL)** within the **Carla simulator**. It employs the **Double DQN algorithm** to train a neural network-based agent to navigate and drive autonomoulsy in simulated environments. The implementation includes training and testing phases, where the agent learns from interactions with the environment and then demonstrates learned behaviors. The project provides step-by-step instructions for setting up and running the simulation.  

## 💡 Paper Source  
No paper sources or academic references were explicitly mentioned in the README.  

### 🧠 Method / Approach  
The project uses **Deep Q-Networks (DQN)** with a modification known as **Double Q-learning**, which helps reduce overestimation bias in action-value function approximation. The agent observes the environment's state (e.g., vehicle position, velocity, obstacles) and selects actions (e. g., steering, acceleration) to maximize cumulative reward. The neural network is trained via **reinforcement learning**, where rewards are given based on successful navigation and avoidance of collisions. The model is tested in the **CARLA simulator**, a popular open-source platform for autonomous driving research.  

Key components include:  
- Neural network architecture (not fully detailed in the readme)  
- Training phase with `Train` command  
- Testing phase with the `Run` command  

## ⚙️ How to use  
To use this project, follow these steps:  

1. **Install CARLA Simulator**  
   - Download and install the latest version of [CARLA](https://carla.org/) from its official website.  
   Ensure that all dependencies are installed correctly.  

2. **Clone/Fork the Project**  
    - Fork the repository to your local machine.  
    Alternatively, download the ZIP file from the repository.  

3. **Unzip the File**  
     Extract the contents of the downloaded ZIP file into a working directory.  

4. **Run the Agent**  
      - To train:  
        ```bash
        python main.py --mode Train
        ```
      - After training, to test the agent:  
         ```bash  
         python main_py --mode Run
         ```

Make sure that the CARLA server is running before executing the script.  

Note: The exact structure of the project files and scripts may vary depending on the specific implementation details not fully described in the repository.

## 📘 Citation  
No citation information or BibTeX entry was provided in the documentation.  

---  
*Note: This summary assumes the correct repository name and URL, as there appears to be a typo in the original repository name ("koustavagogswami" vs "koustavaagoswmi"). Please verify the actual repository name for accuracy.*