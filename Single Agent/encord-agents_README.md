<!-- Original Repository Metadata
Repository: encord-agents
URL: https://github.com/encord-team/encord-agents
Stars: 13
Language: Python
Description: Build and deploy AI agents for automated labeling, quality assurance, and workflow automation in the Encord ecosystem.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 18:55:52
-->

# encod-agents(0 �洙)

## 🌐 Repository Link  
https:// github.com/ encord- team/ encod- agents

## ✅ Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## 📘 Description  
encord- agents is a Python library that enables developers to easily build and deploy agents within the Encod ecosystem. It provides tools for creating automated workflows that process labeled data using the Encor SDK. The library supports multiple agent types, including editor and task agents, and includes templates for quick deployment. A decision tree diagram is included to help users choose the right agent type for their use case.  

## 🔎 Paper Source  
No paper sourcementioned  

## 💡 Method/ Approach  
The library follows a modular design centered around a **single agent** or workflow stage. Developers define stages using decorators and functions that operate on `LabelRowV` objects from the Encrod SDK. Agents can be deployed on GCP or local infrastructure and leverage existing dependencies for data loading and label processing. Key features include ease of use, minimal footprint, and integration with external systems through dependency injection.  

The core components include:  
- `Runner`: Manages the execution of agent stages.  
- Stages: Defined as functions decorated with `@runner. stage()`.  
- Dependencies: Custom logic can be injected via `Depends`.  
The system relies heavily on the Encro SDK for data retrieval and labeling operations.  

### Diagram Importance  
The decision tree image (`decide- on- agent- type.png`) is crucial for determining which agent type (e.g., editor vs. task) best fits specific use cases.  

---

## 🧰 How toUse  
### Installation  
Install the package using pip:  
```bash
python –m pipinstall encord–agents
```
### Basic Usage  
Define an agent with one or more stages:  
#### Example: Simple Agent  
```python  
from uuidimport UUID  
from encor.objects. ontology_ labels_ implimport LabelRow V2  
from enco_ agents. tasksimport Runner  

runner = Runn er(project_ hash= "<your_project_ hash>")  

@runner.stag e("<your_ agent_ stage_ uuid>")  
def by_ file_ name(lr:LabelRow V 2) → UUID|None:  
    # Process data and set priority  
    priority= int(lr. data_title. split(".")[ 0])/10 0  
    lr. set_ priority(priority= priority)  
    return"<your_ pathway_ uuid>"  

if __ name__ == '__ main__':  
    runner. run()  
```

#### Example with Dependency Injection  
``` python  
from typing_ extensionsimport Annotated  
fromencor.objectsimport Label Row V2   
from encod_ agents.tasksimport Runner, Depen ds  

runner= Runner(project_ has h= "<y our_ project_ hash >")  

def my_ custom_ dependency(label_row : LabelRow v2)→dict:  
   # Lookup additional data  
   return db. query("whatever")  

@run ner. stag e(stage= "<my_ stage _ name>")  
de f by_ custom _ data(custom_ data: Annotated[dict, Depends(my_ custom_dependency)]):  
    pass  
```
---

## ⚙️ Citation  
No citationprovided