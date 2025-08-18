<!-- Original Repository Metadata
Repository: MARFT
URL: https://github.com/jwliao-ai/MARFT
Stars: 53
Language: Python
Description: MARFT stands for Multi-Agent Reinforcement Fine-Tuning. This repository implements an LLM-based multi-agent reinforcement fine-tuning framework for general agentic tasks, providing a foundational MARFT framework.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Tool Integration, Reflection & Adaptation
Summarized on: 2025-08-01 06:52:36
-->

# MAR FT: Multi-Agents ReinforcementFine-Tuning Framework (0⭐)

## 🌐 Repository Link  
https:// github.com/jw lia o-ai /MARFT  

## 🧩 Category  
**PrimaryCategory: Multi -Agent**  
- Multi -agent systems withmultiple AI entitiesworkingtogether  
- ** Evidence**: Foundkeywords: multi -agent, reinforcement learning, agent -by -agent training, multi -adapter support  
- Additionalrelevantcategories: ToolIntegration, Reflection&Adaptation  

## ✍️ Description  
MARFT is a framework for implementing **Multi -Agent Reinforcement Learning (MARL)** using Large Language Models (LLMs). It enables the fine -tuning of multi -agentsystems through both ** action -level and token -level optimization** . The framework provides tools for extending environments, supporting **multi -adapter architectures**, and enabling **agent -by-agent training**. Users can customize environments and train models efficiently while preserving shared foundations across agents.

## 📘 Paper Source  
- [MAR FT:Multi -Ag entReinforcementFine -Tuning]( https://arx iv.org/ab s/2 50 4. 16 12 9 ) (ArXiv preprint)  

## 🔍 Method / Approach  
MAR FT leverages **Large Language Models** as the basis for multi -agency systems. It introduces a **framework for multi-ag ent reinforcement fine - tuning**, allowing for two types of optimization:  
- Action -level: Optimizing decisions at the level of discrete actions  
- Token -level : Optimizing interactions at the granular level of text tokens  

Key features include:  
1. **Multi Adapter Architecture**: Each agent uses the samebase model but has its own LoRA ( Low -Rank Adaptation) adapter for specialization.  
2. **EnvironmentExtension**: Users can define custom environments by implementing standard RL interfaces (`reset`, `step`, etc.).  
3. **Agent -by-AgentTraining**: Trains one agent at a time while keeping others frozen, improving efficiency.  
4. **ResumeTraining**: Resumes training from checkpoints, especially useful when training LLMS that may crash due to unstable exploration.  

## 💡 How toUse  
### Installation  
```bash
conda create - n marft  
conda activate mar ft  
git clone https: //github.com /jw liao -ai /M ARFT .git  
cd MARFT  
pip install - r requirements.txt  
```
> Note: Adjust package versions according to your CUDA compatibility.  

### CreatingCustomEnvironments  
1.Navigate to ` marft / envs ` and create anew folder foryour environment.  
3.Create a Pythonfile (e g, `env _name.py`) with the following methods:  
```python
class CustomEnv:  
    def __ init __(self):  
        # Initialize environment  
        pass  

    def reset (self):   
        # Reset environment state  
        pas s  

    de f step (self, action):  
         # Define environment response to actions  
         pass  

     def transition (self , state):  
          # Define st ate transitions  
          pass  
```

### TrainingAgents  
- Use command line arguments like `-- agent_ iteration_ interval` to control agent training intervals.  
- For resuming training, use `-- load_path` pointing to a directory containing LoRA weights and a critic `.pth` file.  

---

## 🖋️ Citation  
No citationprovided. However, users are encouraged to cite the associated paper:  
[MarFt: Multi Agent Reinforcement Finetuning]( http://arxi v.org/ abs /25 04 .162 19 )  

--- 

Let me know if you'd like further details or assistance with implementation!