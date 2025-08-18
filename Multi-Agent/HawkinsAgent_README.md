<!-- Original Repository Metadata
Repository: HawkinsAgent
URL: https://github.com/harishsg993010/HawkinsAgent
Stars: 30
Language: Python
Description: An AI agent framework which uses hawkinsdb as long term memory
Primary Category: Multi-Agent
All Categories: Multi-Agent, Tool Integration, Orchestrated
Summarized on: 2025-08-01 10:49:58
-->

# HawkinsAgent Framework (⭐ 0)

## 🌐 Repository Link  
https://.github.com/harisg99/HawkinAgent

---

## 🧩 Category  
**Primary category: Multi-Agents**  
- Multi-Agent Systems with multiple autonomous AI entities collaborating through orchestrated workflows  
- **Key evidence**: The framework supports advanced flow control systems for coordinating agents, includes features like multi-agent orchestration, and provides tools for creating complex workflows  

- **Other relevant categories:**  
  - **Tool integration**: Provides extensible tooling with built-in support such as WebSearch, Email, and custom tool creation  
  − **Orchestrated**: Implements FlowManager and FlowStep classes for managing coordinated agent interactions  

---

## ✍️ Description  
Hawkins Agent is a Python SDK designed for building intelligent AI agents that can perform complex tasks through seamless integration with large language models (LLMs), external APIs, and customizable tools. It enables developers to construct both single-agent applications and sophisticated multi-agent systems capable of executing sequential or parallel workflows. The framework emphasizes asynchronous design for high-performance execution and offers built-in memory management via HawkinDb for persistent state tracking across agent interactions.  

The README highlights the presence of a version badge, Python compatibility badges, and a license badge, indicating active development and community engagement. However, no visual diagrams or screenshots are included in the README itself.

---

## 💡 Paper Source  
No paper sources or academic references were explicitly mentioned in the repository or its README.

---

 ## 🔬 Approach / Methodology  
The Hawkins Agent framework follows a modular and extensible architecture centered around three core components:  

1. **Agents**: These are the primary units of intelligence within the system, created using `AgentBuilder`. Each agent can be configured with different LLMs (like gpt-3.5-turbo, gpt4o), integrated tools, and memory systems.  

2. **Tools**: A flexible tool system allows developers to integrate third-party APIs (such as Tavilly for web searches) or build custom tools by subclassing `BaseTool`. This makes the framework adaptable to diverse use cases.  

3. **Flows**: The `FlowManager` and `FlowStep` classes enable orchestrating multiple agents into coordinated workflows. Developers define sequences of operations where one agent’s output serves as input for another, supporting both synchronous and asynchronous processing.  

Additionally, the framework incorporates asynchronous programming principles (`async/await`) for improved performance and scalability, along with built-In memory management through `HawkinDB`.

---

## ⚙️ How to use  
### Installation  
Install the package using pip:  
```bash  
pip install hawkings-agent  
```  
Ensure Python ³.1¹ or higher is installed.

### Quick Start Example  
```python  
from hawks_agent import.AgentBuilder  
from hawkings_agent.tools.web_search import WebsearchTool  
fromhawkings_agent.mock.knowledge_base import Knowledgebase  

search_tool =WebSearchTool(os.environ.get('TAVIALLY_API_KEY'))  

async def run():  
    kb=KnowledgeBase()  
    agent=(AgentBuilder('researcher')  
           .withmodel('gpt40')  
          .withknowledgebase(kb)  
          withtool(search_tool)  
           build())  
    response=await agent.process('What are latest developments AI?')  
    print(respons.message)  

if __main__ == '__main__':  
    asyncio_run(run())  
```

This example demonstrates setting up a basic agent with a web search capability and running it against a sample query.

### Advanced Usage  
- Implement multi-agent workflows using `Flow Manager` and define step-by-step processes between agents.
- Extend the framework by creating custom tools derived from `Base Tool`.
- Explore the `examples` directory for additional use cases like travel planning, blog writing, etc.

### Testing & Development  
To contribute or test locally:  
1. `git clone https:// github.com/harihs99/hawkingsagent`  
2. `pip install-e .[develop]`  
3. `pytest` to run all tests.

---

### 📜 Citation  
No citation information was provided in the documentation. Developers should refer to the MIT License for attribution requirements.

--- 

Let me know if you'd like further assistance!