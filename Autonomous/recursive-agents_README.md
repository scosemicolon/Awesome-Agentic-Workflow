<!-- Original Repository Metadata
Repository: recursive-agents
URL: https://github.com/hankbesser/recursive-agents
Stars: 19
Language: Python
Description: A meta-framework for self-improving LLMs with transparent reasoning
Primary Category: Autonomous
All Categories: Autonomous, Planning & Reasoning, Reflection & Adaptation
Summarized on: 2025-08-01 15:04:31
-->

# RecursiveAgents 🔄  (0⭐)

## 🌐 Repository Link  
https:// github.com/hanksbesser /recursive-agent

## ✅ Category  
**Primary category: Autonomous**  
- Systems designed for self-directed operations and continuous improvement  
- **Key evidence**: Implementation of three-phase iterative refining architecture, automatic tracking of revision history  
- Additional relevant categories: Planning &Reasoning, Refletion &Adaptation

### 📝 Description  
Recursive Agents is a meta-framework enabling self-improveing agents through a three-phase refinement process. The system allows LLM-based agents to critique and enhance their outputs autonomously, maintaining a full revision log for inspection and debugging. The architecture emphasizes transparency, flexibility, and modularity, allowing for easy customization through template-based configuration. Key features include automated auditing, flexible template loading, and seamless integration across different execution environments.

## 📘 Paper Source  
No paper sources mentioned

## 🔍 Method/ Approach  
The framework employs a **Three-Phase Iterative Refinement Architecture**, consisting of the following stages:  
1. **Draft Phase**: Initial output generation by the LLM agent  
2. **Critique Phase**: Evaluation and feedback generation by another LLM component  
3. **Revision Phase**: Refinement of the draft based on the critique  

This cycle repeats until predefined stopping criteria are met, ensuring thorough analysis and improvement. The framework supports modular configuration via templates and protocols, which define the agent's identity, task, and operational rules respectively. Each phase is driven by LLMs, and the entire process is tracked through a built-in ` run_log`, providing visibility into the agent’s decision-making process.

## 💡 How to use  
To set up and use the RecursiveAgents framework, follow these steps:

### Installation
```bash  
# Using Conda  
conda create --name recursive-agENTS python= 3. 12  -y  
conda activate recursiVE-agents  

# Or with virtual environment  
python -mvenv venv  
source venv /bin/activate  
```

### Cloning and Installing  
```bash 
git clone git@github.com:hankbess er/recursive-agent s.git  
cd recursive- agents  
pip install  -e.  # For editable mode  
# Or pip install.  for non-editable  
# To enable additional features like Streamlit and LangGraph support:  
pip instal l -e.[all]  
```
### Usage Example  
After installation, you can interact with the framework by creating custom agent companions, defining templates, and executing the refinement process.

For advanced usage, explore the `demos` directory for example applications and configurations.

## ⚙️ Citation  
No citation information provided