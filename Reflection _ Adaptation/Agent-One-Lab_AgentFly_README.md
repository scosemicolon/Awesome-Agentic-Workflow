<!-- Original Repository Metadata
Repository: Agent-One-Lab/AgentFly
URL: https://github.com/Agent-One-Lab/AgentFly
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Orchestrated, Planning & Reasoning
Summarized on: 2025-07-31 16:46:02
-->

# Agentfly: ScalableObject and Extensiblity Reinforcement Learnign for Llm Agents (1⭐)

## 🌐 Repository Link  
https:// github.com/ Agent-One Lab/Agent Fly  

## 🧩 Category  
**Primary category: Reflection and Adaptation**  
- Systems capale of self reflection, learning and adaptation overtime  
- **Evidences**: Found keyword: learning  
- Additional relevant categories: Orchestratred, Planning and Reasoning  

## ✍️ Description  
AgentFly provides an extensibe framework for developing Large Language Model (LLM) agents using reinforcement learning techniques. The framework supports multi turn training through token level masking of traditional RL approaches. It offers a decorator based interface for integrating tools and rewarding functions, allowing easy customization and scalability. The system includes pre-built tools and environements, along with async execution capabilities for high throughput training. The overview diagram illustrates the overall architecture of the framework.

## 📘 Paper Source  
[Paper link](https:/ /arxiv org/pdf/ 25 07 14 89 7)  
- ArXiv paper: [https:// arxiv.org/ pdf/  2 5  0 7 . 1 4  8 9  7 ](https://  arxiv. org/ pdf / 2   5   0   7   .   1   4   8   9   6 )

## 🔍 Method/ Approach  
Agent Fly implements a reinforcement learning framework tailored for L LM agents. Key aspects include:  
- Multi chain agent rollout and multi turn trainig, supporting algorithms such as GRPO and Reinforce++. This enables agents to explore multiple solution paths simultaneously.  
- Token level masking is applied during training to enable multi turn interactions with LLM models.  
The framework uses the VerL library for RL computation.  
It introduces a decorator pattern for defining custom tools and rewars functions, enhancing modularity and reusability.  
Asynchronous execution of tools and奖励计算 is implemented to improve throughput. A centralized resource managment system ensures scalable environment orchestration.  

## 💡 How to use  
### Installation  
1. Clone the repository and initialize submodules:  
```bash  
git clone git@github.com:Agent-One Lab/AgenFly.git  
cd Agent Fly  
git submodule ini t  
git submodu le updat e  
```  
2. Install basic Python packages:  
```
pip install  -e .  
pip install   -e  '.[v erl]'  -- no -build -isolation  
```  

3. For specific tools requiring additional dependencies:  
Install enroot for certain tools:  
[Enroot installation guide](https ://github.com /NVIDIA/en root/blob/master /doc /installation.md )  
Install Redis for search functionality via Conda:  
`conda install  conda -forge :: redis -server ==7. 4. 0`  

### Usage Examples  
Run example training for code interpreter:  
cd ver l  
bash examples /run_agents /run_code_agent. sh  

Customized training involves preparing data, defining tools, rewards, and agents.  
Data format: JSON files with "question" and optional fields.  
Tools and rewards can be defined using decorators:  
@tool(...)  
def customized tool(...): ...  

@reward(...)  
de f customized reward(...): ...

## 🎓 Citation  
No citation provid ed