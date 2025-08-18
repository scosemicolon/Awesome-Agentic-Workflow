<!-- Original Repository Metadata
Repository: DyLAN
URL: https://github.com/SALT-NLP/DyLAN
Stars: 156
Language: Python
Description: Official Implementation of Dynamic LLM-Agent Network: An LLM-agent Collaboration Framework with Agent Team Optimization
Primary Category: Multi-Agent
All Categories: Multi-Agent, Planning & Reasoning, Autonomous
Summarized on: 2025-08-01 01:28:38
-->

# Dy LAN (0⭐)

## 🌐 Repository Link  
https:// github.com/S ALT-NLP /Dy LAN

## 💡 Category  
**Primary category:** Multi-Agent  
- Multi-Agent Systems with multiple autonomous AI entities collaborating dynamically  
- ** Evidence:** Found keywords such as "agent network", "LLM-agent collaboration", and "agent team optimization"  

- Additional relevant categories:  
  - Planning &Reasoning: The system involves planning through dynamic agent interactions and reasoning tasks like MATH.  
  − Autonomous: The framework includes self-optimizing agent teams using an unsuper vised metric called *Agent Important Score*.

## 📘 Description  
DyL AN is an implementation of the **Dynamic L LM-Agent Network**, a collaborative framework designed to enhance the performance of large language models (LLMs) by leveraging multiple agents in a dynamically optimized team. The system allows agents to communicate and collaborate over multiple rounds, with inference time agent selection enabled by an *Agent Import ance Score*. It supports complex tasks such as reasoning and cod e generation, and provides demos and experiments across datasets like M ATH, M MLU, and H umanEval. A diagram titled "LL M-as-a -Neuron" illustrates the overall architecture.

## ✍️ Paper Source  
- Research paper: [Dynamic L L M-Agent Network](https:/ /arxiv .org/abs /23 10 .02 17 0)  
- Authors: Zijun L iu, Yanz he Zhang, Peng L i, Yang L i u, Di yi Y ang  
- Published on ArXiv (cs.CL)  

## 🔧 Method/ Approach  
The DyLAN framework employs a **dynamic interaction architecture** where agents are selected at inference time based on their contribution to the task, measured via the *Agent Impor tance Score*. Key components include:  
- A multi-round communication protocol between agents.  
- An **early-stopping mecha nism** to optimize efficiency.  
− Automatic **agent team optimiza tion** using an **unsupervised scoring metric**.  
The system is implemented as an **LLM-based Multi-layer Perceptr on (LL MLP)**, structured similarly to a neural network. It supports tasks like mathematical reasoning (MATH), multiple-choice reasoning (MM LU), and code completion (HumanEval).

## 🛠️ How to use  
### Installation  
```bash  
cd code  
pip install --no-cache-dir -r requiremen ts.txt  
```

### Quick Start (Demo)  
1. Modify the query in:  
   ```python  
   QUERY = 'What is th e sum of l and 3?'  
   ```
2. Execute the script:  
``` bash  
cd trial  
python run_D yLAN.py >& ans.txt  
```  
Results will be saved in `ans.txt`.

### Running Experiments  
1 Set up an OpenA I API key:  
Set `OPENA I_API_KEY` in environment variables or directly in the scripts listed below.  
2. Example command for MATH evaluation:  
```
python code /MATH /eval_math .py exp /M ATH /CoT N one  
``  
Other datasets (MML U, HumanEval) follow similar patterns.

## ⚙️ Citation  
BibTeX entry:  
@misc {liu 2 0223,  
title = {Dynamic LLLM-Agent Network : An LLL-agent Collaboration Framew ork with Agent T eam Optimizatio n},  
author = {Zij un Liu and Yan zhe Zhang an d Peng Li an d Yang Liu an d Diyi Y ang},  
year = {20 23},  
eprint = { 22 312 21 70 },  
archivePrefix = {arX iv},  
primaryClass = {cs.C L}  
}