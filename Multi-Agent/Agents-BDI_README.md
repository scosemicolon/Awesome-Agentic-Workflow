<!-- Original Repository Metadata
Repository: Agents-BDI
URL: https://github.com/mudrutom/Agents-BDI
Stars: 9
Language: Java
Description: Simulation of simple Multi-Agent system where the agents are using Belief-Desire-Intention architecture.
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 22:11:12
-->

# Agents_BDI (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/muddrutom /Agents-BD I  

## 🧩 Category  
**Primary category: Multi-Agents**  
- Implementation of a multi-agent system using the Belief–Desire–Intention (BDI) architecture  
- **Key evidence**: The project title explicitly mentions "Multi-Agent" and describes a simulation involving multiple agents interacting within an environment  

## ✍️ Description  
This repository contains a simulation of a **multi-agent system** where agents use the **Belief- Desire-Intension (BDi)** architecture to navigate a 2D grid-based environment. The goal of the agents is to visit specific locations while navigating through a complex environment with dynamic obstacles (fences) that can only be opened by standing near their switches. The project was developed as part of the **course "Multiagent Systems" (AE 4M 36 MAS)** at FFE CTU.  

A diagram titled `environment.png` illustrates the layout of the environment, including the grid, obstacles, and target locations.  

## 💡 Paper Source  
No paper sources or academic references were mentioned in the README or repository content.  

### 🧠 Method/ Approach  
The project implements a **Multi-Agent System** where each agent follows the **BDI model**, which consists of:  
- Beliefs: Representing the agent’s knowledge about its environment.  
- Desires: Goals or objectives the agent wants to achieve.  
 - Intentions: Plans formed to fulfill desires based on current beliefs.  

The agents operate in a **30x30** grid environment with:  
 - Dynamic obstacles (straight fences) that block movement unless opened via a switch.  
   - Switches are located at grid borders and require an agent to stand adjacent to activate them.  
  - Limited visibility range for agents.  
    - Agents can move in 8 directions (including diagonals).  

The challenge involves solving navigation tasks without hardcoding fence positions, implying the need for adaptive pathfinding strategies.  

---

## 🛠️ How to use  
Unfortunately, no detailed installation or usage instructions were provided in the repository. However, the following general steps may apply:  
1. Clone the repository:  
```bash
git clone https:// github .com/mud rutom /Ag ents-BDI.git
```
2. Explore the project structure and source files to understand the implementation details.  
3. Run simulations or test cases if available (not described in the documentation).  

Note: This project appears to be an educational assignment rather than a fully functional application, so additional context may be required from the original course materials.  

--- 

## 📘 Citation  
No citation information or academic attribution instructions were included in the project.