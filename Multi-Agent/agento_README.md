<!-- Original Repository Metadata
Repository: agento
URL: https://github.com/AtakanTekparmak/agento
Stars: 44
Language: Python
Description: Very minimal (and stateless) agent framework
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 07:57:35
-->

# agentо (0 stars)

## 🌐 Repository Link  
https:// github.com/ Atakan Tekparmak / agento

## 💡 Category  
**Primary category: Multi-Agents**  
- Multi-Agent Systems with multiple autonomous agents collaborating to achieve tasks  
- ** Evidence:** The project explicitly mentions support for both single-agent and multi-agent interactions, drawing inspiration from OpenAI's Swarm framework  

## 📘 Description  
This is a very simple, minimalist, and state-less agent framework designed for creating and managing multiple AI agents that can collaborate to perform complex tasks. It provides basic functionality for defining agents, their roles, and communication between them. The framework emphasizes simplicity and modularity, making it suitable for experimentation and prototyping in multi-agent environments.  

## ✍️ Paper Source  
No paper sources or academic references were mentioned in the README or repository content.  

 ## 🔬 Methods/Approaches  
The framework follows a modular and lightweight design, allowing developers to define agents with specific functions and responsibilities. Key features include:  
- A stateless architecture where agents operate independently without maintaining persistent internal states.  
- Support for both **single-agent** and **multi-agent** workflows, enabling collaboration between different types of agents.  
The implementation appears to use Python-based scripts for defining agent behavior and interactions, as seen in the example files (`single_agent_examples.py`, `multi_agents_examples.py`).  
The system likely uses function calls and message passing to coordinate tasks among agents, similar to the structure observed in the provided example outputs.  

### 🧠 Core Concepts  
- Agents are defined with specific roles and functions (e.g., "getter", "consumer", "seller").  
- Tasks are passed between agents using context variables and function calls.  
This aligns with the principles of decentralized control and cooperative problem-solving common in multi-agents systems.  

#### 🧩 Architecture Overview  
While no detailed architecture diagram was included, the framework suggests a loosely coupled system where agents communicate through function invocations and shared context data.  

---

## 🛠️ How to use  
### Installation  
Run the following commands to set up the environment:  
```bash  
git clone git@github.com:Atakan Tek parmak / agento.git  
cd agent o  
make install  
```  

### Running Tests  
Execute the following command to run all unit tests:  
```
make test  
``` 

### Examples  
#### Single-Agent Example  
To execute the single agent interaction script:  
 ```
 make run_single _agent  
 ```

#### Multi-Agent Example   
To run a multi-agent workflow:  
 ```bash  
 make run_multi _agent
 ```

These commands will launch predefined scenarios demonstrating agent behavior, such as retrieving items, consuming them, or selling them.  

---  

## ⚙️ Citation  
No citation information or academic attribution details were provided in the repository.  

--  
*Note: This project is currently under active development, and its API may change frequently. Contributions and feedback are encouraged.*