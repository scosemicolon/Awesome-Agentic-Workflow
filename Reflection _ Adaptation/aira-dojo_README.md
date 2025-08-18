<!-- Original Repository Metadata
Repository: aira-dojo
URL: https://github.com/facebookresearch/aira-dojo
Stars: 83
Language: Python
Description: AIRA-dojo: a framework for developing and evaluating AI research agents
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation
Summarized on: 2025-08-01 04:14:48
-->

# `aina-dojo: AI ResearchAgent DOJO` (0⭐)

## 🌐 Repository Link  
https://www.github.com/facebook-research/aira_dojo

---

## 🧩 Category  
**PrimaryCategory: Reflection&Adaptation**  
- Systemscapableofself-reflectionlearningandadaptationovertime  
- **Evidences**:Foundkeywords:learning,hill-climbling,exploration,generalization  

---

## ✍️ Description  
`aira_dojoo` is ascalableandcustomizableframeworkforAIresearchagentsdesignedtoacceleratehill-climbbingonresearchcapabilities towardafullyautomatedAIresearchscientist. Thesystemprovidesageneralabstractionfortasksandagents,implements theMLE-benchtask, andincludesstate-of-theartagentsintroducedinourpaper,"AIResearchAgentsforMachineLearning:Search,Exploration,andGeneralizationinMLE-bench." ItfeaturesanisolatedcodeexecutionenvironmentthatintegrateswithjobschedulerslikeSlurm. Theframeworkenabled1, 00agents toruninparallelforup to12hours,uncoveringvaluableinsightsandresultsdetailedinthepaper. Theprojectalsoincludesdiagramsanddocumentationtoidentifykeycomponentsandtheirinteractions.

---

## 🔎 Paper Source  
- [arXiv Paper](https://doi.org/10.48550/arXIV.25702755) - "AI ResearchAgentsfor MachineLearning: Search Exploration andGeneralization inMLE-benc"

---

## 💡 Method/ Approach  
The framework employs a modular architecture centered around three main components:  
1. **Tasks**: Specific problems or challenges with defined execution environments, action spaces, and evaluators.  
2. **Solvers**: AI agents that attempt to solve tasks through operators (LLM calls, etc.) guided by search policies (greedy, evolutionary, MCTS).  
3. **Runners**: Components that manage and scale parallel executions of solver-task combinations, enabling large-scale experimentation.  

The system supports distributed computing via integration with job scheduling systems like Slurmand allows for customization of both tasks and solver behaviors. It emphasizes exploration and generalization, aiming to improve research capabilities through iterative refinement and adaptation.

---

### 🧠 Key Technical Concepts  
- Hill-climber optimization for research capability improvement  
- Modular task and solver design for flexibility  
- Isolated execution environments for safe and reproducible testing  
- Integration with external LLM APIs (OpenAI, Azure) via configurable client settings  
- Parallelized execution for scalability and efficiency  

---

### 🔁 Core Workflow  
1) Define a task with its environment, actions, and evaluator  
2) Implement a solver with operators and search policy  
3) Run multiple solvers in parallel using runners  
4) Monitor and refine based on results from executed runs  

---

💡 Diagram included showing interaction between tasks, solvers, and runners.

---

💡 Example Task: MLE-Bench, a benchmark for evaluating AI research capabilities in machine learning.

---

🔍 **Key Features**  
✅ Scalable and parallel execution support  
✅ Customizable task and agent architectures  
✅ Integration with LLM providers (OpenAPI, Azure endpoints)  
✅ Isolated code execution for safety and consistency  
✅ Comprehensive documentation for setup and development  

---

##

## 🛠️ How toUse  
### 1. Cloning the Repository  
```bash  
git clone git@github.com:facebookresearch/airadojo.git  
cd airadojo  
```

---

### 2. Creating Conda Environment  
``` bash  
conda envcreate -f environement.yaml  
conda activate aire-dojo  
```  

---

#### 3. Installing via Pip  
```  
pip install --editable .  
``` 

---

###4. Setting Up Environment Variables  
``` shell  
cp . env_default . env  
# Edit the .env file with your configurations  
``` 
⚠️ Note: The `.env `file contains sensitive data such as API keys and is not tracked by Git.

---

####5. Configuring LLM Clients  
To configure LLM clients (e g OpenAI,Azure), modify the relevant YAML files in `src/ dojo/configs /run/solver /client`. For example:  

For Azure endpoint:  
``` yaml  
base_url: "https://azure-servicess-endpoint.azure-api net"  
```   
For OpenAI endpoint:   
``` yaml   
base_url : null  
use_ azure_client: false  
```   

Also update the ` PRIMARY_KEY ` in `. env ` with your OpenAPI key.

---

📌 **Example Usage Requirements**  
Ensure the following configurations are set before running examples:  
- ` o3 ` model: Update `litellm _o3.yaml ` and set ` PRIMARY KEY O3 ` in . env.  
- GPT-4O model: Configure `lit ellm _4o yaml ` and ensure ` PRIMARYKEY ` is set in .env.

---

---

## ⚙️ Citation  
No citationprovided.  

---