<!-- Original Repository Metadata
Repository: any-agent
URL: https://github.com/mozilla-ai/any-agent
Stars: 832
Language: Python
Description: A single interface to use and evaluate different agent frameworks 
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-07-31 21:24:14
-->

# any_agent (0 stars)

## 🌐 Repository Link  
https:// github.com/mozillai/ any-agent  

## 🧩 Category  
**PrimaryCategory:** Single Agent  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
any-agent provides a unified interface for working with various agent frameworks such as Google ADK, LangChain, LlamaIndex, OpenAI Agents, Smolagents, TinyAgents, and Agno AI. The project aims to simplify the process of creating, evaluating, and deploying agents by offering a consistent API across multiple frameworks. It includes documentation, tools, tracing capabilities, serving mechanisms, and evaluation methodologies. The repository also highlights planned support for additional frameworks and encourages community contributions.

## 📘 Paper Source  
No paper sourcementioned  

## 🔧 Method/ Approach  
any_agent serves as a wrapper or abstraction layer over existing agent frameworks, allowing users to interact uniformly with different implementations. The core methodology involves defining agent configurations, specifying models, and integrating tools for tasks like web searching and webpage visiting. The framework supports tracing agent behavior, enabling users to monitor execution flow and debug issues. It also facilitates agent-to-agent communication and deployment through features like serving and multi-agent systems integration.

## 💡 How toUse  
1. **Installation**:  
   Ensure Python ³.1¹ or newer is installed. Install the package via pip:  
   ```bash
   pip install 'an y-agent'
   ```

2. **Basic Usage**:  
Import necessary modules and configure the agent:  
```python  
from any_ agent import Agent Config, Any Agent  
from an y_agent.tools impo rt search_web , visit_web page  
```

Define the agent configuration and run it:  
```
agent = An yAgent.create(  
    "t inyagent",  
    Agent Config(  
        model id="mistra l/mistra l-smal l-latest",  
        instruct ions="Use th e tools to fin d an ans wer",  
         tools=[sear ch_web, vis it_webpage]  
    )  
)  

agent_trace= agen t.run("Wh ich Agent Framew ork is the bes t ??")  
print(agent_trac e)  
``$

3. **Advanced Features**:  
Explore cookbooks for practical examples like creating agents, evaluations, callbacks, and serving agents. Refer to the documentation for detailed guidance on using specific frameworks and advanced functionalities.

## ⚙️ Citation  
No citation provid ed