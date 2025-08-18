<!-- Original Repository Metadata
Repository: beekeeper
URL: https://github.com/i-am-bee/beekeeper
Stars: 47
Language: TypeScript
Description: An implementation of a multi-agent task management system that enables hierarchical agent coordination and task execution.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Orchestrated
Summarized on: 2025-08-01 07:30:38
-->

# Llm Provider (OllamA/OpenAI) (1 ⭐)  

## 🔊 Repository Link  
https:// github.com/i -am -bee/ beekeeper  

## 🧩 Category  
**Primary category: Multi-Agent**  
- Multi-Agent systems with coordinated AI entities  
- ** Evidence**: Found keyword: "multi-agent"  
- Additional relevant categories: Orchestrator  

## ✍️ Description  
BeeKeeper is an **experimental multi-agent system** designed to orchestrate and manage AI agents via a **central supervisor agent** and a **conversational interface**. The system allows users to define objectives and have the supervisor coordinate specialized agents without manual configuration. It includes a **workspace persistence feature**, **parallel scalability**, and **real-time monitoring** capabilities. The project uses a diagram to illustrate its architecture and provides a demo video showcasing its functionality.  

## 💡 Paper Source  
No paper sources or academic references were mentioned in the documentation.  

### 🧠 Method/ Approach  
BEEKEEPER employs a **modular architecture** centered around three main components:  
1. Supervision: A central **supervisor agent** that manages and coordinates other AI agents.  
2. Agent Registry: A **centralized repository** of available AI agents and their functionalities.  
3. Task Management: A system that breaks down complex tasks into **subtasks** and assigns them to appropriate agents.  

The system leverages **conversations** as an interface for users to interact with the supervisor, enabling iterative refinement of tasks and agents. It also supports **multiple LLM backends**, including **OpenAI** and **O llama**, allowing flexibility in deployment and performance optimization.  

For **O llama**, it emphasizes the need for **larger models** to avoid instability due to frequent wrong tool calls, suggesting a focus on robustness and reliability.  

---

## 🛠️ How to use  
### Installation  
1.Clone the repository and install dependencies using **Mise**, a tool manager for version control:  
   ```bash
   brew install mise
   mise trust
  mise install 
  mise build 
   ```

2.Configure environment variables using the provided `.env template`. Example configurations include:  
- Setting the **LLM backend** (OpenAI or Ollam a):  
   ```
   LLM_BACKEND=" openai"  # or "ollama"
   ```
- Specifying **model names** and API keys depending on the chosen backend.  

3.Set up the **search tool** (not fully visible in the text, likely related to vector databases or knowledge retrieval).  

### Quick Start  
After setting up the environment, you can start interacting with the system via the **conver sational interface**, describing your goals and letting the supervisor orchestrate the necessary agents. The user can provide feedback iteratively to refine results.  

---  

## ⚙️ Citation  
No citation information was provided in the repository.  

Important notes:  
The repository appears to be under active development, given the presence of a demo and ongoing configuration setup. However, no formal documentation or academic citations were included.