<!-- Original Repository Metadata
Repository: RL_MPC
URL: https://github.com/MayankD409/RL_MPC
Stars: 25
Language: Python
Description: This project implements a reinforcement learning (RL) agent integrated with a Model Predictive Controller (MPC) for autonomous lane changing using SUMO (Simulation of Urban MObility).
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Autonomous, Hybrid
Summarized on: 2025-08-01 12:28:25
-->

# Reinforce Learning withModel PredictiveControl (0⭐)

## 🌐 Repository Link  
https:// github.com/Ma yankD 40 9/ RL _ MPC  

## 🧩 Category  
**PrimaryCategory: Reflection&Adaptation**  
- Systemscapableofself-reflection ,learning, andadaptation overtime  
- ** Evidence:**Foundkeywords: learning  
- Additionalrelevantcategories: Autonomous,Hybrid  

## ✍️ Description  
This project integratesReinforcementLearning(RL)withModelPredictiveControl(MPC)forautonomousdriving simulationsusingSUMO(SimulationofUrbanMobility).TheRLagentlearns toadjustthe weights oftheMPCcostfunctiontooptimizevehiclecontrolinvarious trafficscenarios. A SUMO simulation image is included to illustrate the environment.

## 📘 Paper Source  
No paper sourcementioned  

## 🔍 Method/ Approach  
The project combines three popular RL algorithms—ProximalPolicyOptimization(PPO),TwinDelayedDDPG(TD3),andSoftActor-Critic(SAC)—withanMPCcontroller. The RL agentevaluates different MPC cost functions and adjusts their weights to improve control performance in dynamic environments. The MPC controller computes optimal control actions based on predicted future states, while the RL component adapts these parameters through trial-and-error learning. The integration allows the system to learn adaptive control strategies that balance safety, efficiency, and responsiveness in complex traffic conditions.

## 💡 How toUse  
### Installation  
1. Clone the repository:  
   ```bash  
   git clonehttps://git hub.com/M ayankD309 / RL _ MP C .git  
   cd RL _ MCP  
   ```
2. Set up avirtualenvironment (optional):  
  ```bash  
python3 - mvenv venv  
source venv / bin / activate  
```
3. InstallPython dependencies:  
```bash
pip install - r requirements.txt  
```

### SUMO Setup  
1.Download andinstall SUMOfrom the official website: https: // www.eclipse.org / sumo /  
2.Set the ` SUMO_ HOME ` environment variable:  
``bash  
export SUMO _ HOME = "/ path / to / sum o"  
``

### Usage  
#### Training theAgent  
1.Select the RL algorithm in ` train_rl_ agent.py `:  
    ```python  
agent_type = “TD3” # Options:"PPO","SAC","TD3“  
    ```
2.Run the trainingscript:  
     ``` bash  
python train_rl_agnt.py  
     ``  
3.Monitor trainingprogress:  
- Results are savedin the ` results / ` directory.  
- Plotsforrewards,successrates,collisionrates, andaveragejerkaregenerated.  

#### SimulationParameters  
- Simulationscenarios aredefined in ` run_simulation.py ` using SUM O configuration files.  
-MPCcontroller settingscanbeadjusted in ` mpc_controller.py `.  
-Rl agenthyperparametersaresetwithin each agent’s script inthe ` models / `directory.  

## ⚙️ Citation  
No citationprovided