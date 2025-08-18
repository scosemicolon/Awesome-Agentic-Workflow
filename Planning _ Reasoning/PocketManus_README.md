<!-- Original Repository Metadata
Repository: PocketManus
URL: https://github.com/Osly-AI/PocketManus
Stars: 256
Language: Python
Description: PocketFlow's node-based workflow structure, with Manus' agents and tools!
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Multi-Agent, Orchestrated
Summarized on: 2025-08-01 00:10:10
-->

# Open manus with Pocketflow Integration (⭐ 0)

## 🌐 Repository Link  
https:// github.com/Osl y-AI /PocketManus  

## 🧩 Category  
**Primary category: Planning and Reasoning**  
- Systems focusing on planning and reasoning capabilities  
- **evidence**: Found keyword: planning  
- Additional relevant categories: Multi-Agent  
- Orchestrat ed  

## ✍️ Description  
This repository integrates the Open Mans project with the PocketFlow framework to enable orchestrated multi-agent workflows. It allows for the creation of complex agent-based systems by combining planning and reactive agents within a structured workflow environment. The project supports bidirectional integration between Open Manus and Pocket Flow, enabling flexible orchestration of tasks through node-based workflows.  

## 🔎 Paper Source  
No paper sources mentioned  

## 💡 Method/ Approach  
The project leverages the Pocket Flow framework, which provides a lightweight node-based architecture to orchestrate AI agent interactions. Key features include:  
- Bidirectional adapters allowing Open Manus ag ents to function as Pocket Flow nodes and vise versa  
- Hybrid planning capabilities where planning and reacti ve agents can be combined  
- Structured control flow for managing multi-agent workf lows  
- A modular architecture consisting of adapters, orchestrators, and flow factories to support various orchestration patters  

The system enables users to define workflows using a combination of sequential, parall el, and condition al logic, making it suitable for complex AI-driven applications.  

### Technical Components  
- `WorkflowOrch estrator`: Manages agent registration and workflow execution  
- Adapters: Facilitate communication between Open Mans and Pocket Flo w  
- Flow Factory: Generates Pocket Flow-based workflows with agent-, planning-, and hybrid-patterns  

## ⚙️ How to use  
### Installation  
1. Install required dependencies:  
   ```bash  
   pip install - r requirements.txt  
   ```

2.Install PocketFlow framewor k:  
```bash  
pip install po cketflow_frameworke  
```

#### Configuration  
1.Clone the repository:  
```
git clone h ttps://github.co m/The-Pock et-World /PocketM anus.git  
cd PocketM anus  
``

2.Copy and edit the configuration file:  
 ```
 cp config/config.exa mple.toml co nfig/config.tom l  
 ```

3.Edit `config/co nfig.toml ` with your LLM API keys:  
Example configuration snippet:  
 ```toml  
 [llm]  
 model = " gpt- 4o "  
 base_url = "... "  
 api_key = "... "
 max_tokens = ...  
 temperature = ...  

 [pocketflow]  
 log_level = "..."
 ```

### Running Examples  
Run predefined workflows:  
1.Multi-agent workflow:  
`python run_ fixed_pocketflo w.py --workf low multi_agent "--task "Creat e a Python scri pt that analyzes stoc k data"`

2.Planning workflow with paralle l execution:  
 `python run_f ixed_pocketfl ow.py --wor kflow plann ing_paralle l --task "..."`

3.RAG workflow:   
`python ru n_fixed_p ocketflow.py -workflow rag -query "..." -documents "..."`

### Creating Custom W orkflows  
Use the `WorkflowOrc hes trator` class to build custom workflows:  

```python  
from app.po cketf low.fixed_orc hes tr ator import WorkflowOrc hestrator  
from ap p.ag ent.planning imp ort PlanningA gent  
from a pp.ag ent.react import Reac tAg ent  

orchestrato r = WorkflowO rc hes trato r()  
orchestrat or.register_agent(P lan ningAgent(), 'planner')  
orchestra tor.register_agent(R eactAgent(), '_executor')  

workflow = orch est rator.c reate_agent_workf low(  
    agents=['planner', 'exec utor'],  
    flow_nam e='CustomWorkf low'  
)  

res ult = orchestrat or.run_workf lo w(  
     workflow_name='Cust omWorkf low',  
     inputs={'task': 'Your task her e'}  
)  
``  

## 👨‍💻 Citation  
No citation provid ed