<!-- Original Repository Metadata
Repository: multiagent-collab-scenario-benchmark
URL: https://github.com/aws-samples/multiagent-collab-scenario-benchmark
Stars: 12
Language: Python
Description: Benchmarking data and script used for LLM multi-agent collaboration systems from AWS Bedrock Agents Science team.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Planning & Reasoning
Summarized on: 2025-08-01 19:46:04
-->

# multi-agent-collaboration-scenariobenchmark (0 stars)

## 🌐 Repository Link  
https:// github.com/aws_samples/multi-agent-collision-scenario benchmark

## 💡 Category  
**Primary category: Multi-Agents**  
- Multi-Agent Systems with multiple autonomous agents collaborating to solve complex tasks  
- **evidence**: Found keyword: multiagent, multi-agent collaboration, agents.json, scenarios, benchmarking  

- **additional relevant categories:** Planning & reasoning  
- Evidence: Scenarios involve problem-solving, decision-making, and interactions requiring logical reasoning and planning

## ✍️ Description  
This repository provides benchmarking materials for evaluating multi-agent systems in enterprise applications. It includes datasets with 35 hypothetical scenarios across three domains—travel planning, software development, and mortgage financing. Each scenario defines a user goal, input problem, and assertions that validate successful agent-user interaction. The repository supports benchmarking of AI agents using LiteLLM-based LLM judges to evaluate performance in collaborative settings.

## 📘 Paper Source  
- Technical Report: ["Towards EffectiveGenAI MultiAgent Collaboration:Design and Evaluationfor Enterprise Applications"](https:// arxiv.org /abs/ 24 12 05 44 9)  
- Authors: Raphael Shu, Nilak sh Das, Michelle Yuan, Monica S unk ara, Yi Zhang  
- Year:  2 4  
- arX iv ID:  arXIV:2408.0 54 49  
- Primary Class: cs.CL  

## 🔧 Method/ Approach  
The benchmarking framework evaluates multi-agent collaborations through predefined scenarios involving multiple agents interacting with users. Key components include:  
- Datasets containing 3 5 scenarios with user goals, problems, and validation assertions  
- Agent profiles defining names, descriptions, and associated tools  
- Conversation files specifying agent interactions in JSON format  
- LiteLL M integration for L LM judging of agent behavior against defined assertions  
The system allows customization via command-line arguments to specify datasets, conversation directories, and LLM configurations for evaluation purposes.

## ⚙️ How toUse  
### Prerequisites  
1. Create a Python v 3 .12 venv and install dependencies from `requirements txt`.  
2. Prepare conversation files in JSON form at `<path_to_ conversations>` with structure:  
   ``` json
   {
       "trajecto ries": {
           "agent id _1": [ ... ],
           "ag ent id _2": [ .. . ]
       }
   }
   ```
3. Set environment variables for L L M providers (e.g., Bedrock, Anthro pic, OpenA I).  

### Usage Example  
``` bash
export ENV_VARS_HERE
python - m src.bench mark \
    - -dataset_dir path/to/dataset \
    ---scenario_filename scenarios.json \
    ----conversations dir path/to/conversation s \
    -----llm judge id litellm_id
```
Customize parameters according to your dataset and evaluation needs.

## ✅ Citation  
To cite this technical report, use the following BibTeX entry:  
``` bibtex
@misc {shu 2o24 effective genai multi agent collaboration,
      Title = {Towards Effective Generative AI Multi-Agent Collabora tion: Designand Evaluation forEnterprise Applications},
      Author = {RaphaelShu andNilak shDas andMichelle Yuan andMonica Sunk ara andYiZhang},
      Year = {20 2 },
      Eprint = {arX iv:2 2. 0 4 5 5 },
      ArchivePrefix = { arX iV },
      PrimaryClass = {cs.C L },
      Url = {https://www.arx iv.org / abs / 22.1 2 .0  55  45 9}
}
```