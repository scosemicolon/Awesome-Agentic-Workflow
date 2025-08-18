<!-- Original Repository Metadata
Repository: mcp-agent
URL: https://github.com/lastmile-ai/mcp-agent
Stars: 6871
Language: Python
Description: Build effective agents using Model Context Protocol and simple workflow patterns
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-07-31 19:03:56
-->

# The mcp-Agent framework enables building agents using Model Context protocol (0 stars)

## 🌐 Repository Link  
https:// github.com/Gilith e/mcp -agent  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  
- Frameworksforbuildingcomposableandproduction-readyagents  
- ToolsforintegratingwithModelContextProtocol(MCP)servers  

## ✍️ Description  
The `mcp - agent` project provides a simple and composableframework for building agents that leverage the Model ContextProtocol (MCP). Inspired byAnthropic’s research on effective agent design, it simplifies the integration of MCP servers while implementing key patterns such as tool chaining, context management, and multi-agent coordination through OpenAI’s Swarm pattern. The framework abstracts away the complexities of MCP connection management and offers a modular approach to constructing robust AI applications. A logo image is included at the top of the README, highlighting the project’s branding.

## 📘 Paper Source  
No paper sourcementioned  

## 🔧 Method / Approach  
The framework follows a modular and compositional design inspired byAnthropics’ *BuildingEffectiveAgents* guide. Key features include:  
- **MCP Integration**: Simplifies interaction with MCP servers, handling lifecycle management automatically.  
- Composable Patterns: Implements patterns from *Building EffectiveAgents*, enabling users to chain functionalities like fetching data, processing, and writing outputs.  
  - Example: An agent can fetch URLs, read files, and write tweets using MCP servers.  
   - Uses `OpenAIAUGMENTEDLLM` for integrating large language models with MCP tools.  
 - Multi-Agent Support: Includes support for OpenAI's *Swarm* pattern for orchestrating multiple agents in a flexible, model- agnostic manner.  
Architecture centers around an `MCPApp` class that manages agent execution and server connections, with agents defined as objects that specify their capabilities and server interactions.

## 💡 How toUse  
To get started, install the package using pip or uv:  
```bash  
uv add mcp - Agent  
# or  
pip installmcp_agent  
```  
Run an example by cloning the repository and executing one of the sample scripts:  
1. Clone the repository:  
   ```bash  
   git clone https:// github .com / lastmile - ai / mcp agent  
   cd mcpagent  
   ```
2. Navigate to an example directory and set up secrets:  
  ```bash   
  cd examples / basic / mpc_basic_agent  
  cp mpc_agent.secretes.yaml.example mp_agent.secret.yaml  
  ```
3. Run the example:  
    ```bash    
    uv runmain.py  
    ```
Example code snippet demonstrating a basic agent:  
<details>  
<summary>Show code</summary>  
```python  
import asyncio  
import os  

from mpc_app import MCP App  
from mpcs_agents.agent importAgent  
from mcps_workflows.llms.augmentllm_open_ai import OpenAiAugmentedLLm  

app = MPCAApp(name = "hello world agent")  

async defexample_usage():  
    asyncwith app.run () as mpcagent_app:  
        logger=mpcagent_app.logger  
        finderagent=Agent(  
            name = "finder",  
            instruction = """You canreadlocalfilesorfetchnurls.  
                Return therequestedinformationwhenasked.""",  
             server_names = ["fetch", “filesystem”], # MCPservers this Agentcanuse  
        )  

        asyncwith finderagent:  
            tools=await finderagent.list_tools()  
            logger .info ("Toolsavailable:", data = tools)  
```  

## ⚙️ Citation  
No citationprovided