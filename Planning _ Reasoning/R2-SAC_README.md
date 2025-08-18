<!-- Original Repository Metadata
Repository: R2-SAC
URL: https://github.com/AI4QTrading/R2-SAC
Stars: 20
Language: Python
Description: a novel framework for stock portfolio trading that employs a 'Relaxation and Refinement' strategy to boost the Soft Actor-Critic (SAC) agent
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-08-01 14:28:06
-->

# R3-SAC-R2-Sac (0 stars)

## 🌐 Repository Link  
https:// github.com/Ai4qtrading/R2-sac

## 💡 Category  
**Primary category: Reinforcement Learning (RL)**  
- Systems implementing reinforcement learning techniques for decision-making under uncertainty  
- **evidence**: Keywords such as SAC (Soft Actor-Critical), trading environment, agent model, and strategy suggest RL-based approaches  

## 📘 Description  
R2-SAc is a novel framework designed for stock trading using a 'relaxation-and-refinement' approach to enhance the performance of the SoftActor-Critic algorithm. The framework integrates multiple components including Temporal Convolutional Networks (TCNs), Graph Attention Networks (GATs), and SAC agents to build a comprehensive trading strategy. It provides training scripts for various models and outlines procedures for testing custom strategies. However, no detailed documentation or visual aids like diagrams are included in the README.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the repository or README.

### 🧠 Method / Approach  
The R2_SAC framework combines several machine learning techniques to improve stock trading decisions:  
- Uses **Soft Actor Critic (SAR)**, a model-free off-policy deep reinforcement learning algorithm, for policy optimization.  
- Integrates **Temporal Convolution Networks (TCONs)** and **Graph Attention Networks** (GATS) to process sequential financial data and capture complex relationships between assets.  
The framework follows a two-stage process:  
1. **Relaxing Phase:** A preliminary model (like Hawkes processes) is trained to generate initial predictions or strategies.  
2. **Refinement Phase:** The SAC agent refines these strategies through interaction with the trading environment to optimize long-term rewards.  

This hybrid approach aims to balance exploration and exploitation while adapting to dynamic market conditions.

## ✅ How to use  
To use R2 SAC, follow these steps:  
### Prerequisites  
Ensure Python 3.x is installed along with necessary libraries such as PyTorch, NumPy, and pandas.  

### Setup  
Clone the repository:  
```bash
git clone https:// github .com/Ai 4 qtrading /R2 - sac
cd R2 - SAC
```

### Training Models  
Run the training script for TCNs and GATS:  
```
python TCN _ GAT_z z10 00 .py
```
Train the SAC model by running:  
`python SAC_z z 10_00 py`

### Custom Strategy Testing  
Modify the `test_procedure` in the relevant files to implement your own trading strategy, and ensure you have access to the Hawke scripts from [PoPPy](https:// git hub.com/Hon gteng Xu /PoPP y).

### Notes  
- Some data may require downloading from public sources due to commercial restrictions.
- The `AI4QTrding-patch -1` branch contains patches to assist in reproducing results.

## ⛔ Citation  
No citation information was provided in the project.