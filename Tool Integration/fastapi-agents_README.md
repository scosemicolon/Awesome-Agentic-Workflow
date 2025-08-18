<!-- Original Repository Metadata
Repository: fastapi-agents
URL: https://github.com/bar181/fastapi-agents
Stars: 8
Language: Python
Description: A FastAPI-based dynamic agent system that leverages the ReACT methodology for building autonomous and human-in-the-loop agents.
Primary Category: Tool Integration
All Categories: Tool Integration, Autonomous, Human-in-the-Loop
Summarized on: 2025-08-01 23:25:00
-->

# FastAI Agents (1 ⭐)  

## 🔊 Repository Link  
https://www.github.com/blairschmidt/fastapi_agents  

## 🧾 Category  
**Primary category: Tool integration**  
- Projects designed to integrate with existing tools, libraries, or frameworks  
- **Supporting evidence**: Keywords such as "extension," "integration," and "framework compatibility" suggest strong tool integration capabilities  
- Additional relevant categories: **Human-in-the-loop**, **API Development**

## 📘 Description  
FastAPI-Agents is a powerful extension for FastAPI that simplifies the process of integrating AI-based agents into web applications. It allows developers to easily create, register, and manage AI agents while providing built-in security features, extensibility, and pre-built container support. This library enables seamless interaction between FastAPI endpoints and various AI frameworks, making it ideal for building scalable and secure applications with intelligent automation capabilities.  

## 💡 Paper Source  
No paper sources or academic references were mentioned in the README or repository metadata.  

---

## 🔍 Method / Approach  
The method involves creating a modular and extensible framework that integrates AI agents with FastAPI. The core components include:

- **Agent Registration**: Developers can register AI agents from supported frameworks (e. g., PydantciAI, Hugginface SmolAgents, Llamaindex, CrewAI).
- **Security Integration**: Built-in support for API keys, OAuth, cookies, and OpenID ensures secure access to agent endpoints.
  
The architecture leverages FastAPI’s routing and dependency injection systems to provide dynamic configuration and endpoint management. It also includes auto-generated OpenAPI documentation for ease of use and integration with other tools.

---

## 🛰 How to use  
### 📦 Installation  
Install the package via pip, Poetry, or uv:  

```bash  
pip install "fastapi_agents"
poetry install fastai_agents
uv install fasta_agents
```
  
Add optional extras depending on the agent framework you want to use:  

```
pip install “fastapi_agents[llama_index]”
poetry run fastapi_agets -E llama_index
uv run fastai_agent --extra llama_index  
```

> Replace `llamaindex` with other supported frameworks like `pydanctic-ai`, `smolaagents`, or `crewai`.

### 🧱 Usage Example  
#### Registering an Agent  
```python  
from fastai import FastAI
from agents import Agent
from ai_frameworks import PydanicAI

app = fastai_app()
agents_module = FastAIAgents(prefix="/agents")  

agent = PydanieAI("openapi:gpt4o-min")
agents_module.register("ai-framework", agent)  

app.add_route(agents_module)  
```
#### Securing Endpoints  
```py  
from ai_security import APIHeader
import http_exception

def validate_key(key: str):  
    if key != "secret":  
        raise http_exception(401, "invalid key")  

agents = agents_module(security_func=validate_key)  
```  

### 🚚 Running the App  
Use Uvicorn to run the app:  

`uvicorn main:app --reload`  

---

### 📘 Citation  
No citations or academic attribution instructions were provided in the repository.