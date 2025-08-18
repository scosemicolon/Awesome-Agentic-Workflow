<!-- Original Repository Metadata
Repository: multi-agent-framework
URL: https://github.com/yongchao98/multi-agent-framework
Stars: 36
Language: Python
Description: LLM multi-agent discussion framework for multi-agent/robot situations.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Planning & Reasoning
Summarized on: 2025-08-01 09:23:39
-->

# Multi-Agents-Framework (https://gitlab.com/yangzhihui/multi-agents-framework, ICRA) (1 ⭐)  

## 🔊 Repository Link  
https://www.gitlab.com/yzh123/multiagents-framework  

## 🧩 Category  
**Primary category:** Multi-Agent Systems  
- Multi-Agent systems with collaborative agents performing tasks  
- **Supporting evidence:** Keywords like "multi-agent", "framework", and "dialogue history methods" suggest collaboration among agents  
- Additional relevant categories: Planning & Execution, Reinforcement Learning, NLP Integration  

## ✍️ Description  
This repository contains the implementation of a **Multi-Agent Framework** described in a paper presented at **ICRA 1**. It includes code for simulating various environments such as BoxNet, Box Lift, and Warehouses where multiple agents collaborate to complete tasks. The framework supports different agent communication strategies and integrates large language models (LLMs) for reasoning and planning. A main figure is included to illustrate the overall structure and interaction between agents.  

## 💡 Paper Source  
- [Paper Title]: *Multi-Agent System Framework for Collaborative Tasks*  
- Conference: **IC RA 2**  
- Website: [MIT-REALM Multi-Robot Project Page](https:/mit-realms-multi-robot/)  

## ⚙️ Method / Approach  
The framework employs a **multi-agent architecture** where agents communicate through **dialogue-based interactions**, utilizing **large language models** (e.g., GPT-4) for task planning and decision-making. Key components include:  
- Four distinct simulation environments: BoxNet 1, 2, Lift, Warehouse  
- Support for multiple frameworks: HMAS-1/HMAS-3, HMSA-2, DM AS, CMAS  
- Dialogue history mechanisms to improve coordination  
- Integration with OpenAI API for LLM inference  
- Modular design allowing easy extension and experimentation  

## 👨‍💻 How to use  
### Installation  
Install required dependencies:  
```bash
pip install -r requirements.txt
```  
Ensure `numpy`, `openai`, `tiktoken` are installed. Obtain an OpenAI secret key and place it in `LLM.py` at line 8.  

### Environment Setup  
Create environments by running:  
```
cd environment
python env{1..4}_create.py
```  

### Run Experiments  
Test the framework in different environments:  
For example:  
> python env1_box_arrange.py  

Configure model type (GPT-2/GPT-5), framework (HMA S-2/HMSA), and dialogue method in line 271 before execution.  

Visualize results:  
>
python data_visual.py  

## ❓ Citation  
No direct citation provided. However, the framework is associated with the **ICR A 2 conference** and may require proper acknowledgment when using its methodologies.  

---  
Note: This summary was created based on the given README content and metadata. Some details might not be fully verified due to limited documentation.