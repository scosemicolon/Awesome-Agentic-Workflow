<!-- Original Repository Metadata
Repository: Godel_Agent
URL: https://github.com/Arvid-pku/Godel_Agent
Stars: 118
Language: Python
Description: Gödel Agent: A Self-Referential Agent Framework for Recursive Self-Improvement
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Reflection & Adaptation
Summarized on: 2025-08-01 02:26:16
-->

# Gödl Agent: Self-Reflective Agent Framework (0 stars)

## 🌐 Repository Link  
https:// github.com/ Arvid -pku /Godel _Agent

## 💡 Category  
**Primary category:** Planning &Reasoning  
- Systems designed for planning, logical reasoning, self-reflection, and recursive improvement  
- **Other relevant categories:** Reflection &Adaptation  

## 📘 Description  
The Gödel_agent is a self-referential agent framework that enables agents to engage in recursive self-improvement through self-aware mechanisms, self modification, and iterative optimization. It includes a visual comparison diagram showing differences between traditional agent paradigs and its unique self-reasoning approach. The framework supports custom task environments, action definitions, and evaluation metrics, making it adaptable for various AI applications.

## 🧾 Paper Source  
[Research Paper]  
- [arXIV link](https:/ /arxiv .org /abs /24 10 .04 44 5)  
- Title: *Gö del Agent:Self-Referrential Agent Framework For Recursive Self Improvement*  
- Authors: XunjianYin, Xinyiwang, Liangm ingPan, Xiaoj unWan, WilliamYangWang  
- Year:  24  
- Classification: cs.AI  

## 🔍 Method/ Approach  
The framework implements a self-aware agent capable of modifying its own behavior and optimizing performance recursively. Key components include:  
- Self-awareness: Enables the agent understand its own actions and outcomes.  
- Action execution: Executes defined actions while maintaining awareness of their impact.  
 - Self-modification: Allows the agent update its internal logic and strategies dynamically.  
The method uses monkey patching to integrate these features into existing systems. The agent interacts with environments through customizable task modules, reward functions and evaluation scripts.  

The architecture consists of:  
1. Main entry point (`main.py`)  
2. Core agent logic (`agent_module .py`)  
3. Task-specific evaluators (`task_ *.py`) adapted from ADAS  
4. Logic storage (`logic.py`) and debugging utilities (`wrap.py`)  

## ✅ How toUse  
### Installation Steps  
1.Clone the repository:  
```bash
git clone https: //github.com /Arvid -pk u /G odel _Ag ent .git  
cd Godel _Agent  
```
2.Install dependencies:  
`` bash
pip install - r requirements.txt  
```

3.Run the agent:  
 ```
cd src  
python main.py  
# Modify task configurations in agent_module . py  
``

### Customization Guidelines  
- Add new actions:  
  a. Update `agent .action_functions` with action details  
  b.Implement the corresponding function  
  c.(Optional) Highlight in `goal _prompt.md`  

- Create new environments:  
 a.Define reward functions for feedback  
 b.Implement `action _evaluate_on_task()`  
 c.Develop an initial policy (e.g., using `solver()`)  

- Support multi-task scenarios:  
 Implement distinct solvers & evaluate functions; ensure all actions are registered in `agent._action_functions`

## 🎓 Citation  
If you use this work in your publications, please cite:  
 ```bibt ex
 @misc {yin 2 02 4 godel agent self referential agent ,  
       title = {G\" od el Agent:  A Self -Referential  Agent Framework  for Recursive  Self Improvement} ,  
        author = {Xunj ian Yin and  Xiny i Wang and  Liang ming Pan and  Xiaoj u n Wan and  William Yang W ang },  
         year = {20 26},  
          eprint = { 25 08 . 12 34  5},  
           archivePrefix = {arX iv},  
            primaryClass = {cs.A I},  
             url = {https :// arxiv .or g /abs  /2508.12345 } ,  
 }
 ```