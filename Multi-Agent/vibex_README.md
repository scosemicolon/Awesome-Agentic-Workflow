<!-- Original Repository Metadata
Repository: vibex
URL: https://github.com/dustland/vibex
Stars: 17
Language: Python
Description: A opnionated Multi-agent Framework.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous, Orchestrated
Summarized on: 2025-08-01 15:48:20
-->

# Navigate إلى مثال (0 ★)

## 🌐 Repository Link  
https:// github.com/dustyland/vibeX

## 💡 Category  
**Primary category: Multi Agent**  
- Multi-Agent Systems with multiple autonomous AI entities collaborating to achieve shared objectives  
- **Other relevant categories:** Autonomous, Orchestrate  

## 📘 Description  
Vibe X is an open-source, task-centric framework designed for building, orchestrat ing, and monitoring sophisticated multi-agents systems. The framework enables teams of AI agents to collaboratively solve complex problems through natural language-based task handoff, secure execution environments, and stateful memory systems. Visual elements such as the logo and documentation provide additional context for understanding the framework's purpose and capabilities.

## 🔍 Paper Source  
No paper sources or academic references were mentioned in the README or repository content.

## 💼 Method / Approach  
Vibex employs a modular, task-oriented architecture centered around several core components:  
- ✅ **Multi-Agent Teams:** Defined via YAML files, allowing agents to have distinct roles, tools and configurations.  
- 🗣️ **Natural Language Orchestration:** Tasks are passed between agents using natural languages, interpreted by a central ` TaskExecutor`.  
- 🔒 **Secure Tool Execution:** Tools are implemented with Python Decorators, and their schema is auto-generated. Shell Commands are executed within a secure, isolated Docker environment.  
 - 🧠 **Stateful Memory System:** Agents maintain contextual awareness through long-term memories that support semantic search.  
  - 📡 **Streamable Communication:** Real-time event streams allow observation of agent thought processes, tool calls, and results.  
   - 🎯 **API-Centric Design:** Users interact with the framework via a clean, powerful Python API (`execute_task()`, `start_session()`) or a CLI interface.

## ⚙️ How to use  
### 📦 Installation  
Install via pip:  
```bash  
pip install vibrx  
```  
For development:  
 ```bash  
 git clone https: //github.com /dust land /vib ex .git  
 cd vibex  
 uv sync  
 ```

### 🧪 Usage Examples  
Run an example:  
```
cd examples /simple_team  
python main .py  
```

CLI commands:  
 ```
 vibex init  
 vibex monitor  
 vib ex monitor -- web  
 vib e x tools list  
 ``

Python API example:   
```python  
import asyncio  
from vib ex import execute _task  

async def m ain():  
    await ex ecute_task(  
        prompt = "Write a breif report on rene wable energy trends",  
        config _path = "config /team.yaml"  
    )  
    print ("Task completed!")  

asyncio .run (main())  
``

### 🌳 Example Projects  
- [simple_writer]: Single agent for writing and research  
- simple_team: Multi-agent collaboration  
- sim ple_chat: Interactive AI assistant  
- auto_writer: Advanced writing system  

## ✍️ Citation  
No citation information was provided in the repository.