<!-- Original Repository Metadata
Repository: SRAPAgent_Framework
URL: https://github.com/Ji-Cather/SRAPAgent_Framework
Stars: 10
Language: nan
Description: Code for EMNLP.findings “SRAP-Agent: Simulating and Optimizing Scarce Resource Allocation Policy with LLM-based Agent”
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 21:55:26
-->

# SRAMAgent (1 ⭐)  

## 🔊 Repository Link  
https:// github.com/Ju-Cather /SRAP Agent_Framework  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
ThisprojectintroducesaneconomicsimulationframeworkbasedonLLM-agents,calledSRAPAgente,whichaimsatrefiningeconomicpolicyparametersusingaPolicyOptimizationFindingalgorithm(POA).TheframeworkenablesLLM-basedagentsinteract,explore,andeffectivedecision-makingwithinthesimulationenvironment.TheeffectivenessandrealismofsimsarevalidatedthroughTuringtests.  

## 💡 PaperSource  
No papersourcementioned  

## ⚙️ Method/ Approach  
TheSRAPAgentsystemisbuiltaroundLLM-agentsthatengageininteractionsexploration,andeconomicdecision-makingwithinacontrolledsimulationenvironment.  
- **CoreConcepts**:  
  - **LLM-Agencies**: Agents are powered by large language models (LLMs), enabling complex reasoning and interaction.  
  – **PolicyOptimizatioFindingAlgorithm(PO)**: A custom algorithm designed to refine economic policies by optimizing specific objectives.  
– **SimulationFramework**: Provides a structured environment for testing economic scenarios, including public housing simulations.  
— **TuringTestValidation**: Used to assess the realism and efficacy of simulated outcomes.  

### KeyFeatures:  
- Customizable configuration files for different tasks (e.g., public housing).  
- Support for multiple LLM API keys via JSON configuration.  
-- Integration with Python scripts for running simulations and reproducing experimental results.  

 ## 🚘 How toUse  
### Installation & Setup  
1. Set up OpenAI API keys in `SRAP-Agent\llm\api,json` with the following format:  
   ```json
   [
       "sk-*",
       " sk-*"
   ]
   ```

2. Install dependencies using:  
    ```bash
    pipinstall -i requirements.txt
    ```

### Running Simulations  
1.To start a simulation, use:  
     ```bash  
     python main. py --taskpublic_housing--config " ver1_noffter_multil ist(1 .2)_multi list_priority_ 8t _6h p#hou setype" - simulate
     ```

3. To reproduce results from the paper:  
      ```bash   
      python start. py
      ```
      - Ensure only the relevant data and `task_name` are uncommented for the desired experiment.

4. For policy parameter optimization:  
        ```bash    
        python main.p y --task publ ic_housing-optimize--optimize_regressorthreshold 0 .3--optimize_regression_max_samples60  
        ```
        - Note: `max_samples` must not exceed total experiments; minimum required is 6 samples.  

 ### Notes:  
 - Ensure all paths and configurations match the project structure.  
 - Experiment configurations may require adjustments depending on the task.  

  ## 📖 Citation  
No citationprovided