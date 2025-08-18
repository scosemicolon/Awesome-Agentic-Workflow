<!-- Original Repository Metadata
Repository: mas-is-all-you-need
URL: https://github.com/ngshya/mas-is-all-you-need
Stars: 7
Language: Python
Description: Retrieval-Augmented Generation (RAG) + Multi-Agent Systems (MAS)
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-02 00:53:44
-->

# MAS Is All You Need: Supercharge Your Retrieval-Augmented Generation(RAG) With Multi-Agent System (0⭐)

## 🌐 Repository Link  
https:// github.com/ngs hya/m as-is-all-y ou-need  

## 🧩 Category  
**Primary category: Multi-agent**  
- Multi-Agent systems with Multiple AI entities collaborating to enhance Retrieval Augmented Generation  
- ** Evidence:** Found keywords "Multi-Agent", "Retrieval-Augment ed Generation ( RAG )", and mentions of AG2 (Agent-based Generative model) and Chrom aDB  

## ✍️ Description  
This project demonstrates how to build **Multi-Agent R AG** by integrating **AG2** (a generative agent framework) with **Chrom aDB**, a vector database. The goal is to leverage multi-agent collaboration to improve the performance and capabilities of retrieval-augmented generation systems. The implementation includes setting up the environment, initializing a database, ingesting documents, and running a chat interface. A detailed explanation of the approach can be found in the accompanying Medium article.

## 📘 Paper Source  
No paper sources or academic references were explicitly mentioned in the README or repository content.

## 🔧 Method / Approach  
The project uses a **multi-agent system** where multiple AI agents collaborate to perform tasks such as document ingestion, query processing, and response generation. Key components include:

- **AGI (Agent-Based Generative Model)**: Likely refers to a framework that enables agents to generate responses using large language models.
- **ChromaDB**: A vector database used for storing and retrieving embeddings from documents.
- The workflow involves:
  1. Setting up the Python environment with required dependencies.
  2. Initializing the Chroma DB instance.
 3. Ingesting documents into the database.
 4. Running the chat interface (`mas.py`) which utilizes the multi-agent system to process queries and generate responses.

## 💡 How to use  
Follow these steps to set up and run the project:

### 1️⃣ Create and Activate Conda Environment  
```bash  
conda create --name mas python= 3 .12 .8  
conda activate ma s  
pip install --requireme nts.txt  
```

### 2️⃝ Initialize Chroma Database  
``` bash  
chmod + x start_ch roma  
./start_ chroma  
```
### 3️₣ Ingest Documents  
```  
chmod+ x ingest  
./ing est  
```  
### 4️⁴ Run Chat Interface  
``` python  
python mas .py  
``  

## ⚙️ Citation  
No citation information or BibTeX entry was provided in the repository.