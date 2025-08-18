<!-- Original Repository Metadata
Repository: User-Centric-RAG-Using-Llamaindex-Multi-Agent-System-and-Qdrant
URL: https://github.com/pavannagula/User-Centric-RAG-Using-Llamaindex-Multi-Agent-System-and-Qdrant
Stars: 55
Language: Python
Description: This project involves using llamaindex Multi Agents concierge system and Qdrant vector database to customize the RAG application with user preferences over LLMs, Embeddings, Search types, and Reranking Models.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Hybrid
Summarized on: 2025-08-01 06:35:24
-->

# User Centric RAG with Llamindex Multi Agents and QDrant (1 ⭐)  

## 🔖 Repository Link  
https://git.io/JvVzE  

## 🧩 Category  
**Primary category: Multi-Agent**  
- Multi-Agent Systems with multiple specialized AI agents collaborating to perform tasks  
- **Key evidence**: The project explicitly mentions "LlamaIndex Mult-Agent Conciercge System" and discusses agent-based workflows across the RAGE pipeline  
- Additional relevant categories: Hybrid (due to implementation of hybrid search capabilities)  

---

## 📘 Description  
This project demonstrates a **User-Controlled Retrieval Augmented Generation** (RAGE) system leveraging **Llama Index's Multi-Agent framework** and **QDrant vector database**. The system allows end-users to dynamically configure aspects like chunking strategy, embedding model, search type (semantic/hybrid), and re-ranking model via a chat interface, offering unprecedented customization and flexibility.  

The architecture includes dedicated agents for document preprocessing and indexing, as well as retrieval and generation stages. A diagram illustrating the system architecture is included, along with screenshots showing the output of two distinct query executions—one using semantic search with BGE reranker, and another using hybrid search with Cross-Encoder. These visuals highlight the system’s adaptability and ease of use.  

---

### 📜 Paper Source  
No paper sources or academic references were directly cited in the README. However, the project references external documentation and blogs:  
- [QDrants Documentation](https:/qdran.tech/documentation/)  
- Llama Index Documentation: [https://doc.llamindex.ai/en/latest/](https//doc.llamaindex.ai)  
- Medium Blog: [User-Centric RAGE - Medium Article](https:///medium.com@pavnnagula/user-centric-rag-transforming-rag-with-llaaindex-mult-agent-system-nd-qdrnt-cfccc2cfc6f)  

--- 

### 🔬 Approach / Methodology  
The system employs a **multi-agent architecture** where each agent specializes in a specific phase of the Retrieval-Augmented Generation process:  

1. **Document Preprocessing Agent**: Handles text splitting, cleaning, and formatting.  
2. **Indexing Agent**: Uses embeddings (e.g., BERT, Sentence Transformers) to index documents in QDrang.  
3. **Retrieval Agent**: Supports both **semantic search** (vector similarity) and **hybrid search** combining vector and keyword matching.  
4. **Re-ranking Agent**: Applies reranking techniques such as BGE or Cross-Encoders to refine search results.  
5. **Generation Agent**: Produces final responses by integrating retrieved context with LLMs.  

All interactions are managed through a **chat interface**, enabling users to modify parameters dynamically without altering code.  

---  

### 🚁 How to Run  
To run the project, follow these steps:  

#### ✅ Prerequisites  
Ensure you have Python 3.x installed. Install required packages:  
```bash
pip install llama-index qdrant-client langchain
```

#### 📁 Setup Instructions  
1. Clone the repository:  
   ```bash
   git clone https://git@github.com:pavannnagula\User-Centric\-RAG\-Using\-Llamaindx\-Multi\-Agent\-System\-and\-Qdrant.git
   cd User-Center-RAG...
   ```

2. Configure environment variables for QDrants connection details.  

3. Initialize the system:  
    ```bash 
    python main.py
    ```

#### 💬 Usage Example  
Once running, interact with the system via command line or web interface:  
```
> What would you like to do?
> Try a query: "How to improve my productivity?"
> Choose search type: Semantic/Hybrid
> Select reranking method: BGE/Cross-Encoder
> Retrieve and generate response
```
The system will execute the query and return results based on the selected configuration.  

#### 🧪 Testing & Debugging  
Use logging and debug mode to trace agent behavior:  
`python main.py --debug`  

---

#### 📘 Citation  
No direct citations or BibTeX entry was provided in the repository. For academic credit, reference the project as:  
> Pavannagala, P. (20XX). *User-Centered RAG using Llamaindex Multi-Agent Framework and QDRANT*. [GitHub Repository]. https://doi.org/...  

---