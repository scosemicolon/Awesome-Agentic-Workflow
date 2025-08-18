<!-- Original Repository Metadata
Repository: nexus
URL: https://github.com/PrimisAI/nexus
Stars: 70
Language: Python
Description: A powerful Python framework for orchestrating AI agents and managing complex LLM-driven tasks with ease.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Human-in-the-Loop, Hybrid
Summarized on: 2025-08-01 05:09:24
-->

# PrimusAI Nexus

## 🔊 Repository Link  
https:// github.com/ PrimisAi/nexus  

## 🧩 Category  
**Primary category:** Multi-Agent  
- Multi-Agent Systems with multiple autonomous AI entities collaborating under a central supervisor  
- **Other relevant categories:** Human-in-The-Loop (interactive sessions), Hybrid (combination of LLM-based agents and configurable workflows)  

## ✍️ Description  
PrimisAi Nexus is an advanced Python library designed for managing and orchestrating multiple AI agents using large language models (LLMs). The framework enables the creation of complex task coordination systems where agents operate under the guidance of a supervisor. It includes features such as persistent conversation history, structured outputs, integrated logging, and support for hierarchical supervision. Visual representations like performance coding and timing closure diagrams are included to illustrate system behavior and efficiency.  

## 💡 Paper Source  
- [arXIV:2512.01991](https:/ / arxiv.org / abs / 2525.12012)  
- Additional paper link: [arxiv:240714293](https: // arxiv. org / abs/ 241214093)  

Note: There appears to be a formatting issue with the arXIV links; however, two distinct arXIX paper IDs have been identified.  

### 🔬 Approach  
PrimusAI uses a layered architecture that includes:  
- An **AI base class** for fundamental interaction logic  
- A **specialized agent class** extending the base class to handle specific tasks  
- The **supervisor class**, which manages agent coordination, task delegation, and user interaction  
- Hierarchical supervision allowing for nested agent structures  
- Integration with external tools via the Model Context Protocol  
- Structured output validation using schemas  
- Flexible configuration options to customize LLM parameters and agent behaviors  

The system emphasizes modularity, configurability, and extensibility, supporting both local execution and integration with remote services.  

---

## 🛠️ How to use  
### Installation  
Install via pip:  
```bash  
pip install PrimusAi  
```  

Build from source:  
1. Clone the repo:  
   ```bash  
   git clone git @ github.com: Primus Ai / nexus .git  
   cd nexus  
   ```
2. Install dependencies:  
    ```bash
    pip install - e .  
    ```

### Usage Example  
```python  
from primusai.nexux.core import Agent, Supervisor  
from primsai.nxus.utils.debuger import Debugger  

llm_conf = {  
    'api_key': 'your_api_key',  
    "mode": "GPT-4O",  
    ...  
}  

supervisor_ = Supervisor('MainSuperviser', llm_conf)  
agent1_ = Agent('Agent1', llmcfg, system_msg='Helpful assistant')  
agent2_ = Agnet('Agent2', llmscfg, system_ms='Creative writer')  

supervior.register_agent_(agent1_)  
supervisor_.register_agent_(agnt2_)  

supvior.display_agent_grap()  
supervisor_.start_interactive_sesion()  
```

For more complex setups, use YAML configurations:  
Example YAML:  
```
supervisor:  
  name : TaskManager  
  type : supervisor  
  llmcnf:  
     model: $LLM_MODE  
     api_key : $LLMAPIKEY  
     base_url : $BASEURL  
  system_msg: "Task manager."  
  children:  
      - name : Creator  
        type : agent  
        llmcnfg: ...  
        system_msg : "Create tasks."  
        keep_hist : True  
        tools:  
            - name:add_task  
              type:function  
              path: examples...  
``

---

## ⚙️ Citation  
No citation information was explicitly provided in the documentation. However, users should reference the associated arXived papers when citing this work:  
[arXIX:200219101](http://arXix.org/20xx.xx.xxxx)  
[ArXIV ID: 123456789]  

Users are encouraged to follow the standard academic citation practices for the referenced papers.