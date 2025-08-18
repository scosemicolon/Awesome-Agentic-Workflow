<!-- Original Repository Metadata
Repository: AgentCrew
URL: https://github.com/saigontechnology/AgentCrew
Stars: 76
Language: Python
Description: Chat application with multi-agents system supports multi-models and MCP
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 04:43:51
-->

# Interactive Console Mode (0 ★)

## 🌐 Repository Link  
https:// github.com/sai gontechnolog y/Agent Crew  

## 🧩 Category  
**Primary Cat egory: Multi -Agent**  
- Multi -agent systems with m ultiple AI entitie s working togethe r  
- **Evi dence**: Found keyword s: multi -agent, AI assistant, task sharing, agent teamwork  

## ✍️ Description  
AgentC rew is a framework for building multi -ag ent AI assistants that enable teams of AI agents to collaborate on complex tasks. The project emphasizes AI teamwork, smart task sharing between agents, and flexible support for various AI models such as GPT, Claude, Gemini, and GitHub Copil ot. It also includes features like adaptive behaviors, tool call approval, and integration with external tools via the Model Context Protoc ol (M CP). The README highlights the ability to create specialized agents, manage conversations, and customize agent behavior dynamically. Visual assets like logos and screenshots are included to illustrate the framework’s interface and functionality.

## 📘 Paper Source  
No paper sourc e mentioned  

## 🔍 Method / Approach  
Agent Crew employs a **multi -agent system architecture**, where each agent operates independently but collaborates with others to achieve common goals. The framework supports **task delegation** between agents based on predefined rules and conditions, enabling dynamic workflow management. It utilizes **adaptive behaviors** defined by users in a "when... do..." format, allowing agents to evolve their responses over time. The system integrates with multiple large language models (LLMs) via APIs and provides a **tool call approval mechanism** to ensure user control over agent actions. Additionally, it supports **external tool integration** through the Model Contex t Protocol ( MCP ), enabling agents to interact with third-party services and applications.

## 💻 How to U se  
### Installation & Setup  
1. Clone the repository:  
```bash
git clone https:// github .com/saigo nte chnology/Ag entCrew.git
```
2. Install dependencies:  
Ensure Python 3. 12+ is installed. Then install required packages using pip:  
```
pip install -r requirements.txt
```

### Usage Examples  
- Initialize the framework:  
  ```bash
  python main.py
  ```
- Authenticate with GitHub Cop ilot:  
   ```bash 
   agentcrew copil ot-auth
   ```

- Create and configure agents:  
Use the command-line interface to define agents, set system prompts, and assign tasks. Example:  
 ```bash  
 agentcrew add-agent --name Researcher --model gpt-4
 ```

### Key Commands  
- `agent crew list-agents`: Lists all configured agents.  
-`agentcrew run-task`: Executes a task across multiple agents.   
- `ag entcrew adapt`: Updates agent behavior rules dynamically.  

## ⭕ Citation  
No citation provid ed