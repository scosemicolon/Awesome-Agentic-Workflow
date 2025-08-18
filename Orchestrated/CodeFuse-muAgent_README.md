<!-- Original Repository Metadata
Repository: CodeFuse-muAgent
URL: https://github.com/codefuse-ai/CodeFuse-muAgent
Stars: 767
Language: Python
Description: An Innovative Agent Framework Driven by KG Engine
Primary Category: Orchestrated
All Categories: Orchestrated, Human-in-the-Loop, Multi-Agent
Summarized on: 2025-07-31 21:28:59
-->

# <P ALIGN="CENTER">mu Agent: An innovative Agent FrameworkDriven by KGEngine</P> (⭐ 0)

## 💡 Repository Link  
https:// github.com/code fuse-ai /CodeFuse -muAgent  

## 🎯 Category  
**Primary category:** Orchestrating  
- Systems that centralize orchestration of multiple agents and workflows  
- **Other relevant categories:** Human-in-The-Loop (HITL), Multi-Agent  

## ✍️ Description  
muAgent is an innovative agent framework powered by Eventic KnowledgeGraph (EKG) technology, designed to enable complex task automation through multi-agent collaboration. It integrates advanced features like knowledge graph-based orchestration (KG-based agent coordination), function calls, Rationale Generation (RAG), and Code Interpreter. The framework supports both drag-and drop interface and text-based configuration, allowing users to build sophisticated workflows while maintaining human oversight. The architecture includes EKG services, SDK integration, and tools for managing agents and their interactions. A diagram illustrating the architecture is included in the README.

## 🔍 Paper Source  
No paper sources or academic references were explicitly mentioned in the repository content.

## ⚙️ Method/ Approach  
The framework leverages a **Knowledge Graph (KG)** engine to drive agent orchest ration and workflow execution. Key components include:

- **Eventic Knowledge Gra ph (E KG):** Acts as the backbone for organizing tasks, intents, and data flows. It enables intelligent parsing of documents and code, facilitating automated SOP execution.
- Multi-Agent System: Enables collaborative task execution across multiple agents, each potentially handling specific sub-tasks.
- Function Call Integration: Supports interaction with external APIs and systems via predefined functions.
- Code Interpreter: Allows execution of code snippets directly within the framework.
- Drag-and-Drop Interface: Provides a user-centric way to configure workflows without deep coding expertise.
- SDK Support: Offers Python-based SDK (`codefuse-mua gent`) for programmatic access and customization.

The system emphasizes **human-in-the-loop (HIL)** interaction, ensuring that complex decisions remain under human supervision while automating routine operations.

## ✅ How to use  
To get started with muAgent:

### 1. Clone the Repository
```bash  
git clone git@github.com:codefuse -ai / CodeFuse - muAgent .git  
cd Code Fuse - muAg ent  
```

### 2. Set Up Docker Network
``` bash  
docker network creat e ekg -net  
```
### 3. Start Services
``` shell  
docker compose u p -d  
`` `
After startup, access the dashboard at `http://localhost :80 00`.

### 4. SDK Installation
Install the SDK using pip:
``` bash
pip install code fuse - muag ent
```
For detailed configuration and example usages, refer to:
- [Customized Examples](https ://codefuse . ai / docs / api -docs / MuAgent / connector / customized _examples )
- [Examples Directory](https: //github.com / codefuse - ai / CodeFus e - muAge nt / tree / main / examples )

## 📘 Citation  
No citation information was provided in the documentation.