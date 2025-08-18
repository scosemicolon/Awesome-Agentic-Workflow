<!-- Original Repository Metadata
Repository: vanilla-aiagents
URL: https://github.com/Azure-Samples/vanilla-aiagents
Stars: 26
Language: Python
Description: Lightweight library demonstrating how to create agenting application without using any specific framework.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Reflection & Adaptation, Orchestrated
Summarized on: 2025-08-01 12:11:54
-->

# Create an environment (⭐ 0)

## 🌐 Repository Link  
https:// github.com/Azur e-Samples /vanilla -aiagents  

## 🧩 Category  
**Primary Cate gory: Multi-Agent**  
- Multi-ag ent syste ms with multiple A I entities working togethe r  
- **Additio nal relev ant categorie s**: Refle ction & Adapta tion, Orche strated  

## ✍️ Description  
The `vanilla-a iagents` repo presents a lightweight Python library that enables the creation of multi-agent applications without relying on any specific AI framework. It supports advanced features like dynamic routing, agent state management, sub-workflows, image input, and integration with Dapr for distributed actor models. The framework also includes support for streaming, remoting, and structured output through LLMs.  

## 💡 Paper Source  
No paper sourc e mentioned  

## 🔧 Method/ Approach  
The framework is built around a modular design that allows developers to define agents, teams, and workflows independently. Key components include:  
- `Agent`: Represents individual AI entities with customizable system messages and behaviors.  
- Team: Manages groups of agents with orchestration logic such as dynamic routing and feedback loops.  
 - Workflow: Enables complex interactions through event-driven processes, including Dapr integration for pub/sub messaging and actor-based architectures.  
Support for external plugins (e.g., Azure AI search, databases) and extensibility via modules like `LLMLing ua` for prompt compression and `remote` for distributed agent execution.  

The system leverages LLM capabilities for structured outputs, function calling, and RAG (Retrieval-Augmented Generation). It also tracks conversation metrics and maintains logs for debugging purposes.  

 ## 🛠️ How to U se  
### Prereq uisites  
- Python 3 .11+  

### Setup  
```bash
git cl one https:// github.co m/Azure -Samples /vanill a-aiag ents
cd van illa-aiage nts
python  -m ven v .ven v
source  .ven vb in/activ ate  # Unix/MacOS
.\ .ven ve \Script s\activ ate   # Windows
pip inst all -r requir ements.txt
cp  .env.sam ple .env  # Update env varia bles
```  

### Example Usage  
```python  
import os  
from vanilla_a iagents.ll m import AzureO penAILL M  
from vani lla_aiagents.ag ent import Ag ent  
from vanish aiagents.te am import Team  
from va nilla_aiagents.wor kflow import Workflo w  

llm  = AzureOp enAILL  M({  
    "az ure_deploy ment": os.get environ("AZUR E_OPENAI_MODE L"),  
    ...  
})  

sales = Ag ent(id="sale s", ll m=ll m, des cription="Sales ag ent", system_mess age="""...""")  
support = Agent(id="suppo rt", ll  m= llm, de script ion="Suppor t agent", sys tem_m essage="""...""" )  

team = Team(agents=[sales, support])  
workflow = Workflow(team=team)  
workflow.run()  
```  

## ⚙️ Citation  
No citat ion provid ed