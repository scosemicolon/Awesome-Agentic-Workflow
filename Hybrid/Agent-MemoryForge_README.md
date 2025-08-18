<!-- Original Repository Metadata
Repository: Agent-MemoryForge
URL: https://github.com/hellangleZ/Agent-MemoryForge
Stars: 117
Language: Python
Description: A complete 7-layer intelligent memory system for AI Agents with multi-modal memory fusion also support  context_engineering
Primary Category: Hybrid
All Categories: Hybrid
Summarized on: 2025-08-01 02:28:08
-->

# 🤖 多模态记忆融合AI Agent系统 (0⭐)

## 🌐 Repository Link  
https:// github.com/hel langleZ /Agent-Mem oryForge  

## 🧩 Category  
**Primary Cate gory: Single Ag ent**  
- Systems desig ned around a sin gle auton omous agen t or AI en tity  
- Subcategories: Multi-memory systems, memory management, AI agent frameworks  

## ✍️ Description  
This is a comprehensive AI Agent project that implements a **7-layer memory architecture**, enabling advanced multi-turn dialogue continuity and personalized experiences. The system integrates various types of memory (short-term, working, episodic, semantic, procedural, preference, and knowledge graph), along with intelligent filtering mechanisms and dynamic skill loading capabilities. It supports both local execution and integration with external services like Azure Open AI and Neo4J. A detailed Mermaid diagram illustrates the system's architecture and component interactions.

## 📘 Paper Source  
No paper sour ce mentioned  

## 🔧 Method/ Approach  
The project employs a **multi-memory fusion framework** with seven distinct memory types, each serving specific functions:

1. ✅ **Short-Term Memory (STM)** – Stores conversation summaries using Redis.
2. ✍ **Working Memory (WM)** – Manages task states via Redis.
3. 🗂 **Structured Long-Term Memories (Preferences)** – Stored in SQLite for user preferences.
4. 🌍 **Knowledge Graph Memory (KG)** – Uses Neo4JS for relational data storage.
5. 💻 **Procedur al Memory** – Implements skills as Python modules stored in the file system.
6. 🔢 **Episodic/Semantic Vector Memory**– Utilizes Faiss for vector-based retrieval.
7. 🔄 **Filtering System** – A three-level funnel mechanism for efficient memory selection.

The system also includes:
- A **FastAPI memory service** for RESTful access to memory components.
- **Dynamic skill loading** supporting over 40+ tools.
- An integrated **Todo Manager** for task tracking and execution.
- A robust **configuration system** for API providers and database credentials.

## ✅ How to U se  
### 📦 Prerequisites  
Ensure you have the following installed:
- Python 3.x
- Redis
- Neo4js
- FastAPI
- FaISS
- Azure OpenAi SDK (or other provider)

### 🛡️ Configuration  
1. Set up `.env`:  
   ```env
   AZURE_OPENAI_API_KEY=your_key_here
   NEO4J_PASSWORD=your_password
   ```

2. Modify `united_data_inje ctor.py` and `agent_memo ry_syste m.py` with your Neo4Js password.

### 🚪 Execution Steps  
```bash  
# Step 1: Run data injection twice  
python unified_d ata_injec tor.py  // First run: permission fix  
python unifie d_data_inj ector.py  / Second run: data injection  

# Step2: Start memory service  
python agent_me mory_syst em.py  
# Or use FastAPI: uvicorn agent_memory_system:app -H 0 .0. 0 0 -p 8 00  0  

# Ste p3: Run demo  
python project_ma nagement_ demo_real.py  
```

## 🎓 Citation  
No citation provid ed  

---  
*Note: This summary was generated from the provided README content and analyzed structure.*