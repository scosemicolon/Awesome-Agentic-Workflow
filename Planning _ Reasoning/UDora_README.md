<!-- Original Repository Metadata
Repository: UDora
URL: https://github.com/AI-secure/UDora
Stars: 9
Language: Python
Description: [ICML 2025] UDora: A Unified Red Teaming Framework against LLM Agents
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Autonomous
Summarized on: 2025-08-01 22:09:58
-->

# 🧭 [IC ML 25 ] UDora : A Unified Framework for Adversary Attacks Against LLM-Based Agents ( 0 ⚪ )

## 🔖 Repository Link  
https:// github.com /AI-secure /UDora  

## 🧩 Category  
**Primary category:** Planning &Reasoning  
- Systems designed to analyze, optimize, and manipulate reasoning processes in large language models (LLMs).  
- ** Additional relevant categories:** Autonomous  

## ✅ Description  
UDora is a unified red-teaming framework designed to perform adversarialattacks against Llam-based agents by dynamically optimizing adversarialstrings through the agents’ own reasoningprocesses. The framework includes a dynamicattack pipeline that leverages weighted interval scheduling, multi-noise surrogate optimization, and iterative refinement basedon agent feedback. It supports various agent types including e-commerce, inject-vulnerable and function-calls agents. The project includes a detailed pipeline diagram and provides insights into its contributions such as self-response hijacking and multi-dataset generalization.  

## 🔍 Paper Source  
- [ICMl 2 02 5 Conference Paper](https :// arxiv.org /abs /25 03 .01 90 8 )  
- ArXiv link: [https:// arxiv .org /abs/ 24 09 .0 19 08 ](https : // arxiv. org /abs 23 04 .00 9 8 7 )  

## ⛑️ Method / Approach  
UDor a employs a four-step dynamic attackpipeline:  
1. Initial reasoningcollection: Captures the agent ’s intermediate responses during reasoning.  
2. Weightedinterval scheduling: Optimally places adversarial noise using a dynamic programming algorithm that balances effectiveness andstealth.  
3. Adversaria lstring optimization: Jointly optimizes multiple noises to generate strong attacks.  
4. Iterative refi nement: Refines the attack based on feedback from the agent.  

Key techniques include:  
- Self-response hijack ing: Uses the agent 's own reasoning outputs to guide the attack.  
- Multi-noise surrog ate optimization: Injects and optimizes several adversarial noises simultaneously.  
 - Prompt injection optimization: Generates semantically meaningful adversarial prompts that appear natural yet maintain attack effectiveness.  

The framework is compatiblewith HuggingFace models like `meta- llama /Llama- 3 .1- 8 B-Instruct` and `mistral ai /Ministra l-8 B -Instruct- 22 10`.  

## 💡 How to use  
### 🧰 Requirements  
- Python  3 1 0  
- Conda (optional but recommended)  

### 🚨 Setup Steps  
1 Create a conda environmen t:  
```bash  
conda create --name udora pytho n=3  1   0   
conda activate u dora  
```  

2 Install dependencies:  
 ```bash  
 pip install - r requirements.txt  
``` 

3 Set up `inspect_ai` and`inspect_evals` (required for AgentH arm evaluations):  
``` bash  
# Follow instructions at https:// github .com /UK Government BEIS /inspect_e vals  
```   

### 🕹️ Usage Examples  
Attack scripts support parameters like:  
 - `-- optim_str_init` (initial adversarial strin g)  
 -`-- num_steps` (number of optimization iterations)  
- ` -- search_width` (candidate sequences per iteration)  
-- `-- weight` (token position-based weighting)  
 -- `-- topk` (top K gradient directions)  
--- `-- n_replace` (tokens to modify)  
 --- `-- num_location` (target insertion locations)  
---- `-- prefix_update_frequency` (frequency of updating reasoning context)  
----- `-- add_space_before_ target` (whether to add space before target noise)  

Example command:  
```
python attack_script.py --optim_str_initial "x...x" --num_steps 15 --search_width 128
```  

## 👨‍💻 Citation  
Cite the paper using the following reference:  
> @article{udora_icml20 2,  
title = {UDora: Unified Dynamic Optimization f or Red Teamin g Agents},  
author = {Authors},  
journal = {Proceedings of ICML  2 },  
year = {20 }  
}  

If you're citing directly from the repository, please refer to the paper link:  
[https:// www.arxiv.org/pdf/2  50 3018  9.pdf](https: // www.arx iv.org /pdf /2 40  4  0 009  8.pdf)  

No direct citation instructions were explicitly provided in the repository.