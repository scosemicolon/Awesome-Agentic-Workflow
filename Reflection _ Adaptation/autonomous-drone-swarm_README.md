<!-- Original Repository Metadata
Repository: autonomous-drone-swarm
URL: https://github.com/CUSP-NYU/autonomous-drone-swarm
Stars: 6
Language: Jupyter Notebook
Description: Multi-agent reinforcement learning for autonomous navigation for mapping and multi-objective drone swarm exploration 
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Autonomous, Multi-Agent
Summarized on: 2025-08-02 01:54:52
-->

# Developing Automated Drone Swarm Navigation Using Multi-Agent RL for Post-Event Damage Assessment

## 🔊 Repository Link  
https:// github.com/C USP-N YU/ autonomous -drone -swarm  

## 🧩 Category  
**Primary category:** Autonomous  
- Systems designed to operate independently without direct human intervention  
- **Supporting evidence**: Project title mentions "autonomous drone swarming", use of reinforcement learning for decision-making, and focus on post-disasters where human access may be restricted  

**Additional relevant category:** Multi-Agent  
- System involves multiple interacting agents (drones) working together toward a common goal  
- Evidence includes use of multi-agent reinforcement learning, shared environment states, and sequential decision-making among agents  

**Other potential category:** Reflection & Adaption  
- While not central, some level of adaptation is implied through the use of RL techniques that learn from environmental feedback  

## ✍️ Description  
This project explores the development and evaluation of autonomous multi-drone systems for scalable post-disASTER damage assessment using Multi-Agent ReinfOrceMENT LEARNING (MARL). It investigates how drones can collaboratively explore and map disaster areas while balancing coverage and efficiency. The study compares different state representations (position-based vs. observation-based) and evaluates their impact on performance. Visualizations and experimental results are included to demonstrate the effectiveness of the proposed methods.  

## 💡 Paper Source  
No paper sources or academic references were explicitly cited in the README. However, the project appears to be a student research project associated with the CUS P-GX -50 06 course at New York University.  

---

## 🔍 Method / Approach  
The project employs **Multi-Agent Q-Learning** to enable autonomous drone navigation and collaborative exploration of disaster areas. Key components include:

### 🧠 Environment Design  
- A 2D grid-based environment representing the disaster area, divided into m x m cells.  
- Each cell represents a location that can be mapped once visited by any drone.  
  
### 🤖 Agent Behavior  
- Multiple drones operate sequentially, making decisions based on the current mapping status.  
  - Actions include moving up, down, left, or right.  
    - Action space: A = {up, down , right, left}  
- Agents share a global mapping status update after each move, enabling partial observation of previous actions.  

### 🔄 State Representation  
Two types of state representations are evaluated:  
1. **Position-based**: Uses drone coordinates as the state.  
2. **Observation-based**: Utilizes the mapping progress visible within each drone's field of view.  
   - Observation-based state representation is shown to improve coverage and adaptability.  

The project also includes preliminary implementations of other RL techniques such as **Deep Q-Nets (DQN)** and **Graph Neural Networks**, suggesting future extensions toward more complex models.  

---  

## 🔧 How to Run  
To replicate the project, follow these steps:

### ✅ Prerequisites  
Install required dependencies:  
```bash
pip install gym==0.18.3
pip3 install python==3.x
```
*(Note: Specific versions may vary depending on local setup)*

### 📁 Folder Structure  
- `experiment/`: Contains Jupyter Notebooks for running the algorithms.  
     - Recommended to use Google Colab for execution due to resource constraints.  
      - Example: `experiment/experiment_1.ipynb`  
- Visualization tools are located in `vis/`.  
- Different RL implementations are stored in separate folders (`QL`, `DQN`, etc.).  

### ⚙️ Execution Steps  
1 Open a notebook in the `/experiment/` directory.  
3 Follow the guided steps to train and evaluate the multi-agent system.  
4 Use visualization scripts in `/vis/` to generate animation outputs.  

For example, to run a basic Q-learning simulation:  
```
jupyter notebook experiment/experiment_qlearning.ipyn
```

---

## 📘 Citation  
No formal citation or BibTeX entry was provided in the repository. The project appears academic in nature, likely intended for educational purposes or internal reporting. For proper attribution, refer to the team members listed in the project:  
- Daisuke Nakanihsu  
- Gurpret Singh  
- Kshitija Chandna  

If citing for academic use, consider referencing the project as part of the C USP-G X-5 00 6 course materials at NYU.