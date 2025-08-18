<!-- Original Repository Metadata
Repository: Artificial-Life-Simulator
URL: https://github.com/BLayman/Artificial-Life-Simulator
Stars: 53
Language: C#
Description: An ecologically inspired multi-agent system. Agents are designed with neural network based decision making, and complex resource requirements.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Multi-Agent
Summarized on: 2025-08-01 06:47:33
-->

# Eco Simulator (0 stars)

## 🌐 Repository Link  
https://www.github.com/Blayman/Artificial-Life Simulator

## 🔍 Category  
**Primary category:** Multi-Agent  
- Multi-Agent Systems with autonomous agents interacting within an ecosystem-like environment  
- **Supporting evidence**: The project explicitly describes a multiagent system where agents interact with each other and the environment using neural networks  

## 📘 Description  
Eco Simulator is a multi-agents-based simulation framework designed to model an ecosystem using a 3D grid. It features agents with neural networks that determine their behaviors, including resource acquisition, movement patterns, reproduction strategies, and interactions with other entities. The simulation includes three distinct demos showcasing evolutionary adaptation, cooperative dynamics, and complex ecological relationships. The project includes visualizations of agent populations and resource flows, enhancing the understanding of emergent behaviors in simulated ecosystems.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 🔧 Method / Approach  
The Eco Simulator employs a **multi-agent system** where each agent operates independently and interacts with its environment and other agents. Key components include:

- **Neural Networks**: Agents utilize neural networks to process environmental data, internal states, and inter-agent communications to decide on actions.
- **Resource Management**: Agents collect and manage resources essential for survival and reproduction.
- - **Simulation Loop**: Each agent takes turns executing actions based on their neural network outputs, with constraints on action execution time.
- Three demos illustrate different aspects of the system:
  - **Demo 1**: Evolutionary adaptation using k-means clustering to group genetically similar agents.
  - Demo 4: Resource dependency and cooperation between species.
  The system supports customization via Unity, allowing developers to modify agent behaviors and simulation parameters.

## ✅ How to use  
### Installation  
1. Clone or download the repository:  
   ```bash
   git clone https://git@github.com/blayman/artificial-life-simulator.git
   ```
2. Extract the `Eco Sim Build` ZIP file inside the cloned directory.
3. Run the `ecoNet.exe` executable located in the extracted directory to launch the simulator.

### Development Setup  
1.Install [Unity](https://unity.com/download).
2.Open the project in Unity and use MonoDevelop/Visual Studio for editing.
3.Modify the `Creature`, `Ecosystem`, and related classes to customize agent behaviors.
4.Be mindful of the `Copier` class, as changes to `Creature` or its subcomponents must be reflected here to avoid reference errors during replication.

### Running Experiments  
1.Enable the `ExperimentRunner` object in the hierarchy.
2.Configure parameters in the `experimentRunner` class.
3.Run simulations and observe results through the UI.

## ⚙️ Citation  
No citation information or academic attribution details were provided in the repository.