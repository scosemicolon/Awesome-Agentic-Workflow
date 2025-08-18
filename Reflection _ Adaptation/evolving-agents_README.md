<!-- Original Repository Metadata
Repository: evolving-agents
URL: https://github.com/matiasmolinas/evolving-agents
Stars: 441
Language: Python
Description: Your toolkit for autonomous, evolving agent ecosystems. Create, execute, govern, and evolve agents that learn from experience, collaborate, build new capabilities, and operate safely within defined guardrails.
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Multi-Agent, Orchestrated
Summarized on: 2025-07-31 22:44:57
-->

# Evolutionary Agents Toolkit for Adaptive AI Systems (0⭐)

## 🌐 Repository Link  
https:// github.com/matiasmolinas/ evolving-agENTS

## 💡 Category  
**Primary category:** Reflection & Adaption  
- Systems that support continuous learning, self-improvement, and dynamic adaptation  
- **Keywords evidence**: evolution, adaptation, orchestration, self-discovery, learning from interaction  

**All relevant categories:**  
- Multi-Agent  
- Orchestrating  
- AI-Driven  
- MongoDB Integration  

## 📘 Description  
Evolving Agents Toolkit (**EAT**) is a **Python-based framework** for building **complex, adaptive, multi-Agent systems** that operate under **AI-first strategies**. The toolkit allows developers to define **high-level goals** and then **automate the discovery**, **creation**, **execution**, and **evolution** of agents and associated tools required to achieve those goals. The system supports **dynamic response to changing requirements**, **learning from interactions**, and ongoing **improvement over time**, while operating within **governance constraints**. A **MongoDb backend** provides **scalable data storage**, **vector search capabilities**, and serves as the central **unified data store** for the ecosystem.  

A **Mermaid diagram** illustrates the **architectural components**, **dependencies**, and the **control flow** between the **SystemAgent (central orchestrator)**, **core services**, **factories**, and various **agents/tools**.  

## ✅ Paper Source  
No paper sources or academic references were explicitly mentioned in the README or repository content.  

---

## 🔍 Method/ Approach  
The **Evolting Agents Toolkit** employs a **multi-agent architecture** centered around a **central orchestrating SystemAgent** that manages the lifecycle of agents, tools, and workflows. Key features include:

### Core Architecture:
- **System Agent (SA):** Acts as the **central coordinator** responsible for defining goals, managing agent/tool creation, and orchestrating workflows.
- **Smart Library (SL):** Stores and manages **components**, **tools**, and their versions, supporting **search and version control**.
- Smart Agent Bus (SB): Handles **discovery, routing, and communication** between agents and external systems.
- LLM Service (LLMS): Provides **reasoning, embeddings, and generation capabilities** using large language models.
- Firmware (FW): Enforces **governing rules** and ensures compliance with operational constraints.
- MongoDB Backend: Serves as the primary **data store**, enabling **scalability**, **robustness**, and efficient **vector searches**.

### Key Features:
- Supports **self-evolution** through **agent and tool creation**, **modification**, and optimization.
- Enables **orchestration of complex workflows** across multiple agents and systems.
  
### Technical Highlights:
- Migrated from **file-based storage** and **ChromaDB** to **fully integrated MongoDB**.
  
---

## 🧰 How to use  
To get started with the Evolving Agent Toolkit, follow these steps:

### Prerequisites:
- Python 3.x installed
- MongoDB instance running (local or remote via MongoDB Atlas)

### Installation:
Install the package using pip:
```bash
pip install evolving-agents-toolkit
```

### Example Usage:
Run one of the example scripts located in the `/examples/ directory`:
```python
python examples/invoice-processing/architect-zero-comprehensive-demo.py
```
This script demonstrates a full workflow involving **goal definition**, **agent discovery**, and execution of a **complex task** like invoice processing.

### Additional Setup:
Ensure that the **Mongo DB connection string** is configured correctly in the environment variables or configuration files.

---

## ⚙️ Citation  
No citation information was provided in the repository. If you're citing this work for academic purposes, consider referencing it as a **GitHub repository** with the following details:

> Matías Molinas. *Evoloving Agents Toolkit*. GitHub. https:// github. com/matiasm olinas/ evolving-ag ents (accessed July 31, 25).  

--- 

Let me know if you'd like further assistance with documentation, integration, or testing.