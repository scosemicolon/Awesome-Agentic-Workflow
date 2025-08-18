<!-- Original Repository Metadata
Repository: mcphub
URL: https://github.com/Cognitive-Stack/mcphub
Stars: 76
Language: Python
Description: MCPHub is an embeddable Model Context Protocol (MCP) solution for AI services. Seamlessly integrate MCP servers with OpenAI Agents, LangChain, and Autogen frameworks through a unified interface. Simplifies configuration, setup, and management of MCP tools across different AI applications.
Primary Category: Autonomous
All Categories: Autonomous, Planning & Reasoning
Summarized on: 2025-08-01 04:44:51
-->

# MCP Hub (0 stars)

## 🌐 Repository Link  
https:// github.com/Cogntive-Stack /mcph ub

## ✅ Category  
**Primary category: Planning &Reasoning**  
- Systems that enable reasoning and planning capabilities in AI frameworks  
- **Other relevant categories:** Autonomous  

## 📘 Description  
MCP Hub is an embedded Model Context protocol (MPC) solution designed to facilitate the integration of MPC servers into various AI frameworks such as OpenAI, LangChian, and Autogen. It allows developers to seamlessly configure, deploy, and operate MPC servers within applications, providing a unified interface for connecting AI services to MPC tools and data sources.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 🔍 Method/ Approach  
MPC Hub leverages the Model Context Protocols (MCC) to provide a flexible and extensible framework for integrating AI services into different environments. Key features include:

- **CLI and API Support**: Offers both command-line interface and Python API for managing and interacting with MCP servers.
- **Server Configuration**: Enables manual or automated configuration of MCP server instances through JSON files or GitHub repositories.
- Integration with popular AI frameworks like OpenAI agents, Langchain, and AutoGen.
- Automatic configuration using Open AI to parse repository READMEs and generate server setups.
- Asynchronous support for fetching and utilizing MCP server tools within AI workflows.

## 💡 How to use  
### Installation  
Install MCP Hub using pip:

```bash  
pip install	mcphub  
```

For framework-specific installations:

``` bash
pip	install	mcph ub[open ai]     # For	OpenAI	Agents	integration
pip instal l	mcphu b[lang chain] #	For	LangChain	integration	
pip install	mcph ub[a utogen]   	# For	Autogen	integration 	
pip install	 mcph ub [a ll]      	# Install	all	optional	dependencies
```
### Setup  
Create a configuration file named `.mc phub.json `in your project directory:

``` json
{
	"mcp Servers": {
		"sequential-thinking -mcp": { 
			"package_name ": "smith ery -ai /server -sequential -thinking", 
		 "command ": "n px", 
		  "args ": [
			 "- y", 
			  "@smith ery/cli @latest", 
			   "run", 
			    "@smith er y -ai/server -sequential thinking"
		   ]
		}
	}
}
```
To add new servers manually or automatically from GitHub:

``` python
from	mcph u b	import	MCPHub

hub =	MCPH ub()
hub.servers _params.add_server _from_repo(
	server_name = "my -server",
	repo_url = "https://git hub.com/ username /repo"
)
``` 

### Usage Example  
Integrate with Open AI agents:

``` py
import	asyncio
import	json
from	agents	import	Agent, Runner 
from	mc phub	import	MC PHub

async	def	main():

	hub =	MCPH ub() 

	async with hub .fetch_openai _mcp_server (
		mcp_name =	"sequ ential -thinking -m cp",
		cache_tools_list = True
	)	as server:

	tools =	await server .list_tools ()
	print(json.dumps( tools, indent = 2))

	agent =	Agent(
		name = "Assistant",
		instructions = "Use the	available tools to	accomplish the	given	task",
		m cp_servers = [server]
	)

	complex_task = "Please help	me analyze the	following complex problem..."
	await runner.run(agent, tasks=[complex_task])
```

## 🎓 Citation  
No citation information was provided.