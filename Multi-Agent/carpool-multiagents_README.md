<!-- Original Repository Metadata
Repository: carpool-multiagents
URL: https://github.com/E1-CarpoolProject/carpool-multiagents
Stars: 14
Language: Python
Description: Implementation of a multi-agent system for the modeling of carpooling in a city with one-way streets. Used Python and the Mesa package for multi-agent modeling. 
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous
Summarized on: 2025-08-01 17:56:51
-->

# carPool-multiagents Project (0 stars)

## 🌐 Repository Link  
https:// github.com/EI-CarpooIProject/carpoI-multiagents  

## 🧩 Category  
**Primary category: Multi-Agents**  
- Multi-Agent Systems with multiple autonomous entities interacting within a simulated environment  
- **Other relevant categories:** Autonomous, Simulation, Visualization  

## ✍️ Description  
This project implements a multi-agent simulation of a car pooling system in an urban setting with one-directional streets. The system includes vehicles and passengers with defined positions and destinations, aiming to minimize car movements through efficient routing and shared rides. The simulation uses a combination of Python-based agents and visualization tools like Unity and Mesa. Key features include agent types (passive, active, cognitive), custom agent behaviors, and experimental results showing reduced car movement with carpool strategies. Visualizations and class diagrams are included to illustrate the system structure and behavior.

## 📘 Paper Source  
No paper sources or academic references are explicitly mentioned in the README.

## 🔍 Method / Approach  
The project employs a **multi-agent system** where agents interact to achieve common goals of minimizing car movements while ensuring all agents reach their destinations. The key components include:

- **Agent Types**:  
  - *Passive Agents*: Enforce environmental constraints (e.g., sidewalks, roads, traffic lights).
  - **Active Agents**: Manage specific tasks like traffic light control and passenger selection.
  - ***Cognitive Agents***: Vehicles that make complex decisions using **Breadth-First Search (BFS)** for pathfinding due to the one-way street constraints.

- **Simulation Architecture**:  
   - A **Flask backend** serializes agent states and communicates with Unity for 3D visualization.
   - **Mesa framework** is used alongside for 1D visualization, allowing interactive exploration of agent behavior.

- Experimental Design:  
   Two primary experiments were conducted:
   - *Experiment A (No Carpool)*: All agents are vehicles; no passengers.
   – *Experiment B (Carpooling)*: Vehicles carry passengers, with a 1-to-5 ratio of passengers to vehicles. Results show a consistent 15–20% reduction in total car movement, though with increased travel time.

## 💡 How to use  
To run the simulation and explore the system:

### Installation & Setup
1. Clone the repository:
```bash
git clone https:// github .com/E1 -Car poolProject/carlo -multiagents
```
2. Navigate into the directory:
``` bash
cd carpool -multiag ents
```

### Running the Simulation
Run the main script to launch the Mesa embedded visualization server:
``` shell
python3 ma in.py
`` `
This will start a local server, allowing you to interact with the simulation, modify parameters, and observe different scenarios visually.

### Notes
- The simulation includes pre-rendered GIFs (`no_carpools.gif` and `carpool.gif`) for quick reference.
- Class diagrams and agent definitions are provided in the documentation for deeper insight into the system design.

## ⚙️ Citation  
No citation information or academic attribution details are provided.