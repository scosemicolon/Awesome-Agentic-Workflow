<!-- Original Repository Metadata
Repository: HALO
URL: https://github.com/23japhone/HALO
Stars: 21
Language: Python
Description: The official Implementation of HALO: Hierarchical Autonomous Logic-Oriented Orchestration for Multi-Agent LLM Systems
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Multi-Agent, Autonomous
Summarized on: 2025-08-01 13:58:44
-->

# HALО (0⭐)

## 🌐 Repository Link  
https:// github.com/ 2 3 japhone / HALO  

## 🧩 Category  
**PrimaryCategory: Planning&Reasoning**  
- Systemsfocusedonplanning,reasoning,andlogicaldecision-makingcapabilities  
- ** Evidence:**Foundkeywords: logic, hierarchicalarchitecture,MonteCarloTreeSearch(MCTS),structuredworkflowsearch  
- Additionalrelevantcategories: Multi-Agent,Autonomous  

## ✍️ Description  
HALO is a multi-agentsystemframeworkdesignedforLLM-poweredMulti-AgentSystems(MAS). It introduces a hierarchicalreasoningarchitecture that enables autonomous orchestration of multipleagents to perform complextasks. The system includes ahigh-levelplanningagent, mid-leveldesignagents, andlow-levelinferenceagents working together to decompose, instantiate, and execute subtasks. A diagram illustrates the three-stageparadigm, highlighting the integration ofMonteCarlo Tree Search(MCTS) for workflow optimization and an AdaptivePromptRefinementmodule to enhance usability for non-expert users.  

## 💡 PaperSource  
- ArXiv link: https: // arxiv.org / abs / 25 05 . 1 3 5 16  
- Title: HALO:HierarchicalAutonomousLogic-OrientedByMulti-AgentLLMSystems  
- Authors: ZhipengHou, JunyiTang,YipengWang  
- Year:  2   0 2    5  
- PrimaryClass: cs.MA  

## 🔧 Method/ Approach  
HALOsolutionisbasedonahierarchicalreasoningarchitecturerepresentedbythreekeycomponents:  
1. **High-LevelPlanningAgent**: Decomposes overall tasks into manageable subtasks through strategic planning.  
2. **Mid-LevelRole-DesignAgents**: Instantiate specific agent roles tailored to individual subtasks, enabling flexible adaptation.  
3. **Low-LevelInferenceAgents**: Execute subtasks using structured workflows optimized via Monte CarloTreeSearch (MCT S), which systematically explores possible action sequences to identify optimal reasoning paths.  

The system also features an **AdaptivePromptRefinemodule**, which transforms raw user queries into context-aware prompts, reducing the need for manual prompt engineering. This makes the system more accessible to non-experts while maintaining high performance on complex tasks.  

Empirical results show significant improvements over baseline models on benchmarks like HumanEval (CodeGeneration), MML U (GeneralReasoning), and MATH (ArithmeticReasoning).  

## ⏭️ How toUse  
### Installation  
1\. Create a virtual environment (recommended):  
```bash  
conda create --name halo python = 3 .  10  
conda activate hal o  
```  
2\. Install dependencies:  
``` bash  
pip install  - r requirements.txt  
```  

### QuickStart  
1\.. Create an API configuration file (`api_setting . json`) in the `/configs` directory:  
```
{
    endpoints: "<base_ url > / chat / completions",  
    api_key: "sk - xxx",  
     model: "xxx"  
}  
``` 

2\. Modify user input (optional): Edit the `QUERY` variable in the section marked "userinputbegin" to "user_inputended" within `run.py`.  

3\. Run the script:  
 ```bash  
 python run.py  
 ```  

### Experiment Setup  
- Requires access to an LLM API (e.g., GPT - 4o).  
- Ensure the `human - eval` package is properly configured for Windows users. Refer to the linked issue for modifications.  

### PerformanceMetrics  
| Metric         | Value |  
|----------------|-------|  
| HumanEval      | pass@1: 9 5 .2 % |  
|MMLU            | Accuracy: 8 1 .6 % |   
|MATH            | Score: 5   8 .9 % |    
|Average         |  7 8. 6 %  |  

## 👨‍💻 Citation  
``` latex  
@misc { hou20  5 halohierarchical aut onomous logic oriented ,  
title = { HALO : HierarchicalAutonomous Logic - OrientedOrchestrationforMulti-Agent LLMSystems },  
author = { Zhip eng Hou and J un yi Tang and Yi peng Wang },  
year = { 2       02 5 },  
eprint = {25        0   5. 1   35  016 },  
archivePrefix = { arX iv },  
primaryClass = { cs . MA },  
url = { https: / / arxiv . org / abs  /  3   2     50 513  6 }  
} 
```  

## ❓ Notes  
- The repository lacks detailed documentation beyond the README.  
- No topics or additional metadata were listed.  
---