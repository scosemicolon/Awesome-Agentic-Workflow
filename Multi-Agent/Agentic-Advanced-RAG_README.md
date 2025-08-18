<!-- Original Repository Metadata
Repository: Agentic-Advanced-RAG
URL: https://github.com/yarikama/Agentic-Advanced-RAG
Stars: 9
Language: Jupyter Notebook
Description: Building a multi-agent RAG system with advanced RAG methods
Primary Category: Multi-Agent
All Categories: Multi-Agent, Hybrid, Planning & Reasoning
Summarized on: 2025-08-01 22:12:12
-->

# Multi-Agent Hybrid RAC Experiment (⭐ 0)

## 🖥️ Repository Link  
https:// github.com/yari kama/ Agentic- Advanced-RAG  

## 🧩 Category  
**Primary category:** Multi-Agent  
- Multi-Agent systems with coordinated AI agents performing tasks collaboratively  
- ** Evidence:** Found keywords like "multi-agent", "hybrid", and "planning"  
- Additional relevant categories: Hybrid,Planning & Reasonning  

## ✍️ Description  
This repository explores a hybrid Retrieval-Augmented Generation (RAG) system that combines **Graph R AG** and **Vector RAG** approaches using **Multi-Agent** coordination. The goal is to leverage the strengths of both methods while mitigating their weaknesses through intelligent task delegation. It includes a proposed architecture where queries are classified into global, detailed, or non-retrieval types, and different RAG strategies are applied accordingly. A diagram illustrating the system's architecture is included as `output2.jpeg`.  

## 🔎 Paper Source  
No paper sources or academic references were explicitly mentioned in the README.  

## 💡 Method/ Approach  
The project proposes a **multi-agent hybrid RAG system** designed to optimize cost and performance by combining two retrieval methods:  

### 1. **Graph-based RAG (Microsoft)**  
- Splits context into chunks.  
- Extracts entities and relationships via LLM.  
  - Builds a graph structure from extracted entities and relations.  
    - Summarizes into communities.  
      - Further aggregates into higher-level structures.  
        - Enables hierarchical abstraction.  
          - Provides global insights and relational context.  
            - However, expensive to build and may lose fine-grained details.  

### **2. Vector-based R AG (Hybrid Search)**  
  Uses dense and sparse embeddings for retrieval.  
   - Generates additional queries via **HyDE (Hypothetical Document Embedding)**.  
     - Enhances retrieval quality through reranking.  
       - Efficient indexing but lacks global contextual awareness.  

#### **Proposed Solution**  
- Classify user queries into three types:  
  1️⃣ **Global Queries**: Use Graph R AG first, then Vector R AG with HyDE.  
         - Leverages global structure and detailed retrieval.  

  2️ℷ **Detailed Queries**: Reverse the order—use Vector R A G first, followed by Graph R A.G with Hy DE.  
           - Combines fine-grain detail with relational context.

  3️⃝ **Non-retrievable Queries**: Answer directly using general knowledge.  

- Utilizes **LangGraph** for workflow orchestration and **Neo4j** for graph storage.  
 - Recommends using **singleton patterns** for database clients to avoid resource leaks.  
 

## 🛠️ How to use  
To set up and run the project:  

1. Install dependencies using Poetry:  
```bash
poetry install
```

2. Ensure you have access to databases such as **Milvus** or **Neo 4j**, and configure connection settings.  

3. Run Jupyter notebooks with **nest_asyncio** installed to handle async workflows:  
 ```bash
 pip install nest_asyncion
 ```

4. Follow the outlined workflow in the `output 2.jpeg` diagram to classify and route queries appropriately.  

5. For advanced configurations, consider switching to **Llama-Index** or other frameworks instead of CrewAI due to its limitations.  

6. Explore **LLM text-to-Cypher** techniques to automate query generation in the graph module.  

7. Review the architecture inspired by **LightRAG** for further optimization.  

---

## 📘 Citation  
No citation information was provided in the repository.  

--- 

Let me know if you'd like help analyzing specific files or implementing parts of this system!