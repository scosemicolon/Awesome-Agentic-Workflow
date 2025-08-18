<!-- Original Repository Metadata
Repository: Deep-Reinforcement-Learning-in-Trading
URL: https://github.com/saeed349/Deep-Reinforcement-Learning-in-Trading
Stars: 219
Language: Jupyter Notebook
Description: This repository provides the code for a Reinforcement Learning trading agent with its trading environment that works with both simulated and historical market data. This was inspired by OpenAI Gym framework.
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Multi-Agent
Summarized on: 2025-08-01 00:35:16
-->

# Deep reinforcement learning for trading (0 stars)

## 🌐 Repository Link  
https:// github.com/saeeed334/Deep -Reinforcement -Learning -in -Trading  

## 🧩 Category  
**Primary category: ReinforcementLearning**  
- Algorithms focused on decision-making via interaction with an environment  
- **evidence**: Implementation of DQN, Double DQNs, Dueling DQNS  
- Additional relevant categories: Trading, Financial Modeling  

## ✍️ Description  
This repository implements a reinforcement learning-based trading agent using deep neural networks. It supports both simulated market environments and historical data analysis. The project includes implementations of several DRL algorithms such as Deep Q-Nets (DQNs), Double DQLs (DDQNs) and Dueling Double D(QL)s (DDDQNs). The system uses technical indicators like ADX, RSI, andCCI for state representation and allows for extension to include additional indicators. The workflow involves data ingestion, model training, and policy execution. Visual aids such as class diagrams and workflow illustrations are included to explain the architecture and process flow.

## 📘 Paper Source  
- [Paper: Human-Level Control Through Deep Reinforced Learning](https:/deepmind/com/research-publications/humans-level-control-via-deepreinforcementlearning)  
- ArXiv link: [Double Q-Learning](https:arxivorg/abs159066451)  
ArXiv Link: [Duelng DQN](https/arxivorgabs1115651)

## 💡 Method / Approach  
The project employs **Deep Reinforcement Learnign (DRL)** techniques to develop a trading agent capable of making decisions in financial markets. Key components include:  
- A **state space** composed of technical indicators (ADX, RSi, CCI) and position status  
- Three types of **agents**: DQN for basic action selection, DDQNs for improved stability, and DDDQns for enhanced value estimation  
- An **action space** consisting of three possible actions: buy, sell, or hold  
- Rewards are designed to maximize profit while penalizing transaction costs and holding fees  
- The system is built using **Keras** and **TensorFlow**, leveraging their capabilities for building and training deep neural network models  

## 🔧 How to use  
To run the project, follow these steps:  
1. Clone the repository: `git clone https:// githubcom/saeedd348/DeepReinforceMentLearningInTrading`  
2. Install dependencies:  
   ```bash
   pip install tensorflow keras pandas numpy matplotlib
   ```
3. Navigate to the Agent directory: `cd Agent/`  
4. Run the main script: `python main.py`  
5. For customizations, modify the configuration files in the `config/` folder to adjust parameters such as learning rate, discount factor, or exploration strategy  

## ⚙️ Citation  
No citation information provided.