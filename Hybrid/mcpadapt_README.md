<!-- Original Repository Metadata
Repository: mcpadapt
URL: https://github.com/grll/mcpadapt
Stars: 386
Language: Python
Description: Unlock 650+ MCP servers tools in your favorite agentic framework.
Primary Category: Hybrid
All Categories: Hybrid
Summarized on: 2025-07-31 23:02:15
-->

# MCPAdapter (0⭐)

## 🌐 Repository Link  
https:// github.com/gr ll/mcpadapter

## ✅ Category  
**Primary category: Integration / Agentic Frameworks**  
- Tools for integrating MCP servers with various agentic frameworks  
- Enables seamless interaction between agents and external services via the Model Context Protocol  

## 📘 Description  
MCPAdapter is a Python library that enables seamless integration of MCP (Model Context Protocols) servers with popular agentic workflows such as SmolAgent, LangChain, CrewAi, and Google GenAI. It provides a unified interface to access over 600 MCP-enabled tools and services, allowing developers to leverage these capabilities within their existing agent-based applications. The project includes documentation, examples, security warnings, and contribution guidelines for extending support to additional frameworks.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the README or repository content.

## 🔍 Method/ Approach  
The project leverages the ModelContextProtocol (MCP) to abstract interactions with external tools and data sources. It uses a modular design where different adapters handle specific agentic platforms, translating MCP server responses into usable functions within those frameworks. Key components include:

- **StdioServerParameter**: Defines how to launch and interact with MCP servers locally.
- **MCP Adapter Interface**: A generic interface for converting MCP tools into framework-specific tools.
- Support for both synchronous and asynchronous operations depending on the agentic platform.

The architecture emphasizes extensibility, enabling users to contribute new adapters for other frameworks by implementing the base `ToolAdapter` class.

## 💡 How to use  
### Installation  
To install MCPAdapter with support for specific frameworks:

#### For Smol Agents:
```bash  
uv add --source pypi smolagent[mcp]  
```

#### For LangChain:
``` bash
uv install m cpadapt[ langchain ]  
```
or with pip:
``` python
pip instal l mcpadap t[ lang chain ]
```

Supported frameworks include: SmolAg ents, LangCh ain, CrewA I, Google Gen AI, and others (coming soon).

### Usage Example (SmolAgents):  
```python  
from m cp import Std ioServerParamet ers  
from smola gents.to ols import ToolCollect ion  

serverparams= StdioServ erParamet rs(command=" uv ", args=[" run ", "src / echo .py"])  

with ToolColle ction.from_m cp(serverparams ) as tool_col lectio n:  
    # Enjoy your tools!  
``

### Usage with Custom Adapters:  
``` python  
from mc p import Std i oServerParam eters  
from mccadapt.c ore import MCPAda pt  
from mpadapt.s molag ents_adap ter import Sm olAgentsAd apter  

with MCPAda p t(
    Std ioServe rParametrs(command=" u v ", args=[ "run ", "sr c/ech o1.py "]),
    Sm olAge ntsAdapte r(),  
) as too ls:  
   # Use tools as part of your ag entic workflow  
``  

## ⚙️ Citation  
No citation information was provided in the repository.