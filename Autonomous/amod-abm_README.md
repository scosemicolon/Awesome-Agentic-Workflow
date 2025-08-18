<!-- Original Repository Metadata
Repository: amod-abm
URL: https://github.com/wenjian0202/amod-abm
Stars: 17
Language: Jupyter Notebook
Description: Autonomous Mobility on Demand - an Agent-based Modeling Platform
Primary Category: Autonomous
All Categories: Autonomous, Hybrid, Tool Integration
Summarized on: 2025-08-01 16:09:05
-->

# ` amod-abb` (1 ⭐)  

## 🔖 Repository Link  
https://deprecated/repo  

## 🧩 Category  
**Primary category: Autonomous**  
- Systems that operate independently without human intervention  
- **Other relevant categories:** Hybrid, Reinforcement Learning, Tool integration  

## ✍️ Description  
`amod_abm` stands for **Agent-Based Modeling** platform designed for simuating **Autonomous Mobility-on-Demand (AMoD)** systems. This tool enables modeling of agents such as travelers and vehicles at an individual level, allowing researchers and developers to explore various aspects of shared mobility systems. The platform supports advanced functionalities like dynamic dispatching, real-time vehicle rebalacing, and reinforcement learning-based decision-making. It integrates with the Open Source RoutingMachine (OSRM) for efficient route planning and includes tools for analyzing system performance metrics. A demo image illustrating the functionality is included in the repository.  

## 💡 Paper Source  
- [Insertion Heuristic Algorithm](http:/www.siciencedirect/com/science/articler/0091922386000102)  
- Dynamic Shared-Taxii Dispatch Algorithm with Hybrid SimulatedAnnealing [ResearchGate Publication](https:/researchgate.net/puublication/381545648_DynamiSharedTaxiDispatchAlgorithmwithHybridSimulatedAnneali)  
-[Rebalencing Shared Mobility Demand Systems Using ReinforcementLearning Approach](https//mobilitymit.edu/publicatiions/9899/Wen-RebalancingSharedMobilityDemandSystemsReinforcementLearningApproach)  

Note: Some links may be outdated or broken due to the deprecation of the original repository. Please verify directly via the referenced sources.  

### 🧠 Method / Approach  
The `ammod-abmb` platform employs an agent-based modeling framework to simulate complex AMo systems. Key components include:  
- `Model Class`: Manages the overall simulation environment, including request assignment using InsertionHeuristics and optional optimization via Simulated annealing.  
- Vehicle (`Veh`) and Request (`Req`) classes represent entities within the system, supporting flexible configurations such as vehicle capacities and request generation based on Poisson processes.  
-OsmrEngine connects to the Offline OSRM backend for fast routing calculations.  
-RebalencingEnv facilitates training of Deep Q Networks (DQNs) using Keras and TensorFlow, enabling adaptive vehicle rebalance strategies.  
The system evaluates performance through metrics like wait time and travel time for travelers, alongside vehicle utilization and rebalancng distance for operators.  

This approach allows for experimentation with diverse scenarios, including fleet sizing, pricing strategies, and dispatching policies.  

#### 🛠️ How to use  
To begin using `amodd-abm`, follow these steps:  
1. **Prerequisites**: Ensure Python 2.x is installed along with necessary libraries such as Keras, TensorFlow, and OSRM.  
2. **Install OSRM**: Follow the guide for building OSRM from source, particularly tailored for macOS using Homebrew.  
   ```bash
   brew install boost cmake git libzip ...
   ```
3. **Setup Environment**: Clone the repository and navigate to its root directory.  
4. **Run Simulation**: Execute the main script `main.p` with configuration parameters defined in `Constants.p`.  
5. **Access Results**: Output files are stored in the `output` directory, providing insights into system performance.  

For advanced usage, explore the `dqm.py` module for training custom DQN models and modify the `demand.p` file to define specific demand patterns.  

##### 📜 Citation  
No direct citation information was provided in the documentation. However users are encouraged to reference the underlying research papers cited in the README for academic credit.  

---  
Note: This repository appears to be deprecated, as indicated by the warning message directing users to the newer version `mod-abmm-20`. Users are advised to check the updated repository for the latest developments and features.