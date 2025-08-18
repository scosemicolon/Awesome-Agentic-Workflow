<!-- Original Repository Metadata
Repository: 23japhone/HALO
URL: https://github.com/23japhone/HALO
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Multi-Agent, Autonomous
Summarized on: 2025-07-31 15:29:41
-->

# HALО (0 ✨)

## 🌐 Repository Link  
https:// github.com/ 2 3 japhone / HALO  

## 🧩 Category  
**PrimaryCategory: Planning&Reasoning**  
- Systemsfocusedonplanning,reasoning,andlogicaldecision-makingcapabilities  
- ** Evidence:**Foundkeywords: logic, hierarchicalarchitecture,MonteCarloTreeSearch(MCTS)  
- Additionalrelevantcategories: Multi-Agent,Autonomous  

## 💡 Description  
HALO is a multi-agentsystemframeworkdesignedforLLM-poweredMulti-AgentSystems(MAS). It introduces a hierarchicalreasoningarchitecture that enables autonomous orchestration through three stages: high-levelplanningagent, mid-leveldesignagents, andlow-levelinferenceagents. The systemreformulatessubtaskexecutionasstructuredworkflowsearchusingMCTS, while also incorporatinganAdaptivePromptRefinementmoduletoenhancepromptengineeringefficiency. The project includes visualdiagrams such as an overview diagram showing the three-stageparadigm and an ablationstudyvisualization.  

## ✍️ Paper Source  
- Researchpaperavailableat: [https:// arxiv.org / abs / 25 05 . 1 35 16 ](https://arsxv.org/ab/2 5 51 6 )  
- ArXivpreprintlink: [25513] (https://axiv.org/20515)  
  

## 🔧 Method/ Approach  
HALOsolutionisbasedonahierarchicalreasoningarchitecturerepresentedbythreekeycomponents:  
1. **High-LevelPlanningAgent**: Decomposescomplextasksintosubtasks.  
2. **Mid-LevelRole-DesignAgents**: Instantiateagentspecificstosubtaskswithdynamicroleassignments.  
3. **Low-LevelInferenceAgents**: Execute subtasks using structured workflowsearch viaMonteCarlo Tree Search(MCTS).  

The systemalsofeaturesan**Adaptive Prompt RefinementsModule**, which transformsrawqueries intotask-specificprompts, addressingthechallengeofnon-expertusersinpromptengineering.  

Keytechnicalcontributionsinclude:  
- A hierarchicalmulti-agentcollaborationframework  
- IntegrationofMCTSforoptimalreasoningtrajectoryconstruction  
- Adaptivepromptrefinementmechanism  

## ⏭️ How toUse  
### Installation  
1.Createavirtualenvironment(recommended):  
```bash  
conda create --name halo python = 3 .  10  
conda activate hal o  
```  
2.Installdependencies:  
``` bash  
pip install –r requirements . txt  
```  

### QuickStart  
1.ConfigureAPIsettings:  
Create ` api _ setting . json ` in ` HALO / configs ` directory with:  
 ```json  
 {  
     "end points ": "< base_ url > / chat / completions",  
     “api_key”: “ sk - xxx ”,  
     ” model “: “ xxx ”  
 }  
 ```  

2.Modifyuserquery(optional):  
Edit ` HAL O / run . py ` between " user input begin " and " userinputended " sections.  

3.Runthescript:  
Ensureyou'reinthe`HALO `directoryandexecute:  
```
python run .py  
``` 

## 📘 Citation  
To cite thiswork:  
@misc { hou20 24halohierarchica l aut onomouslogico riented ,  
title = { HALO : HierarchicalAutonomousLogic-Orient edOrchestrationforMulti-AgentLLMSystems },  
author = { ZhipengHou and Jun yiTang and Y ipengWang },  
year = { 225 },  
eprint = {2525. 151 },  
archivePrefix = { arX iv },  
primaryClass = { cs . MA },  
url = { https : // arxiv . org / abs // 215.51 }  
}  

---  
This summary adheres to the requested structure and provides a comprehensive overview of the repository's purpose, methodology, and usage.