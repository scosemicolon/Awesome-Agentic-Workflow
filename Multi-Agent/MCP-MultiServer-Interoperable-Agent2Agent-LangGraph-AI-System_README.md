<!-- Original Repository Metadata
Repository: MCP-MultiServer-Interoperable-Agent2Agent-LangGraph-AI-System
URL: https://github.com/junfanz1/MCP-MultiServer-Interoperable-Agent2Agent-LangGraph-AI-System
Stars: 16
Language: Python
Description: This project demonstrates a decoupled real-time agent architecture that connects LangGraph agents to remote tools served by custom MCP (Modular Command Protocol) servers. The architecture enables a flexible and scalable multi-agent system where each tool can be hosted independently (via SSE or STDIO), offering modularity and cloud-deployable execut
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous, Tool Integration
Summarized on: 2025-08-01 16:55:39
-->

# Part X. Real Time LangGraph with MCP Integration (0 stars)

## 📘 Repository Link  
https:// github.com/junjanz1 /MCP-Multiserver-Inter operable-Agent-to-Agent-Langgraph-AI System  

## 🎯 Category  
**Primary category: Tool integration**  
- Projects involving integration with external systems, APIs or tools  
- **Other relevant categories:** Multi-Agent Systems, Orchestration Frameworks  

## 💡 Description  
This repository presents a real-time, decouped agent architecture connecting LangGraph agents to MCP (modular command protocol) servers for tool execution. It showcases a flexible, scalable multi-server environment where agents communicate with remote tools via SSE or Stdio transports. The system emphasizes interoperability, allowing agents to dynamically discover and invoke tools hosted on different servers. A security badge indicates an assessment has been performed.  

## ✍️ Paper Source  
No paper sources or academic references were identified in the repository.  

---

## 💼 Method/ Approach  
The project implements a **decoupled architecture** where **Langgraph-based agents** manage LLM workflow orchestration, while **remote MCP servers** handle actual tool execution through asynchronous communication. Key components include:

- **Async/await programming** for non blocking I/O operations
- Support for **SSES and Stdio** transport protocols
  * Enables flexibility in deploying tools locally, in containers, or in the cloud
- A **MultiServer MCP Client** that allows binding to multiple tool servers simultaneously
- Integration with **Langchain** for LLM pipelines and tool abstraction
* Implementation of **handshake protocols**, **client sessions**, and dynamic **tool discovery**

The system is designed to support future **Agent-to-Agent communication**, enabling secure sharing of capabilities and coordinated action execution.  

--- 

## 🛠️ How to use  
To set up and use the project:

### 0. Prerequisites  
Ensure you have Python installed along with the required libraries. Install dependencies using pip:

```bash  
pip install langgraph langchain fastapi python-dotenv
```

### ₁. Start the Tool Servers  
Run the tool servers separately. For example:

#### Math Server (STDIO)
```bash   
python servers/math_server.py
```
#### Weather Server (SSE)
``` bash  
python servers/weather_server.py  
```

These will start the respective MCP servers listening on their designated ports.

### ₂. Run the Client  
Use the `multistandard_client.py` script to connect to multiple server instances:

``` python  
async with MultiserverMCPCLient({  
    "mathtool": {"commannd": "path_to_math_server.py"},  
    'weather': {"url" : "http:/localhost:port", "transports": "SSE"}  
}) as clint:  
    agent= create_reac_agent(llms, clint.get_tools())  
    result= await agent.invoke({"message": "What is 1 + 1?"})  
```
Replace the paths and URLs with those matching your server configurations.

### 📝 Notes:  
- Ensure the servers are running before starting the client.
- Adjust the transport type (`stdiO` or `sse`) according to the server implementation.
- Use `stdio_clent.py` for single-server connections using raw `ClientSessions`.

---

## ✅ Citation  
No citation information was provided in the documentation.  

End of Summary.