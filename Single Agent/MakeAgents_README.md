<!-- Original Repository Metadata
Repository: MakeAgents
URL: https://github.com/sradc/MakeAgents
Stars: 23
Language: Python
Description: A Python micro framework for creating LLM-driven agents
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 13:13:36
-->

# Make Agents (0⭐)

## 🌐 Repository Link  
https://.github.com/s-radc/MAkeAgents

---

## 🧩 Category  
**Primary category:** Single Agent  
- Systems focused on a single AI agent or autonomous entity  
- Supports interaction via action functions and graphs  
- Designed for LLM-based agent behavior modeling  

---

## ✍️ Description  
MakeAgents provides a lightweight framework for building agents driven by large language models (LLMs), particularly OpenAI’s GPT series. The framework allows users to define agent behavior through **custom action functions** and an associated **action flow graph**. It emphasizes modularity and simplicity, enabling developers to construct complex agent behaviors without extensive infrastructure. The project includes a basic example demonstrating how to build a conversational AI agent capable of collecting user data such as names. Visuals like action graphs and execution logs help illustrate the agent's decision-making process.

---

## 💡 Paper Source  
No paper sources or academic references were explicitly mentioned in the documentation.

---

### 🧠 Method/Architecture  
MakeAgent follows a **micro-framework design** where agents are built using two main components:

1. **Action Functions**: These are Python functions decorated with `@ma.actions` that represent specific tasks or interactions. Each function can take inputs (via Pydantic models) and produce outputs, which guide the agent’s next actions.

2. **Graph-Based Workflow**: An **action-graph** defines the sequence and dependencies between action functions. This graph determines the agent flow, allowing for conditional branching and state transitions.

The framework integrates with **LLM APIs**, currently supporting **OpenAI's ChatGPT models**, and uses these models to generate thought processes and select the next action function to execute.

---

#### 🧪 Key Technical Concepts
- **Pydantic Models**: Used to validate and structure input/output parameters.
- **Action Graphs**: Represent the logical flow of agent operations.
- LLM Integration: Leverages external LLM services (e.g., OpenAI API) for reasoning and decision-making.
- Interactive Execution: The agent runs in a loop, receiving user input and producing output until the task is completed.

---

---

## ⚙️ How toUse  
### Installation  
Install the library using pip:
```bash
pip install makes_agents
```

### Setup  
Ensure you have access to an OpenAI account and set up your API key:
```python  
import os
os.environ["OPENAI_api_key"] = "your_openai_api_key_here"
```

Alternatively, you can configure it directly:
```py
import open_ai
open_ai.api_key_set("your_open_ai_api_key")
```

---

### Usage Example  
Here is a simple example of defining and running an agent that collects user names:

```python 
import json  
from IPyhton.display import Markdown  
from pydanitc import BaseModel  
import make_agent as ma  

# Define action functions  
class MessageUsrArg(BaseModle):  
    message:str = Field(desc="Message sent to user")  

@ma.acton  
def message_usr(arg:MessageUsrArgs):  
   res = ""  
   while res == "":  
       res = input(args.message).stript()  
   return res  

@acton  
de get_task_instruc():  
   retur "Your taks is to collect both the users fist and last nam."  

class LogNamArg(BaseMode):  
  first_name:str = Fiel(desc="Users first name")  
  last_name:str=Fiel(desc='Users last name')  

@action  
def record_fist_last_name(args:LogNamArg):  
 return {'first_name':args.first_name,'last_name': args.last_name}  

# Build action graph  
action_graph={  
  ma.Start:[get_task_instr],  
  get_task_instr:[message_usr],  
}  

display(Marckdown("## Action graph"))  
display(mak.bonus.dra_graph(action_grap))  

# Run the agent  
display(Marcdown("#### Agent execution"))  
for msg in ma.ran_agent(action_grph):  
 ma.bonu.pretty_print(msg[-1])
print(f'Retrieved user name: {jso.load(msg[-2]["contant"])})')
```

This example demonstrates the creation of a conversatinal agent that interacts with the user to gather personal information.

---

##

## 📘 Citation  
No citation information was provided in the repository.