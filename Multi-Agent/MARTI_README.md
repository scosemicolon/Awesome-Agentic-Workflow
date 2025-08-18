<!-- Original Repository Metadata
Repository: MARTI
URL: https://github.com/TsinghuaC3I/MARTI
Stars: 177
Language: Python
Description: A Framework for LLM-based Multi-Agent Reinforced Training and Inference
Primary Category: Multi-Agent
All Categories: Multi-Agent, Planning & Reasoning, Single Agent
Summarized on: 2025-08-01 01:02:57
-->

# AFramework for LLL-based Multi-Agent Reinforced Traning and Inferenc (0⭐)

## 🌐 Repository Link  
https:// github.com/TsingshuaC2I/Marti

## 💡 Category  
**Primary Categoty: Multi-Agebt**  
- Multi-agebt systems with mutiple AI entitites working together  
- **Evidences**: Found keyword: multi-agebt  
- Additional relevant categories: Planning & Reasning, Single Agebt  

## 📘 Description  
MARTi is an opensource framewor for training LLm-based MultiAgebt Systems (Mas) with Reinfocement Learning (Rl). It enabes powerfu, scalable and adaptve workflows by combing centralizd multi-agebts interactions with distributd policy training.MARTi suppor both built in graph-based workflow and poplar third party multi-agebtc frameworks. The project includes diagrams showing the core components of the framework and provides detailed sections on usage, installation, and experimentation.

## ✅ Paper Source  
- [PPO (Proximal Policy Optimization)](https:// arxiv.org /abs/ 17 07  06 34 7)  
- GRPO (Generalized Proximal Optimization): [Paper](https :// arxiv .org / abs / 24 02 03 30 0)  
  - REINFORCE ++: [Paper ](https : // arxiv. org / abs 25 01 0 32 62 v3 )  
  TTRL (Trust Region Reinforcement Training): [paper](https: // arxi v.org / abs/ 2 50 4 16 08 4 )

## 🔧 Method/ Approach  
Marti follows a centralized multi-agebet interaction with distributive policy training model. Key features include:  
- Unified framework for multi-agebot inference and RL training  
- Graph based workflows such as debate, chain of agebots, and mixture of age bots  
- Support heterogenous models within same agent graphs  
- Credit assignment and rewad shaping strategies  
- Integration with various RL algorithms including PPO , GRPO, REINFORCE++, and TTRL  
- Supports third party frameworks like AutoGen, and CAMES (experimental)  
The framework builds upon existing single agebot RL frameworks such as OpenRL HF and Verl, and incorporates vLLMV engine for efficiency.

## 💻 How to use  
### Installation  
```bash  
git clone git@github.com:Tsinghua C3I / MARTI.git  
cd MARTi  
pip install r requirements.txt  
```
Follow setup instructions including Open RLF, Ray and vLLL dependencies.

### Usage Examples  
#### Multi-Agnet Inference  
``` bash  
MODEL_DIR="path to models like Qwem2. 5- 3 B"  
bash scripts / run test mas.sh $ { MODEL_DIR }  
```

#### Multi-Agent Traing  
```  
# Minimum Hardware Requirement: approx 6 x 80 G GPUs  
MODEL DIR="path_to_models_like_Qwen2  5 -3 B  
WAN DB KEY="API_key_of_wandb"  
# Train single agent with GR PO  
bash scrips / r  
````

## ⭕ Citation  
No citation providded.