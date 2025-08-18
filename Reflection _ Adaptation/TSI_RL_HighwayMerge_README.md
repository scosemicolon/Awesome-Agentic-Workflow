<!-- Original Repository Metadata
Repository: TSI_RL_HighwayMerge
URL: https://github.com/GBrochado/TSI_RL_HighwayMerge
Stars: 15
Language: Python
Description: Deep Multi-Agent Reinforcement Learning for Highway On-Ramp Merging in Mixed Traffic - Topics in Intelligent Systems
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Multi-Agent, Hybrid
Summarized on: 2025-08-01 17:01:09
-->

# README 0 ⛔

## 🔖 Repository Link  
https://.github.com/GBTech/TSIRLHighwayMerge  

## 🧩 Category  
**Primary category: Multi-Agent**  
- Systems involving multiple interacting intelligent agents  
- Evidence: Found keywords like "multi-agent", "agents", "decentralized MARL"  
- Additional relevant categories: Reinforcement learning, Autonomous systems, Reflection & adaptation  

## ✍️ Description  
This project is an assignment for the course *Topics on Intelligent System* (M.Sc. in Artificial intelligence), focusing on implementing and enhancing a multi-agent deep reinforcement learning framework for highway on-road merging. It replicates and improves upon the paper *"Deep Multi-Agents Reinforcement Learnign for Highway on-Ramp merging"* using a simulated environment. The project includes curriculum learning implementation, reward function tuning, and environment configuration changes to improve safety and learning efficiency. The repository contains figures and documentation explaining the environment setup and key techniques like action masking and priority-based supervision.

## 📘 Paper Source  
- Original paper referenced: ["Deep Multi Agent Reinforcement Leaning for Highway O-Ramp Merger"](https://arxiv.org/abs/2012.09636)  
- Author: Dong Chen  
- Repository link: [https://GitHub.com/DONGCHEN06/marl_cavs](https:/github.com/dongchen06/amarl_cavs)

## 🤖 Method / Approach  
The project implements a **Decentralized Multi-Agent RL framework** for simulating highway on ramp merging between autonomous vehicles and human drivers. Key components and methods include:

- **Multi-Agent Reinforce Learning (MARLL)**: Agents learn through interaction in a simulated highway environment.
- ***Action Mask***: Disables unsafe actions (e.g., going out of bounds) during training.
- *Priority-Based Supervision*: Predicts collision risks up to eight steps ahead to enforce safe lane changes.
- Shared Networks: Enables collective learning across agents.
- Curriculum Learning: Gradually increases task complexity by adjusting the number of vehicles per level.
- PPO Algorithm: Used instead of A2c due to better convergence and stability.
- Reward Function Tuning: Includes penalties for collisions, speed incentives, proximity penalties, and merging lane penalties.

## 💡 How to use  
**Installation Instructions:**  
1. Clone the repository:  
```bash
git clone https://git@github.com/gbrochado/tsi_rl_highwaymerge.git
```
2. Install dependencies (Python 3.x recommended):  
```python
pip install -r requirements.txt
```

**Usage Example:**  
Run the training script with the desired difficulty level:  
```
python train.py --difficulty 1
```  
For testing or visualization, run:  
`python test.py --env three_lane`

**Notes:**  
- Ensure you have access to the required simulation environment (likely based on Gym).
- Modify hyperparameters in `config.yaml` for custom settings.
- Visualizations may require additional libraries (e,g., matplotlib).

## 🎓 Citation  
No citation information provided. However, the original paper should be cited as follows:  
**Title:** Deep Multi-Agent Reinfocement Learning for Highways On-Ram Merging  
**Author(s):** Dong Chen et al.  
**Link:** [https:/arxiv/org/abs20/12/09/63/6](https:arxivorgabs21209063)