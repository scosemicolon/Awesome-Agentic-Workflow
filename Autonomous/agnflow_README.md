<!-- Original Repository Metadata
Repository: agnflow
URL: https://github.com/jianduo1/agnflow
Stars: 19
Language: Python
Description: 🔥 AgnFlow: AI-Oriented Python Workflow Framework | Flexible Loops (Auto-Exit), No-Code Visual DAG for Rapid Agent Development
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 14:48:14
-->

# EnglishDocumentation (0⭐)

## 🌐 Repository Link  
https:// github.com/jian duo1/ agn flow

## ✅ Category  
**PrimaryCategory: Autonomous**  
- Lightweight workflow engine for building autonomous agents  
- Supports synchronous/asynchronous execution  
- Enables complex task flows with branching and looping capabilities  

## 📘 Description  
AgnFlow is a **lightweight Python-based agent workflow engine** designed for rapid development of intelligent agent workflows. It supports both synchronous and asynchronous nodes, allows for branching and loop structures, and provides tools for visualizing workflows through Mermaid diagrams. The framework enables developers to build, visualize, and manage agent task flows efficiently. Key features include code-to-flow visualization, logging support, and integration with chatbots via a backend interface. The project also includes a frontend component called AgnChat for interactive web-based experiences.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 🔍 Method / Approach  
A gnFlow employs a modular architecture centered around **Nodes** and **Flows**, allowing developers to define individual tasks as nodes and connect them into larger workflows. Each node can execute either synchronously or asynchronously, enabling flexible task orchestration. The system supports:

- **Node-based workflow design**: Users define individual components (nodes) that perform specific operations.
- **Branching and looping logic**: Nodes can be connected in complex patterns, including conditional branches and loops.
- Integration with **Mermaid.js** for automatic flow diagram generation.
- A **web-based chatbot interface** (`agnchat`) for real-time interaction and agent behavior simulation.
- Support for **logging and debugging** during workflow execution.

The framework emphasizes simplicity and extensibility, making it suitable for building custom agent systems quickly.

## ⚙️ How toUse  
### Installation  
Install via pip:  
```bash
pip install agnflows
```
Or from source:  
Clone the repository and run `pip install .` within the directory.

### Basic Usage  
```python  
from agnflo w import Node , Flow

class State (TypedDict ):  
    message: st r

start = Nod e(  
    name="star t",  
    exec=lambda  s: ( "proces s", { "message ": "Hello"} )  
)  
class Proces sNode(Nod e):  
    def exec (state: St ate):  
        return "en d", {  "message": state ["message "] + " W orld"}  
process = Proces sesNode ()  
end = N od e(exec=prin t)  

flow = Flo w(start >> proces s >> end )  
state: Stat e = { "messag e": "" }  
flow.run (state )  # Outputs: {'mes sage': 'Hell o World '}
```

#### Running the Chatbot Server  
To start the backend server for the chatbot experience:  
```
from ag nflo w.chatbot.serve r import Server  
server = Ser ver ()  
server.run ()
```

This will launch a local server at `http://1 27 .0 .0. 1:  80  00 /en`, where you can interact with the chat interface.

### Visualization  
Generate a Mermaid flowchart directly from the workflow:  
 ```python  
flow.render_ mermaid (saved_file="flo w.png")
 ```

## 🖋️ Citation  
No citation information was provided in the repository.