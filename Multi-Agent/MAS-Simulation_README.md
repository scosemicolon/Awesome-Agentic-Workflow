<!-- Original Repository Metadata
Repository: MAS-Simulation
URL: https://github.com/TUHH-ICS/MAS-Simulation
Stars: 7
Language: MATLAB
Description: A library for simulation of multi-agent systems under non-ideal communication
Primary Category: Multi-Agent
All Categories: Multi-Agent, Tool Integration
Summarized on: 2025-08-02 00:30:35
-->

# WiMAT - **Wireless** **Multi-Agents** **Simulation** Library (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/T UHH- ICS / MAS-Simulation  

## 🧩 Category  
**Primary category: Multi-agent**  
- Multi-agents systems with wireless communication and stochastic network behavior  
- ** Evidence:** Found keywords like "multi-agent", "wireless", "stochastic network effects", and "information dropouts"  
- Additional relevant categories: **Tool integration**, **Simulation framework**

## 📘 Description  
WiMAS is a MATLAB-based simulation library designed to model wireless multi-agent networks with stochastic communication effects. It allows researchers and developers to simulate complex scenarios involving multiple autonomous agents interacting over unreliable wireless channels. The library provides flexible tools for defining agent behaviors, network topologies, and dynamic models, making it suitable for applications in robotics, distributed control, and networked systems. The documentation includes detailed explanations of the architecture and example simulations demonstrating various use cases.

## 🎓 Paper Source  
[![Zenodo DOI](https:\/\/zenodo\.org\/badge\/DOI\/10\.5291\/zenodo\.\d+\.svg)](http://doi\.org\/\/10\.\52\.\81\/ zenodo\..11\.\11\.86\.\66)  
- DOI: [10 .52 81 / zenodo .11  11   86  66 ](https :// doi .org /10 /52 /81  / zenod o .1 0  0 )  

## 💡 Method / Approach  
WiMAT employs an object-oriented design in MATLAB to enable modular and extensible simulation of multi-agent wireless systems. Key components include:

- **BaseAgent** and **BaseNetwork** as abstract classes providing interfaces for agent behavior and network communication.
- **Network Models**: Implements different types of communication networks including:
  - Ideal Network (no packet loss)
  - Bernoull i Network (packet loss modeled via Bernouli distribution)
  – Markov Network (channel state transitions modeled via Markov chains)
  — Sinr Network (signal-to-interferenc e plus noise ratio model for realistic wireless communication)
- **Agent Dynamics**: Supports various dynamic models for agents, including:
   - Linear time-invariant (LTI) systems
   -Linear parameter varying (LPV) systems 
   -General nonlinear systems
- Simulation Loop: Users implement a main loop that calls `Agent .step()` and` Network .process()` in sync, enabling multi-rate simulations through `SimulationManager`.

## 🛠️ How to use  
### Installation & Setup  
1. Clone the repository:  
```bash
git clone https:// github .com / TUHH -ICS / MAS -Simulation
```
2. Ensure MATLAB is installed with support for object-oriented programming features.

### Implementation Steps  
1) Define a network class by inheriting from `BaseNetwork`. Choose from existing implementations or create a custom one.  
Example:  
- `IdealNetwork`, `BernoullNetwork`, etc.

2) Define an agent class by deriving from ` BaseAgent`. You may either:
   a) Use predefined dynamic models from `lib/agent s/models` and override the ` step()` method for controller logic.
   b) Manually implement dynamics by overriding ` position` and` velocity` methods, utilizing dynamic systems from ` lib/dynamics`.

3) Implement the simulation loop using `Simulation Manager` for synchronization and `DataLee ch` for data logging.

### Example Usage  
```matlab
% Initialize simulation manager
simManager = SimulationManager();

% Create agents and network
network = IdealNetwork();
agents = arrayfun(@(i) ObstacleAvoid ingAgent(), 1:N, 'UniformOutput', false);

% Run simulation
simResults = simManager.run(network, agents);
```

## 🖋️ Citation  
[![](https:// zenodo.org / badge / DOI / 10 \.5 2  8 1 / z en od o \.1  \d + \.svg)] (https:// doi . org /1  $ /5  2 / 8 / zen od o /  9  3  4  5  )  
- Zenodo DOI: 1 234567890123 45 67 89 01  (example placeholder; actual DOI is provided in the README)  
Citation instruction: Please refer to the Zenodo record for proper citation details.