<!-- Original Repository Metadata
Repository: marl-trading
URL: https://github.com/heyanuja/marl-trading
Stars: 5
Language: Python
Description: a multi agent rl trading system
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Multi-Agent
Summarized on: 2025-08-02 03:53:02
-->

# Multi-Agent RL TradingSystem (0⭐)

## 🌐 Repository Link  
https:// github.com/he yanuja/mar l-trading  

## 🧩 Category  
**PrimaryCategory: Multi-Agent**  
- Systems involving multiple autonomous agents interacting within a shared environment  
- ** Evidence**: Foundkeywords: multi-agent, multi agentenvironment, portfolio management  
- Additionalrelevantcategories: ReinforcementLearning, FinanceSimulation  

## ✍️ Description  
This project implements a multi-agent reinforcement learning (MARL) framework for trading in simulated financial markets. It uses ProximalPolicyOptimization (PPO) to train agents to execute trading strategies by learning to buylow, sellhigh, andmanageportfolios while accounting formarketimpact. The system includes a customOpenAIGym environment, visualization tools, and results showing agent adaptation to marketvolatility. Key visualizations include training dashboards, return analyses, and price evolution animations.

## 📘 Paper Source  
No paper sourcementioned  

## 🔍 Method/ Approach  
The system employs a **multi-agent reinforcementlearning** framework with the following components:  
- A **custom OpenAI Gym environment** simulates market dynamics with three tradable assets and incorporates price impact models.  
- Agents use **PPO (Proximate Policy Optimization)** for continuousactionspaces, enabling them to learn optimal trading policies.  
 - An **actor-critic neural network architecture** is utilized, where the actor selects actions and the critic evaluates their value.  
  - **Moving window advantageestimation** improves policy updates by focusing on recent experiences.  
   - **Experience replay** stores past interactions to enhance learning efficiency.  
    - Portfolio management and risk control mechanisms are integrated into the agent’s decision-making process.  

## 💡 How toUse  
### Installation  
```bash  
git clone https:// github .com /heyanuja /marl-trading  
cd marl-trADING  
python - m venvvenv  
source v env/bin/ activate  
pip install-r requirements.txt  
```  

### Usage  
To train theagent:  
```python  
python train .py  
```  
For analysis and visualization:  
Navigate to `notebook s/analysis .ipynb`, which contains detailed performance metrics and insights from the training process. 

## 🎓 Citation  
No citationprovided