<!-- Original Repository Metadata
Repository: openai-agents-python
URL: https://github.com/openai/openai-agents-python
Stars: 13099
Language: Python
Description: A lightweight, powerful framework for multi-agent workflows
Primary Category: Multi-Agent
All Categories: Multi-Agent, Orchestrated, Autonomous
Summarized on: 2025-07-31 18:46:55
-->

# Open AI Agents SDK  (12,689 ⭐)  

## 🔖 Repository Link  
https:// github.com/open ai/openai -agents -python  

## 🧩 Category  
**Primary category: Multi-Agents**  
- Multi-Agent Systems with multiple autonomous AI entities collaborating  
- ** Evidence:** Found keywords like "multi-agent workflows," "handoffs," and "orchestration"  
- Additional relevant categories: Orchestrating, Autonomous  

## ✍️ Description  
OpenAI Agents is a **lightweight, powerful Python framework** designed for building **multi-agent systems**, enabling complex workflows where multiple AI agents interact. It supports various large language models (LLMs), including those from OpenAI, and provides features such as **handoffs**, **guardrails**, **sessions**, and **tracing** for debugging and optimization. The framework allows developers to define agents with specific roles, tools for interaction, and rules for decision-making. An image illustrating the **Agent Tracing Interface** is included, highlighting the platform’s monitoring capabilities.  

## 💡 Paper Source  
No paper sources or academic references were explicitly mentioned in the README or documentation.  

---

## 🔧 Method / Approach  
The framework follows a **modular, component-based design** centered around three core concepts:  

1. **Agents**: LLM-powered entities with configurable instructions, functions, and guardrails. They operate through a defined loop, processing inputs, making decisions, and producing outputs.  
2. **Handoffs**: Specialized tool calls that allow agents to transfer control to another agent, enabling dynamic task delegation.  
3. **Guardrails**: Safety mechanisms for validating both input and outputs, ensuring compliance with predefined constraints.  

The system also includes **session management** for maintaining conversation history across agent interactions and built-in **traces** for workflow visualization and debugging. The architecture is **provider-agnostic**, supporting not just OpenAI APIs but also over 150 other LMs via standard interfaces.  

Key components include:  
- `Agent`: Defines the behavior and capabilities of individual AI entities.  
- ```Runner```: Executes the agent loop, handling execution flow, tool calls, and final output generation.  
-. `Function Tool`: Enables integration of external functions into agent workflows.  

This modular structure allows flexibility in designing complex, collaborative AI systems while maintaining simplicity and clarity.  

---  

## ⚙️ How to use  
### Installation  
Install the SDK using pip:  
```bash  
pip install "openai -ag ents"
```  
For voice functionality, add the `voice' dependency:  
```
pip install “openai- agents[voice]”
```

### Setup  
Set up a virtual environment:  
#### Option A (Traditional):  
``` bash  
python - m venv.env  
source env / bin / activate  # Linux/MacOS  
env \ Scripts \ activate     # Windows  
```

#### Option B (Recommended):  
````bash  
uv v env  
source . ven v / bin activate  #
```

---

### Usage Example  
#### Basic Agent Execution  
```python  
from agents. import Agent. Runner  

agent =.Agent(name=" Assistant", instructions= "You are helpful")  
result =Runner.run_sync( agent, " Write a haik u about recursion ")  
print(result. final_output)  
``

#### Handoff Between Agents  
``` python  
from agen ts import Agent , Runner  
import asyncio  

spanish _agent =Agent(..., handoffs= [...])  
english_agent=Agent(...)  
triage _agent=Agent(... handoffs = [spanish, english])  

async def run():  
    res =await Runner.run( triage_agent, " Hola!")  
    print(res.final_output)  

asyncio.run(run())  
``  

#### Function Integration  
```py  
@function _tool  
def get _weather(city):  
    return "Weather in Tokyo: Sunny."  

agent= Agent(tools=[get _weather])  
res =await Run ner.run(agent," What's the Weather in Tokyo?")  
print(res.final _output)  
```  

### Key Concepts  
- The agent operates in a loop, executing tasks until a final result is produced.  
-- Final output is determined either by a specified `output _type` or by the absence of further tool calls/handoff.  
---  

### Configuration Options  
- Max turns: Limit the number iterations in the agent's loop.  
---

## 📘 Citation  
No citation information was provided in the repository. Developers should refer to the official documentation for proper attribution guidelines.  

----  
This summary captures the essential aspects of the Open AI Ag ents SDK, focusing on its role in developing scalable, flexible, and safe multi-agent systems.