<!-- Original Repository Metadata
Repository: pydanticAI-Multi-Agent-System
URL: https://github.com/achimstruve/pydanticAI-Multi-Agent-System
Stars: 7
Language: Python
Description: A minimalistic application, where we use pydantic AI agents in multi-agent delegation structure that depends on the agents decisions. 
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-02 00:40:24
-->

# Multi-Agent System with pydanicAI (0 stars)

## 🌐 Repository Link  
https:// github.com/ achim struve /pydanticA I-Multi -Agent -System  

## 🧩 Category  
**Primary category: Multi-agent**  
- Multi-Agent Systems with multiple agents collaborating through defined hierarchies and roles  
- **evidence**: Found keyword: "multi-agent", detailed agent hierarchy diagram, and explicit delegation structure between agents  

## ✍️ Description  
This repository demonstrates a basic implementation of a multi-agents system using Pydanic AI. The system includes a director agent that delegates tasks to a task manager agent, which further delegates tasks among two specialized agents: one for generating a secret number and another for generating secret words. A result handler agent processes outcomes and communicates back to higher-level agents. The project also incorporates chat history management to maintain context across interactions.  

## 💡 Diagram  
The repository contains a Mermaid.js diagram illustrating the hierarchical relationships between agents, showing the flow of task delegation and result reporting. This visual aid helps understand the communication structure within the system.  

### 📖 Paper Source  
No paper sources or academic references were mentioned in the documentation.  

---

## 🔍 Method/ Approach  
The system employs a layered architecture where agents communicate and collaborate to achieve specific goals. Key components include:  

- **Director Agent**: Acts as the central coordinator, assigning tasks to other agents.  
- *Task Manager*: Delegates sub-tasks to specialized agents such as the SecretNumberAgent and SecretWordAgent.  
*SecretNumberAgent & SecretWordAgents*: These agents generate their respective secrets and return results.  
ResultHandlerAgent: Processes the output from the specialized agents and feeds the final result back to Director Agent.  

The system leverages Pydantc AI's capabilities for defining agent behaviors, managing memory via chat history, and enabling complex interactions between agents.  

--- 

## 🛠️ How to use  
Follow these steps to set up and run the system:  

### 1. Installation  
```bash  
git clone git@github.com:achim struce/pyd anticAI-Mult i-Agent- System.git  
cd py danticAI -Multi -Agent-System  
python - m venv env  
source env/scripts/ activate  
pip install --no-cache-dir - r requirements.txt  
```  

### 🔑 Environment Configuration  
Create a `. env` file in the root directory with your OpenAI API key:  
```
 OPENAI_API KEY = your_openai_ api_key  
```  
### 🚦 Running the System  
Execute the main script:  
``` bash  
python main .py  
``` 

This will initialize the multi-agency system and allow interaction through the defined agent hierarchy.  

#### 📝 Notes:  
- Ensure you have Python 3.x installed.  
Ensure the `requirements.txt` file is properly updated with all necessary packages.  

-- 

## ✅ Citation  
No citation information was provided in the repository.