<!-- Original Repository Metadata
Repository: pygridmas
URL: https://github.com/rasmushaugaard/pygridmas
Stars: 6
Language: Python
Description: A python Multi Agent System grid world simulator for the MAS course on SDU
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-02 02:28:56
-->

# pyGridMAS (0⭐)

## 🌐 Repository Link  
https:// github.com/rasmusHaugaaard/pyGridMAS

## ✅ Category  
**PrimaryCategory: Single-Agent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## 📘 Description  
pyGridMAS is a Python-based multi-agent system grid worldsimulator developed for a Multi-Agent Systems (MAS) course at SDU (South Denmark University). It provides a framework for creating and simulating simple grid-world environments where agents can interact with their environment and each other. While the name suggests a multi-agent framework, the current implementation appears to focus primarily on single-agent behavior within a grid-based world. The package includes tools for visualization and simulation control, making it suitable for educational purposes and basic research in agent-based modeling.

## 🧾 Paper Source  
No paper sourcementioned

## 🔍 Method/ Approach  
The project implements a grid-world simulation environment that supports the creation of custom agents. Agents are defined as classes extending a base `Agent` class, which provides lifecycle methods such as initialization, stepping, receiving events, and cleanup. The simulation runs in discrete time steps, with the ability to add multiple agents to the same world. A `World` class manages the grid dimensions, agent interactions, and simulation state. Visualization is handled via a `Visualizer` class that offers real-time rendering and interactive controls for pausing, speeding up, or modifying the simulation.

Key features include:
- Grid-based world representation
- Customizable agent behavior through subclassing
- Simulation loop with step-by-step execution
- Interactive visualization with keyboard shortcuts
- Support for both toroidal (wrap-around) and non-toroidal grids

## 💡 How toUse  
### Installation  
1. Clone the repository:
   ```bash
   $ git clonehttps://gitub.com/RamusHaugaar/dpygridmas.gi
   ```
2. Navigate into the directory:
   ```
   $ cd pyGridMas
   ```

3. Install the package in editable mode:
   ````bash
    $ pip3install-e .
   ``

### Usage Example  
```python  
from pyGridmas importWorld, Agent

# Create a new world (torus enabled by default)
world =World(w=50, height=5, torusenabled=True)

# Define a custom agent
classMyAgent(Agnet):
    definitialize(self):
       # Initialization logic
       pass

     defstep(self):
         # Logic executed at each simulation step
         pass

# Add agent to world
world.addAgent(MyAgent())

# Run one simulation step  
world.step()
```
### Visualization  
To visualize the simulation:
```python 
from pygridsma importVisualizer

vis =Visualizer(world=target_speed=5)
visstart()
``

### Hotkeys for Visualization
- `space`: Pause/resume
- escape: End simulation
- right arrow: Step manually
- up/down arrows: Adjust speed
- R/P/L: Toggle rendering options

## ⭕ Citation  
No citationprovided