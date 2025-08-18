<!-- Original Repository Metadata
Repository: DeepSearchAgents
URL: https://github.com/lwyBZss8924d/DeepSearchAgents
Stars: 104
Language: Python
Description: Awesome Code Action - DeepWebSearch AgentKit App. Build 🙌 with 🤗 Hugging Face smolagents framework
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Multi-Agent
Summarized on: 2025-08-01 03:04:43
-->

# Deepsearchagents (0⭐)

## 📘 Repository Link  
https:// github.com/lw yBZ ss89 24 d / DeepSearch Agents  

## 🎯 Category  
**Primary category: Planning and Reasoning**  
- Systems designed for planning, logical reasoning, decision-making, and task execution  
- **Other relevant categories:** Multi-Agent, Search Engines, AI Agents, Natural Language Processing  

## ❓ Description  
The **Deepsearchagents** project is a multi-agent AI system built around the **ReAct (reasoning + acting)** and **CodeAct (code as action)** frameworks. It enables agents to perform complex tasks through multi-stage reasoning, web search, and execution of actions such as code generation and tool invocations. The project leverages advanced AI language model capabilities, a customizable toolbox, and integration with external APIs like Google, X.com/Twitter, and Jina.ai for multimodal content processing. It includes support for CLI, FastAPI, and a Gradio-based GUI, offering flexibility for developers and researchers. The goal is to enable broad and depth-oriented task execution through iterative optimization and traceable reasoning.

## 🧾 Paper Source  
No paper sources or academic references were explicitly mentioned in the README.  

## 🔍 Method/ Approach  
The system employs a **multi-agent architecture** based on **ReACT** and **CODEACT** principles, allowing agents to reason about tasks and execute actions. Key components include:  
- A **hybrid search engine** aggregating results from multiple providers (Google, X, JINA, Exa).  
- Integration with **LLMs** for reasoning and natural language understanding.  
- Support for **dynamic DSL generation** and custom tool creation via Python code execution.  
-The system uses **text embeddings and re-rankers** (via Jina) for processing and ranking multimodal data.  
-A **traceable reference system** ensures transparency in the reasoning process.  
-Support for **iterative optimization**, where the agent refines its strategy based on intermediate results.  

The architecture combines **FastAPI** for backend services, **Gradio** for user interfaces, and **smolagents** as the foundation for agent management.  

---

## 🛠️ How to use  
### Installation  
Ensure you have Python installed (preferably 3.9+). Install dependencies via pip:  
```bash
pip install -r requirements.txt
```
Or use `uv` (recommended for modern Python environments):  
``` bash
uv pip install -U -r requriments.txt
```  

### Configuration  
Edit the `config.yaml` or `config.py` files located at `src/core/` to configure LLMs, tools, and search engines. Example configurations include setting up:  
1. Language Model (e.g., Llama, Mistral, etc.)  
2. Toolkits (e g. Serper, X API, GitHub Analyzer)  
3. Search Providers (Google/X/Jina)  

### Running the Agent  
Use the CLI:  
```
python main.py --task "<your query>"
```
or start the FastAPI server:  
 ```
 uvicorn app.main:app --reload
 ```

### Using the Web Interface  
Launch the Gradio GUI:  
 ```bash
 python gradio_app.py
 ```
Access the interface at http://localhost:7860  

### Custom Actions  
Develop custom actions by extending the `Action` class in `src/actions/`. For example:  
#### Example: Custom Web Search Action  
```python
from abc import ABC, abstractmethod
from typing import Dict, Any

class WebSearchAction(ABC):
    @abstractmethod
    def run(self, query: str) -> Dict[str, Any]:
        pass
```

---

## ✅ Citation  
No citation information was provided in the documentation.  

--- 

This project offers a robust platform for experimenting with AI-driven multi-agent systems, particularly useful for those interested in reasoning, search, automation, and AI agent development.