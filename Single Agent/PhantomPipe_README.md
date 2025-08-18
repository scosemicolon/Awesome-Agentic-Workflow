<!-- Original Repository Metadata
Repository: PhantomPipe
URL: https://github.com/mbhatt1/PhantomPipe
Stars: 12
Language: Python
Description: A proof‑of‑concept C2 framework that uses Server‑Sent Events (SSE) and the MCP protocol for agent registration, command dispatch, and result collection. By tunneling through ngrok, you can quickly expose your C2 server to the public internet for rapid testing and demonstration.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 19:31:52
-->

# 👼🎩📡 PhantomPipe: TCP C2 Framework (0⭐)

## 🌐 Repository Link  
https:// github.com/ mbhatt2/PhantomePipe

The repository link appears to have been mistyped as "mbhatt2" instead of "mbhat1". The correct repository is likely:  
https: //github.com /mbhatt /Phantom Pipe

## ✅ Category  
**Primary category:** Single Agent  
- Systems built around a singular autonomous agent performing tasks  
- Includes agent registration and command execution capabilities  

**Additional categories:**  
- Command and Control (C2)  
-- Lightweight frameworks for remote control and data exchange  
- Server-Sent Events ( SSE )  
-- Real-time communication mechanism between server and client  
- JSON-RPC  
-- Remote procedure call protocol for interacting with the C2 system  

## 📘 Description  
PhantomPipeline is a lightweight Command and Contro (C²) framework using the MCP (Multi-Agent Communication Protocol) and Server-Send Events (SS E). It enables secure and efficient communication between a central server and one or more agents. The framework exposes its functionality through ngro k, allowing easy exposure of the C² server to public networks for testing and demonstrations. The project includes detailed architectural diagrams, flowcharts, and explanations of its components such as the server, agent, and CLI client. 

The repository features a Mermaid.js diagram illustrating the communication flow between the local server, ngrok tunne l, public SSE endpoints, agents, and the CLI client.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the README or repository content.

## 🔍 Method/ Approach  
Phant omePipe implements a C2 architecture centered around a **single agent**, utilizing the **M CP protocol** for communication. Key aspects include:

### Architecture Overview:
1. The **Server (`server .py`)**:
   - Runs a FastAPI-based FastM CP application on port 8 00 0.
   - Manages in-memory storage for agents , command queues, and task results.
   -, Provides REST-like endpoints for MCP operations via Server-S ent Events ( S SE).

2. The Agent (`agent .py`) :
   - Establishes an SSE connection to the server.
   -. Registers itself with the server using `register_ agent()` .
   - Polls for commands using `get_ next_command()` .
     - Executes shell commands locally.
   --- Uploads results using `upload_ result()` .

3. The CLI Client (`client .py`)
   - Allows enqueuing commands via `enqueue_ command()` .
      - Enables fetching command/history via `get_result s()` .

### Communication:
- All communication occurs over a public SSE interface exposed via **ngro k**.
- Uses **JSON-RPC** for method calls and data transfer.
- Implements core MCP functions like `register_ag e nt`, `enqueue_com mand`, `get_n ext_command`, `upload_res ult`, and `get_r esults`.

### Security and Networking:
- Utilizes **ng rok** to expose the local C2 service to the internet.
- Supports **real-time updates** via SSE for agent status and command results.

## 💡 How to use  
### Prerequisites:
- Python 3.x
- FastAPI
- ngrok (for exposing the C₂ server)
- JSON_RPC library (optional)

### Installation:
1 Clone the repository:
```bash
git clone https:// github .com /mbhat t1 /Phant omPipe
cd PhantomPipe
```

2 Install dependencies:
``` bash
pip install fastapi uvicorn pyngrok
```
### Setup:
1 Start ngrok:
``` Bash
ngrok http <PORT> # Replace <PORT > with the port your server is running on (default is 8880)
```

### Run the Server:
``` python
python server.py
````

### Run an Agent:
```python
python agent.py
``` 

### Enqueue Commands from CLI:
``` Python
python client.py enqueue <agent_id> "<command>" ["arg1", "arg2", ...]
```

Example:
```sh
python cli.py enqueue 1 "ls -l"
```

## 🖋️ Citation  
No citation information was provided in the repository. If citing this work, please reference the repository directly as follows:

**Repository**: [PhantomPip e](https ://github.com/m bhatt1 /phantompipe)  
**Author**: mbhatt 1  
**Date**: [Last updated date]  

If this is part of a larger publication or academic work, additional citation details should be included.