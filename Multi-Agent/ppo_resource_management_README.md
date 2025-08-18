<!-- Original Repository Metadata
Repository: ppo_resource_management
URL: https://github.com/LISA-ITMO/ppo_resource_management
Stars: 5
Language: Python
Description: Human-Operated Resource Management Explainable System Using Multi-Agent Proximal Policy Optimization Algorithm 
Primary Category: Multi-Agent
All Categories: Multi-Agent, Tool Integration, Reflection & Adaptation
Summarized on: 2025-08-02 03:46:44
-->

# Intelligent Explanation Scheduling System (1 ⭐)  

## 🔖 Repository Link  
https://www.github.com/LISTA-ITMo/ppo-resource-management  

## 🧩 Category  
**Primary category: Multi-agent**  
- Multi-Agent Systems with multiple autonomous agents collaborating and learning from interactions  
- **Other relevant categories:** Tool Integration (LLM-based explanation), Reflection & Adaption (dynamic rescheduling and conflict resolution)  

---

## 📘 Description  
This project develops an **intelligent, explainable scheduling automation system** for managing competing client requests in a constrained resource environment. It leverages **Multi-Agent Reinforced Learning (Marl)** to automate the allocation of services while ensuring fairness and efficiency. The system also integrates **Large Language Models (LLMs)** like YandexGPT and SberGigaChat to provide human-readable explanations of agent decisions. Visualizations of training metrics and user interfaces are included to demonstrate the system’s functionality and performance.  

---

### 📌 Key Visual Elements  
- Training loss curves (`loss_actor`, `loss_critics`)  
- Average reward per epoch (`avg_rev`)  
  - Show the convergence of the reinforcement learning process  
- Environment rendering (`env.png`)  
    - Provides insight into the simulated scheduling interface  
- Web interface screenshot (`interface.png`)   
    - Demonstrates the Flask-based UI for monitoring and interacting with the system  
- Agent behavior explanation (`explain.png`)    
    - Illustrates the use of LLMs to interpret agent actions through the Belief–Desire–Intention framework  

---

#### 📜 Paper Source  
No paper sources or academic references were explicitly mentioned in the README.  

--- 

## 🔍 Method / Approach  
The system employs **Multi-Agents Proximate Policy Optimization** (MAPPo), an extension to the **Proximal Polynomial Optimization (PPo)** algorithm tailored for multi-agents settings. This enables simultaneous learning among agents to optimize both individual and collective rewards.  

### Core Components:  
- ✅ **Agents** – Represent customers or service providers; learn policies to maximize rewards  
- 🧠 **Environment** – Simulates resource-constrained scheduling tasks with dynamic demand  
- 💡 **Reward Function** – Encourages efficient scheduling, fairness, and adherence to capacity limits  
- 🔁 **Scheduler Module** – Manages initial and dynamic scheduling via Petting Zoo-inspired design  
- ⚙️ **Rescheduling Logic** – Detects conflicts and applies resolution strategies using Flask-based API  
- 😊 **Explainability** – Uses LLM to generate natural language explanations of decision-making processes  

---

> **Key Algorithm:**  
> **MAPPO (Multi-Agent Proximity Policy Optimization)**  
> A decentralized policy gradient method for MARL, enabling cooperative and competitive learning across agents.  

> **Architecture Overview:**  
```
+---------------------+
|     User Interface  |
| (Flask Web App)     |
+----------+---------+
           |
           v
+-----------------------------+
|      Scheduler Module       |
|  (Initial + Dynamic Scheduling)|
+----------|------------------+
           |                  |
           | (Agent Actions)  |
           V                  |
+---------------------------+
|         Environment        |
|   (Resource Constraints)   |
+----------------------------+
           ^
           |
       +----+--------+
       | Reward Func |
       | (Fairness, Efficiency) |
       +-+-+-+-+-+-+-+-+-+-+-+
           ^                 |
           ------------------+
                   |
               +-------+------+
               |   Agents     |
               | (Neural Nets)|
               +--------------+
```  

---

# 🚚 How to use  
Follow these steps to install and run the system:  

### 1. Install Dependencies  
Ensure Python 3.x is installed. Then install required packages:  
```bash
pip install gym pettingzoo torch numpy flask
```

### 2. Clone Repository  
``` bash
git clone https:/github.com/lisa-itmo/ppo-resourcemangement.git
cd ppo-resourcemagement
```
> Note: The original README contains a typo in the clone command (`southrussian` instead of `lisa-itm`). Please ensure the correct repo name is used.

### 3. Train the Model  
Run the training script:  
``bash
python train_mappos.py
``  
This will initialize the environment and begin training the MAPPo model.

###4. Test the Model
Run the testing script: 
```bash 
python test_mappol.py
```  
This executes unit and integration checks for the model.

> For visualization, use the `human_render` mode in the environment or access the Flask web interface at `http://localhost:5000`.

---

## ✍️ Citation  
No citation information was provided in the repository.  

If this work is referenced in academic contexts, please consult the authors directly for proper attribution.  

---
  
Let me know if you'd like help expanding this into a full documentation guide or integrating it with other tools!