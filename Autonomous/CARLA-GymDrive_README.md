<!-- Original Repository Metadata
Repository: CARLA-GymDrive
URL: https://github.com/angelomorgado/CARLA-GymDrive
Stars: 38
Language: Python
Description: Autonomous driving episode generation for the Carla simulator in a gym environment. This framework makes it easy to create driving scenarios to train/test the agent.
Primary Category: Autonomous
All Categories: Autonomous, Reflection & Adaptation
Summarized on: 2025-08-01 08:59:32
-->

# CARЛА GymDrive 0 ⭕

## 🔖 Repository Link  
https:// github.com/ angelom orgado / CARLA - GymDrive  

## 🧩 Category  
**Primary category: Autonomous**  
- Systems focused on self-driving capabilities and decision-making without human intervention  
- ** Evidence: ** Found keywords related to autonomous driving and reinforcement learning environments  
- Additional relevant categories: **Reflection & Adaptability**  
  - The framework supports dynamic adaptation through customizable reward functions, sensor configurations and weather-based vehicle physics adjustments  

## ✍️ Description  
CARLA Gym Drive is a reinforcement learning framework for autonomous driving simulations using the CARL A simulator. It provides a gym-style environment for training autonomous agents by offering customizable observation/action spaces, reward functions and sensor setups. The framework includes visualization tools via Pygame and enables full control over the CAR LA simulator through a modular architecture. An example GIF demonstrates the simulation in action.

## 📘 Paper Source  
No paper sources or academic references were explicitly mentioned in the README or repository content.

## 🔍 Method/ Approach  
CAR LA GymDrive leverages the CAR L A simulator to create realistic driving environments for reinforcement-learning experiments. Key components include:

- **Modular Architecture**: Separates environment logic, configuration settings, and core CARLA integration into distinct modules (`env`, `config`, `carlacore`).  
- Customizable Observation/Action Spaces: Allows users to define specific input/output formats for agent interactions.  
- Reward Function Flexibility: Enables tailored reward mechanisms for training objectives.  
  Sensors: Supports configurable sensor setups via JSON files, allowing for diverse vehicle sensory configurations.  
    Weather-Based Physics: Adjusts vehicle dynamics dynamically based on simulated weather conditions using JSON-based configurations.  

## 💡 How to use  
### Prerequisites  
1. Install CARLA Simulator from [here](https:/ /github.com /carla-sim ulator /car la /releases /tag /0. 9. 15)  
2. Ensure CARLA Server runs correctly before proceeding.  

### Setup Instructions  
1 Create a Python 3 .8 virtual environment:  
   ```bash  
   conda create - n carla pytho n=3 . 8  
   ```

2 Activate the environment and install dependencies:  
  ```bash
  conda activate car la  
  pip install - r requirements.txt
  ```

3 Set the `CAR LA_SERVER` environment variable:  
On Windows:  
```cmd
setx CA RLA_SERVER “C:\pat h\t o\CARLA\se rver”
```

### Usage Example  
After setting up, users can interact with the environment by importing and initializing the CARLaGymDrive wrapper, defining custom configurations, training RL agents, and managing simulation states through the `Worl d` class for map/weather changes and traffic/pedestrian spawning.

## ⛔ Citation  
**BIBTEX:**  
```b ibtext  
@misc {2 02 4CARL AGymDrive ,  
title = {CA RLA-Gy mDrive : Autonomou s drivi ng episode generati on for the CARA simulator in gy m environmen t.},  
author = { Ângelo M orgado and N un o P ombo },  
year = { 2  0 24 },  
url = { https: //github.com/a ngelomorgad o /CARLA -GymDri ve },  
note = { Contact: ang elo.morg ado @ ubi.pt }  
}  
```

For APA style:  
Morga do, Â ., & Pombo , N . (2 2 ). CARLA- Gy mDrive: Auton omous driv ing episode gene ration for the CA R LA simulator in gym envir onment. Email: ang elo.morg ad o @ ub i.pt. Online. Available: https: / /github.co m /ang elomorga d o /CA R LA -G ymDr ive.