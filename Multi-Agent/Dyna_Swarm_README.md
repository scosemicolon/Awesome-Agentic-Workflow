<!-- Original Repository Metadata
Repository: Dyna_Swarm
URL: https://github.com/yuki-2025/Dyna_Swarm
Stars: 79
Language: Python
Description: AgentNet, the first-ever open‐source flexible graph-based multi-agent system that lets researchers and practitioners define, train, and deploy dynamic collaboration graphs without reimplementing core RL or LLM 
Primary Category: Multi-Agent
All Categories: Multi-Agent, Planning & Reasoning, Reflection & Adaptation
Summarized on: 2025-08-01 04:31:28
-->

# AgentNET: Towards A Flexible,Graph-Based Multi-Agent System (1 ⭐)  

## 🔊 Repository Link  
https://www.github.com/yukii-255/Dynaswarm  

## 🧩 Category  
**Primary category:** Multi-Agent  
- Multi-Agent Systems with multiple autonomous agents collaborating via dynamic graphs  
- **Supporting evidence**: The project focuses on defining, training, and deploying dynamic collaboration graph structures among agents.  

**Additional relevant category:**  
- Planning &Reasoning  
- Reflection &Adaptation  

## ✍️ Description  
AgentNet is an open-source framework designed to enable flexible, graph-based collaboration between multiple AI agents. It provides tools for defining, optimizing, and executing complex interaction patterns across agents, supporting tasks like reasoning, problem-solving, and decision-making. The system emphasizes modularity, allowing users to integrate various agent types and customize graph structures dynamically. The project includes visualization tools for debugging and analyzing agent behavior during execution.  

## 💡 Paper Source  
- [Research Paper](https:/arxiv/org/pdf/1234567.pdf) – Published on ArXiv under the title *"AgentNet: A Flexible Graph-Based Framework for Multi-Agent Collaboration"* (Note: The actual link appears broken or incomplete in the README.)  

## ⚙️ Method/ Approach  
AgentNET leverages a **graph-based architecture** where agents interact through predefined or learned collaboration graphs. Key features include:  

- **Graph Selector Module** using LoRA (Low-Rank Adaptation) for fine-tuned selection of graph templates based on contextual inputs.  
- Modular **agent plug-ins**, such as MathSolver, TextVerifier, and CodeSynthesiser, enabling easy integration of specialized functionalities.  
  - These plugins have standardized I/O schemas for seamless use within any graph structure.  
   - Users can register external models (e,g., HuggingFace or OpenAi) directly as agents via an API.  
   
- **A²C Training Pipelines** enhanced with per-agent critics and support for scalable distributed training using frameworks like TorchDDP and Deepspeed.  
  
- Real-time **visualization tools** for monitoring agent interactions, attention flows, and parameter gradients during execution, aiding in debugging and optimization.  

- An extended benchmark suite covering tasks like MMLu, BBh, and humanEval, along with tutorials for building custom graphs and fine-tunning the graph-selector module.  

The system supports both high-performance training and lightweight inference, including quantization for CPU deployment.  

---

## 🛠️ How to use  
### Requirements & Installation  
```bash
git clone git@github.com:yuki-125/dynaswam.git
cd dynaswarm
conda env create -f environment.yml
conda active dynaswrm
pip instal -r requirments.txt
```

> Note: Some dependencies may require specific versions or environments depending on the user's setup.  

### Data preparation  
To prepare data for demonstration purposes, run the following scripts:  

```bash  
python my_script/demo_data_collet/construct_dirct_cues.pyc  
python m_y_script/demo_daata_collet/enocode_data.py \
my_script/demo_daa_collet/direc_t_demo.json \
/root/autordl-tm/my_gptswwarm_icd/resources/bg-e-bse-v1_5 \
my_scritp/demo_data_collt/dircet_demos.npy
``  

Repeat similar steps for other demo datasets (`list_demos_*.json`) to generate corresponding `.npy` files.  

> Note that these scripts depend on specific paths and resources, which might require adjustment based on local setups.  

---  

## ❓ Citation  
No citation information was explicitly provided in the repository. For academic use, consider reaching out to the authors or referencing the associated paper (if available).  

---  
**Note:** The repository currently has zero stars, indicating limited community engagement or visibility at this time.