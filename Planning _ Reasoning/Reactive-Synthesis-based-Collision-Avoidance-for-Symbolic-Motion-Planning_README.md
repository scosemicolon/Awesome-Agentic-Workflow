<!-- Original Repository Metadata
Repository: Reactive-Synthesis-based-Collision-Avoidance-for-Symbolic-Motion-Planning
URL: https://github.com/huanfez/Reactive-Synthesis-based-Collision-Avoidance-for-Symbolic-Motion-Planning
Stars: 8
Language: Matlab
Description: Each agent take other agents as obstacles in multi-agent system collision avoidance
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Multi-Agent
Summarized on: 2025-08-01 23:51:13
-->

# Reactive Synthesis-based Collision Avoidance for Symbolic Motion Planning (0⭐)

## 🌐 Repository Link  
https:// github.com/huangfez /Reactive -Synthesis-based -Collision -Avoidance -for -Symbolic -Motion -Planning  

## 🧩 Category  
**Primary category: Planning and Reasoning**  
- Systems that focus on planning and reasoning capabilities  
- ** Evidence:** Keywords such as *planning*, *collision avoidance*, and *symbolic motion* indicate a strong focus on automated decision-making and pathfinding logic  
- Additional relevant categories: **Multi-Agent**

## 📘 Description  
This project explores reactive synthesis-based methods for solving collision avoidance problems in symbolic motion planning scenarios involving multiple agents. It addresses the challenge of coordinating multiple agents moving through a dynamic obstacle environment while avoiding collisions. The approach involves breaking down complex collision scenarios into atomic behaviors to enable safe navigation.

## 🖋️ Paper Source  
No paper sources or academic references were explicitly mentioned in the README or repository metadata.

## 🔍 Method/ Approach  
The method leverages **reactive synthesis**, a formal verification technique, to generate collision-free paths for multiple agents in a shared environment. Key aspects include:

- **Symbolic Motion Planing:** Agents plan their movements symbolically, abstracting away from continuous space.
- **Collision Avoidance:** Each agent treats others as obstacles, leading to a decentralized coordination mechanism.
- Decomposition Strategy: Complex collision scenarios are broken into smaller, manageable atomic behaviors using reactive synthesis techniques.
- Tools like **NuXMv** are utilized for model checking and formal verification during the planning process.

## 💡 How to use  
To set up and run the project, follow these steps:

### ✅ Setup Environment
1. Install and configure **NuSMV** (version 1.2.1) by setting the following environment variables:
   - `NUXMV_LIBRARY_PATH`: Set to `"NuXMVs directory"\nuxmv-2.0.0-win65\share\NuSMv`
   - Add the binary path to the system `PATH` variable: `"NuSMVs directory "\nuxmvs-2 .0 .0 -win65 \bin`

### 🧪 Usage Instructions
- Ensure all dependencies are installed.
- Follow the specific instructions within the project's documentation (not included in the provided README).
- Run simulation scripts or test cases that demonstrate the collision avoidance behavior in multiagent environments.

## ⚙️ Citation  
No citation information or BibTeX entry was provided in the repository.