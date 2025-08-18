<!-- Original Repository Metadata
Repository: MinionsLLM
URL: https://github.com/andresgr96/MinionsLLM
Stars: 5
Language: Python
Description: Task-adaptive Framework for the Control of Multi-Agent Systems Through Natural Language
Primary Category: Multi-Agent
All Categories: Multi-Agent, Reflection & Adaptation
Summarized on: 2025-08-02 03:45:24
-->

# MinionLLM (<span style="color:#ccc">0</span> ⭐)  

## �ink Repository Link  
https:// github.com/ andres gr96 / Minions L LM  

## 🧩 Category  
**PrimaryCategory: Multi-Agents**  
- Multi-agentsystems withmultipleAIentitiesworkingtogether  
- ** Evidence:**Foundkeywords:multi-agent  
- Additionalrelevantcategories:Reflection&Adaptation  

## ✍️ Description  
Minions LL M is a task-adaptive framework for controlling multi-agent systemsthroughnaturallanguagebyintegratingLargeLanguageModelswithBehaviorTreesandFormalGrammars. It enables natural languagecontrol of multi-agentsystemswithinarbitrary,user-definedenvironments. The framework provides standardizedinterfacesfordefiningenvironments,agents,andbehavioralprimitives,alongwithaformalgrammarmethodologyforsyntheticdatasetgenerationtobetterfine-tunellms. A diagram titled "Minions	LLMFrameworkFlow" illustrates the overall flow of the system.  

## 💡 Paper Source  
The framework was developed as part of the author's master's thesis atVUAmsterdam,supervisedbyDr.EliseoFerrante. A link to the full thesis is provided:  
https: // drive.google.com / file / d / 19 GDl BF Ki Z7 za9 Iq G7 FQQx jw5 b5 SS KyLZ / view?usp = sharing  

## ⚙️ Method/ Approach  
MinionLLMs leverages Large LanguageModels (LLMs) to generatebehaviortreesfromnatural languageprompts, which are then executed by agents in simulated environments. Key components include:  
- LLM Interface: Prompts LLMsto generatebehavior trees using backends like Llama CPP and Ollam.  
- Agent Control: Executes behavior trees to control agents in robotic simulations.  
 - Tree Parser: Translates behavior trees intoexecutablecommands.  
	 - Dataset Grammar: Generates synthetic datasets via formal grammatical rules for training llms.  
The system integrates formal grammaticsyntax with LLM outputs to improve syntacticvalidity and taskperformance.  

 ## 🛠️ How toUse  
### Installation  
1. Clone the repository:  
```bash
git clone https: // github.com / andres	gr96	/ Minions	LL M.git  
cd Minions	L L M  
```
2. Set up a virtualenvironment and installdependencies:  
 ```bash  
python3 - m venv	.venv  
source .ven v / bin / activate  
pip install - e .  
```  

### Usage Examples  
- Generate a behaviortree from text:
```bash  
examples / 01 _interface_prompting _examples / saving_tree.py  
```

- Run a robotsimulation:
``` bash  
examples/ 02 _simulation_examples / simulate_environment.py  
``` 

- Generate trainingdatasets:
``` Bash  
examples	/  03 _data_gen_examples / basic_dataset_generation .py  
```  
Examples include detailedcomments and documentation for customization.  

### ExperimentalPipeline  
Includes scripts for generating datasets, running experiments, computing metrics, and uploading datasets toHuggingFaceHub.  

 ### SimulationEnvironment  
Supports robot simulations with physics-based agent interactions.  

  ## 📜 Citation  
No citationprovided. However, the framework is described in the author’s master’s thesis, accessible via the provided link. For academic attribution, citing the thesis would be appropriate.  

---  
*Note: The repository appears to be actively under development, given its focus on research and experimental pipelines.*