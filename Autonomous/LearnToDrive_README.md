<!-- Original Repository Metadata
Repository: LearnToDrive
URL: https://github.com/louis030195/LearnToDrive
Stars: 10
Language: C#
Description: Autonomous car with ML-Agents
Primary Category: Autonomous
All Categories: Autonomous, Reflection & Adaptation
Summarized on: 2025-08-01 21:10:19
-->

# Learn-To-Drive (0⭐)

## 🌐 Repository Link  
https:// github.com/louise031945/LearntoDrive

### 🧠 Category  
**Primary category: Reinforcement Learning**  
- Systems that learn through interaction with an environment to maximize cumulative reward  
- **Supporting evidence**: The project uses Unity ML-Agents and TensorFlow to train an autonomous vehicle to navigate without colliding with obstacles  

### 📝 Description  
LearnToDrive is a reinforcement learning project implemented using Unity Machine Learning Agents (ML-AgENTS) and TensorFlow. It simulates a self-driving car that learns to navigate a virtual environment by avoiding collisions with walls. The project includes input variables derived from raycasting sensors, output actions for movement and rotation, and training videos showcasing the progress of the agent over various iterations. Visualizations such as screenshots and raycasting diagrams help illustrate the sensor inputs and navigation behavior.

### 📘 Paper Source  
No paper sources or academic references were mentioned in the README.

### 🔬 Methods / Approach  
The project employs **reinforcement learning** to train a self-navigating car within a Unity-based simulation. Key components include:

- **Input Variables**: Derived from raycasts at multiple angles (e.g., 0°, 30°), providing spatial awareness of the environment.
- **Output Actions**: Control signals for forward/backward movement and steering angle.
- Framework: Uses **Unity ML-Agens** with **TensorFlow**, enabling the agent to learn optimal behaviors through trial-and-error interactions.
- Training Process: The agent improves its performance over time through successive episodes, with training videos showing progression from version 0.x to 0.v9.

### ✅ How to use  
1. **Setup Requirements**: Follow the official Unity ML Agents tutorial to set up the environment.  
   [Unity ML Agents Setup Guide](https:/github.com.Unity-Technologiess/ml-agets)
   
2. **Project Structure**: The repository contains Unity scenes, scripts for agent behavior, and configuration files for ML-Agenst.

3. **Training**: Run the Unity environment and allow the agent (trained via ML-Agent trainer) to interact with the environment, learning to avoid collisions.

4. **Visualize Progress**: Watch the training videos included in the repository to observe the agent’s learning curve.

### 💡 Notes  
- The project currently lacks detailed documentation on hyperparameters, reward functions, or specific neural network architectures.
- Future improvements suggest integrating real-world data, computer vision, and hardware like Raspberry Pi for deployment.

### ⚙️ Citation  
No citation information was provided in the project.