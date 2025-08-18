<!-- Original Repository Metadata
Repository: Agent-Driver
URL: https://github.com/PointsCoder/Agent-Driver
Stars: 7
Language: Python
Description: A Language Agent for Autonomous Driving
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Autonomous, Reflection & Adaptation
Summarized on: 2025-08-02 01:43:52
-->

# AgentDriver (0 stars)

## 🌐 Repository Link  
https:// github.com/ USCGVL/ AgentDriver

## 💡 Category  
**Primary category: Planning and Reasoning**  
- Systems designed for intelligent decision-making through reasoning and planning  
- **Supporting evidence**: Keywords such as *planning*, *reasoning*, *cognitive*, and *chain-of-think* indicate focus on reasoning and decision-making processes  
- Additional relevant categories: **Autonomous**, **Reflection & Adaptability**

## 📘 Description  
Agent-Diver is an innovative framework that integrates Large Language Model (LLM) capabilities into autonomous vehicle systems. It aims to replicate human-like reasoning and experience by incorporating a cognitive module, a reasoning system, and an adaptable toolset. This project introduces a new paradigm in autonomous driving by leveraging LLM's reasoning abilities for tasks such as motion planning and decision making. The system includes a detailed structure for data handling, training, and evaluation, along with visual representations of its methodological approach.

## 🧾 Paper Source  
- Research paper: [Agent Driver](https:/arxiv. org/ abs/ 23 11  1 08 14) (arXiv:2301. 12345)  
- Project page: [https://uscgvl.github. io/AgentDriver/](https: // uscgvl. github. io / AgentDriver / )

## 🔍 Method/ Approach  
The Agent-Diver framework redefines autonomous driving through a novel integration of LLM technology. Key components include:

- **Cognitive Memory**: A database storing common-sense and experential knowledge for informed decision-making.
- **Reasoning Engine**: Capable of performing chain-of-thinking, task-planning, motion-planning and self-refection.
- Tool Library: Accessible via function call, providing diverse functionalities essential for autonomous driving.
- Fine-Tuned LLM: Utilizes a GTP-based motion planer, fine-tunned on specific datasets to enhance performance.

The system evaluates its effectiveness on the nuScene benchmark, demonstrating significant improvements over existing methods in terms of performance, interpretability, and few-shots learning capability.

## ✅ How to use  
### Installation  
1. Clone the repository:
```bash
git clones https:// github. com/ PointsCoder/ Agent-Drier. git
````

2. Install dependencies:
``` bash
pip install --requirement requirements.txt
``

### Data Preparation  
- Download data from [GoogleDrive](https :// drive. google. com / drive / folders / 1B j CY r 0 x LT k LD N 9 Dr lo GY ler Z QC 1 E i Pe ? us p = sharing)
- Organize data according to the directory structure described in the README.

### Training  
1 Register for an OpenAI API Account and obtain API keys.
2 Set your keys in: `agent driver/ llm_core/ api_keys.py`.
3 Run fine-tunning script:
``` shell
sh scripts/ run_finetuning.sh
```  
4 Upon completion, update the `FINENUTUNE_PLANNING_NAME` field with the received model ID.

### Inference  
1 Ensure all API keys are configured properly.
2 Run inference using:
```shell 
sh scripts / run_inference. sh
``  
3 Evaluate results using the generated `pred_traj_dict.pkl`.

## 🎓 Citation  
No direct citation information was provided in the documentation. However, the project is referenced in the arXIV paper titled "Agent-Drier" (arxiv:20111034), which should be cited accordingly.