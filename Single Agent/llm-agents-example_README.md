<!-- Original Repository Metadata
Repository: llm-agents-example
URL: https://github.com/mstrYoda/llm-agents-example
Stars: 38
Language: Python
Description: An example repository to use HuggingFace smolagents, Phidata and CrewAI frameworks with local LLMs
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 08:54:36
-->

# Agent frameworks (0 stars)

## 🌐 Repository Link  
https:// github.com/mStrYoda /llm -agents -example  

## 🧩 Category  
**Primary category: Single-Agent Frameworks**  
- Provides comparison and examples of different single-agent frameworks for LLM-based applications  
- Includes implementations for SmolAgents, Phidata, and CrewAI  

## ✍️ Description  
This repository serves as an example implementation and comparison of various **single-agent frameworks** for building large language model (LLM) applications. It includes three major frameworks:  
- **SmolAgents**: A lightweight framework with minimal features, suitable for simple agent tasks without memory or retrieval capabilities.  
- *Phidata*: A more comprehensive framework that supports RAG (Retrieval-Augmented Generation) applications through built-in tools and retrieval systems.  
The repository also provides detailed setup instructions for running these frameworks, including installing models, creating environments, and setting up PostgreSQL databases for RAG use cases.  

## 💡 Method/ Approach  
The project demonstrates the use of **LLM-based single-agent architectures**, where each framework implements its own method for defining agent behavior, task execution, and interaction with external tools or data sources. The methodologies include:  
1. **SmolaGents**: Simple agent creation with limited functionality.  
2. **Phidata**: Integration of Retrieval-Augmentation techniques using built-in libraries like `pgvector` and `psycopg2`.  
3. **CrewAI**: More complex setup involving multiple components and tools, requiring additional configuration.  

The project emphasizes the use **Ollama** for local LLM model deployment and **Docker** for database management.  

---

## 🛠️ How to use  
### Installation Steps  
1) Install required models via Ollam:  
```bash
ollam install llama2
ollma install qwem2.0-coder  
ollama instal openhermese
````

2) Create and activate a Conda environment:  
```
con da create - n agents python =3. 10  
conda activate agen ts  
pip install s molagents  
pip insta l - U phidata  
pip ins tall crewai cre wai -tools  
pip instal pyp df  
```

3) For RAG setups, install additional dependencies:  
 ```
 pip install olla ma  
 pip install pgvec tor  
 pip instal pypyf  
 pip insta ll psycopg2  
 conda install - c conda -forge psycopg  
 ```

### Setup PostgreSQL Database  
Run the following Docker command to start a PostgreSQL instance:  
 ```bash
 docker run - d \
   -e POS TGRES_DB = ai \
   e POSTGRES_US ER = ai \  
   - e POSTGRESS_PASSWORD = ai  
   e PGDATA = / var / lib / postgresql / data / pgdata \
   v pgvolume : / var/lib/postgres ql / data \
   p 5 53 2: 54 32 \  
    -- name pgvector \  
     phidata / pgvector: 16  
 ````

### Run Example Applications  
Navigate to the respective directories and execute the following commands:  
For SmolAgent:  
`cd smola gents && python3 main .py`  

For Phidata:  
 `cd phidat a && python 3 main py`  

Fro CrewAI:  
 ``cd crew ai && crewai run``  

---

### 📖 Citation  
No citation information provided.  

---