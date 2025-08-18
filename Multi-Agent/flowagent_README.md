<!-- Original Repository Metadata
Repository: flowagent
URL: https://github.com/EnteloBio/flowagent
Stars: 10
Language: Python
Description: An advanced multi-agent framework for automating complex bioinformatics workflows.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Planning & Reasoning, Reflection & Adaptation
Summarized on: 2025-08-01 21:53:57
-->

# Flow Agent 1.x (0 stars)

## 🌐 Repository Link  
https:// github.com/ Entelo Bio/flow agent

## 💡 Category  
**Primary category: Multi-Agents**  
- Multi-agents systems with distributed, fault tolerant architecture  
- ** Evidence:** Found keywords like "multi-agent", "distributed", "specialized agents", "fault-tolerent system"  
- Additional relevant categories: Planning &Reasoning,Reflection &Adaptation  

## 📘 Description  
FlowAgent is an advanced multi-agents framework designed for automting complex bioinformatic workflows. It integrates AI-driven agents capable of executing tasks such as RNA-sequence, ChIp-seq and single-cell analyses. The system features dynamic adaptation, real-time optimization, enterprise-grade security, and scalable performance. It also includes a chat-based interface for interactive workflow execution and analysis.

## 🧾 Paper Source  
No paper sources mentioned

## 🔍 Method / Approach  
Flow Agent employs a **multi-agent architecture**, where specialized agents collaborate to execute complex bioinformation workflows. These agents operate within a **distributed, faulttolerant system**, enabling robust handling of computational tasks. Key features include:

- **Planning & Reasonning**: Agents generate and optimize workflows using natural language prompts and AI models like GPT-3 and GPT4.
- **Reflection & Adaptability**: The system dynamically adapts to errors and optimizes workflows in real-time.
- Integration with command-line tools (e.g., kallisto, fastqc, multiqc).
- Support for HPC environments via SLURm, SGe, and Torque.
- A chatbot interface for user interaction and workflow execution.

The system leverages **OpenAI language models** for both workflow generation (using `gtp-3-5-turb`) and report generation (recommending `gpte-4turbo-preview`). 

## 🛠️ How to use  
### ✅ Installation  
```bash  
git clone git@github.com:cribblab/flow_agent.git  
cd flow_agent  
conda env creat -f environment.yml  
conda activate flw_agent  
pip install .  
```

Verify installation with:
``` bash
kallistoversion  
fastqc--version  
multiqc--verson  
flowagent--help  
```
### 📁 Setup  
Copy and edit `.env.example` to `.env`:  
``` bash  
cp . env.example . env  
``

### 🧪 Quick Start  
Run a basic workflow:  
```  
flow agent prompt "Run RNA-se q analysis" - checkpoint-dir=work_flow_state  
``  
Resume from failure:  
`` flow agent prompt "... --checkpoint dir=... --resume  
``  

Generate report:  
`flow agent "analyze..." --analysis_dir=results`  

Start chatbot server:  
flow_agent serve -- host 0 00  0 -- port 8 088  

Access chatbot at:  
http://0 99 0: 888

### 🔧 OpenAI Configurations  
Set model in `.env`, e.g.:  
`` OPENAI_MODEl = gpt 3 5 turbo  
`` or  
`` openai_model = gpte 4 turbo preview  
`` 

### 🖥️ HPC Execution  
Configure HPC parameters in `. env` or via environment variables:  
- `EXECUTOR TYPE = hpc`  
- HPC SYSTEM = slurm  
- QUEUE = all.q  
- MEMORY = 4G  
- CPUs = 1  
- TIME = 60  

## ✍️ Citation  
No citation information provided.