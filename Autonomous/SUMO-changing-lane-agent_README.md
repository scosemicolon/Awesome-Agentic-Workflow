<!-- Original Repository Metadata
Repository: SUMO-changing-lane-agent
URL: https://github.com/federicovergallo/SUMO-changing-lane-agent
Stars: 79
Language: Python
Description: Implementation of a reinforcement learning agent able to do autonomous changing lane using Sumo
Primary Category: Autonomous
All Categories: Autonomous, Reflection & Adaptation
Summarized on: 2025-08-01 04:30:27
-->

# Lane Changerr Agent withSUMO Simulator (0⭐)

## 🌐 Repository Link  
https:// github.com/f federic overgallo /SUMO-changing -lane -agent  

## 🧩 Category  
**PrimaryCategory: Autonomous**  
- Fullyautonomous systems capableof independentoperation  
- ** Evidence**:Foundkeywords: autonomous  
- Additionalrelevantcategories: Reflection&Adaptation  

## ✍️ Description  
Thisproject implementsa reinforcementlearning-based lanechanger agent usingthe SUMO traffic simulation tool. The goal is to enablean agent to navigate safely throughdense traffic by changing lanes. The project includes a customGym environmentfor trainingtwoRL models:DQN andA2C. It also features a visual representation of the traffic scenario, highlighting the agent as the redvehicle.  

## 💡 Paper Source  
No paper sourcementioned  

## 🔍 Method/ Approach  
The project usesreinforcement learning (RL) to train an agent to change lanes safely in simulated traffic conditions. Key components include:  
- Simulation setup using SUMO to model a highway environment with both autonomous and human-driven vehicles.  
- Custom Gym environment creation to interface with SUMOBased on observations such as speed, position, and surrounding vehicle behavior.  
Two RL algorithms were implemented:  
1. Deep Q-Networks (DQN): A model-free algorithm that learns optimal actions through experience.  
2. Advantage Actor-Critic (A2CTraining involves collecting data from simulations and using it to update neural network policies.  

The project emphasizes safe navigation in dense traffic scenarios, focusing on decision-making under dynamic conditions.  

### 📷 Visual Elements  
- A figure titled "Trafficscenario" shows a simulated highway with the red vehicle representing the agent.  

---

## 🛠️ How toUse  
1.Install SUMO from its official website.  
   - [SUMO Official Website](https://sumo.dlr.de/)  
2.Install Python dependencies using pip:  
```bash
pip install -r requirements.txt
```
3.Run the simulation and training scripts as per the project structure.  
4.Refer to the `report` folder for detailed documentation and analysis.  

--- 

## 📘 Citation  
No citationprovided