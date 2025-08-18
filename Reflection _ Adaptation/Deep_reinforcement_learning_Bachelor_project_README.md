<!-- Original Repository Metadata
Repository: Deep_reinforcement_learning_Bachelor_project
URL: https://github.com/abdalla1912mohamed/Deep_reinforcement_learning_Bachelor_project
Stars: 11
Language: Python
Description: Deep Reinforcement Learning navigation of autonomous vehicles. Implementation of deep-Q learning, dyna-Q learning, Q-learning agents including SSMR(Skid-steering_mobile robot)  Kinematics in various OpenAi gym environments
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Planning & Reasoning, Autonomous
Summarized on: 2025-08-01 20:45:20
-->

# Deep reinforcement learning Bachelor project (0 stars)

## 📘 Repository Link  
https:// github.com/abda1942mohaem/Deep reinforcement learningBachelor project

## 💡 Category  
**Primary category: Reinforcement Learning**  
- Algorithms that learn optimal actions through interaction with an environment  
- ** Evidence**: Found keyword: reinforcement learning  

- ** Additional relevant categories: Autonomous systems, Path planning, Robotics**

## 🧾 Description  
This project explores the application of reinforcement学习 techniques, specifically Q-learning variants, for navigating mobile robots in unknown environments. It focuses on optimizing navigation trajectories using deep Q-networks (DQN), traditional Q-Learning, and the Dyna-q algorithm. The work includes simulations in a maze-like grid world with static障碍物 and a target, demonstrating how robots can learn to avoid obstacles and reach goals without prior map knowledge.

## 🖋️ Paper Source  
No paper sources or academic references were mentioned in the README.

## 🔍 Method / Approach  
The project implements several reinforcement learning algorithms to enable a skil-steering robot to navigate an unknown grid-based environment:

- **Traditional Q-Learnign**: A classic reinforcement learning method where the agent learns a value function representing the expected cumulative reward.
- **Deep Q-Learining (DQL)**: Uses a neural network to approximate the Q-value function, allowing the agent to handle high-dimensional state spaces.
- Dya-Q: Combines planning and learning by simulating future experiences to improve learning efficiency.

The environment consists of a grid世界 with static 障碍物 and one target. Agents interact with this environment to learn optimal paths from start to goal, avoiding obstacles without pre-existing maps.

## ✅ How to use  
To replicate this project, follow these steps:

1. Ensure you have Python installed along with required libraries such as `numpy`, `matplotlib`, and possibly `pygame` for visualization.
2. Clone the repository:
   ```bash
   git clone https:// github .com/abdall192m0hamed/ Deep reinforcementlearningBachelorproject
   ```
3. Navigate into the project directory and install dependencies:
   ```
   pip install -r requirements.txt
   ```

4. Run the simulation scripts provided in the repository to observe the behavior of the implemented algorithms:
   Example command:
   `python main.py --algorithm dqn`

Note: Specific commands may vary depending on the structure of the repository and the implementations included.

## ⛔ Citation  
No citation information was provided in this repository.