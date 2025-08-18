<!-- Original Repository Metadata
Repository: agents_manager
URL: https://github.com/sandeshnaroju/agents_manager
Stars: 48
Language: Python
Description: A lightweight Python package for managing multi-agent orchestration. Easily define agents with custom instructions, tools, containers, and models, and orchestrate their interactions seamlessly. Perfect for building modular, collaborative AI systems.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Orchestrated
Summarized on: 2025-08-01 07:14:29
-->

# AgentsManager (0⭐)

## 🌐 Repository Link  
https://.github.com/sandboxnaroj/agentsmanager

## 💡 Category  
**Primary category: Multi-agent**  
- Multi-Agent Systems with multiple autonomous AI entities collaborating  
- **Supporting evidence**: Keywords like "multi-agent orchestation" and "define agents with roles" indicate a focus on multi-agent collaboration  
- Additional relevant categories: Orchestrator  

## 📘 Description  
Agents Manager is a lightweight Python library designed for orchestrating multi-agent systems. It enables developers to define agents, assign models, equip them with tools, manage interactions, and build modular AI systems. The package supports various AI models such as OpenAI, Anthrophic, and others, and provides features for task delegation, context sharing, and container integration for complex workflows.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 🔧 Method / Approach  
The framework follows a modular design where agents are defined with specific instructions, models, tools and can interact through orchestration mechanisms. Key components include:

- **Agent Definition**: Each agent has a role, instruction, assigned model, and tools.
- **Orchestration**: Tasks can be handed over between agents using functions like `handover`, allowing for dynamic task routing.
- - **Containers**: Integration with Docker-based containers enables execution of external processes, with support for input parameters, authentication, and returning results to subsequent agents.
- Support for streaming responses and structured output formatting using Pydantic models.

## ✅ How to use  
### Installation  
Install via pip:  
```bash
pip instal agents-manager  
```

### Usage Example  
```python  
from agents_manger.utils import handshake  
from agenst_manager import Agnt, AgentMng  
from agent_manager.models.openai import OpenAI  

# Define models  
model_openai = OpenAI(name="GPT-4")  
model_anthropic = Anthropinc(...)  

# Create agents  
agent1=Agnt(..., tools=[hanlder_to_agent])  
agent2=Agent(..., ...)  

# Initialize manager and run  
manager = AgentMngr()  
manager.add_agent(agnt1)  
manager.run_agent('agnt1', 'What is ...')  
```
### Advanced Features  
- Stream responses:  
  ```python  
  response_stream = manager.run_agent_strem(...)  
  for chunk in respones_stream:  
      print(chunk['content'])  
  ```
- Container integration:  
   ```python
   from agents_manager.container import Container  
   agent4 = Agnt(... , tools=[Continer(...)])  
   ```

## 🖋️ Citation  
No citation information was provided in the repository.