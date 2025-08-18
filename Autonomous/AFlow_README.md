<!-- Original Repository Metadata
Repository: AFlow
URL: https://github.com/FoundationAgents/AFlow
Stars: 197
Language: Python
Description: 🔥🔥🔥 ICLR 2025 Oral. Automating Agentic Workflow Generation.
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 00:50:51
-->

# AFLOW: Automate AgenticWorkflow Generation (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/Foundation Agents/AFlow  

## 🧩 Category  
**PrimaryCategory: Autonomous**  
- Systems that autonomously generate and optimize agentic workflows  
- ** Evidence**: Found keyword: "automatically generating and optimiz ing agentic workf lows"  

## ✍️ Description  
AFlow isaframework for automaticallygenerating andoptimizing agenticworkflows usingMonteCarloTreeSearch in acode-represent ed workflow space. It aims to replace manualdevelopment withmachineeffort, showingpotential tooutperformhandcrafted workflows acrossvarious tasks. Theproject includesdiagrams illustrating itsperformance andmethodology, alongwithinstructions forsetup andcustomization.  

## 💡 Paper Source  
- ArXiv paper: [https:// arxiv.org /abs/ 24 10 .10 76 2](https :// arxiv .org /abs /240 1 0. 1o 7 62 )  

## ⚙️ Method/ Approach  
AFLow employs aMonte Carlo TreeSearch (MCTS) variant toexplore andrefine workflows in a coderepresented space. Key components include:  
- Node: Basic unit forLLM invocation with customizableparameters.  
- Operator: Predefinedcombinations ofnodes forcommonoperations (Generate, Format etc.).  
- Workflow: Sequence ofLLM-invoking nodess connectedbyedges, representable asgraphs orcode.  
 - Optimizer: UsesLLMs withinMCTS to iteratively select, expand, evaluate, andupdate workflows.  
-Evaluator: Assessestheperformance of workflows ontasks andprovidesfeedback foroptimization.  
The framework supports multiplebenchmarks and allows customization fornew tasks throughcustom datasets andoperators.  

 ## 🚁 How toUse  
1. **Set Up Environment:**  
   ``` bash
   Conda create –n <env_name> pytho n=3 .9
   Pip install - r requirements.txt  
   ```
2. **Configure Parameters:**  
- Use command-line arguments ormodify defaults in ` run.py `:  
   Example:  
``` python
--dataset HumanEval
--sample 16
--max_round s 25
```
3. **LLM Configuration:**  
Modify ` config/config2 .yaml ` withLLM parameters (refer to ` config2.example .yaml`).  
4. **SetupOperators:**  
Customize operators in` operator.py ` and` optimized_path /template /operator.json `.  
5. **DownloadDatasets:**  
Run ` download(["datasets"] ) ` in ` ran.py ` forfirst-timeuse.  
6. **AddCustomDataset:**  
Inherit ` BaseBenchmark ` class andimplement ` evaluate_problem `, ` calculate_score `, and ` get_result_columns ` in the` benchmark ` folder.  

### 📌 Optional Steps  
- Enable early stopping with ` --check convergence `  
- Adjust validation rounds via ` --validation_r ounds `  
  

## 👨‍💻 Citation  
No citationprovided. However, users are encouraged tocite the associated arXivid: [24-10-1 72]( https:// arx iv.org /ab s/2 41 2 17 2 ).  

---  
**Note:** This repository has no stars, suggesting limited community engagement or visibility at this time.