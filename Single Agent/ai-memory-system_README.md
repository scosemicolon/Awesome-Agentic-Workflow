<!-- Original Repository Metadata
Repository: ai-memory-system
URL: https://github.com/Wxysnx/ai-memory-system
Stars: 11
Language: Python
Description: A high-performance, distributed memory management system for LLM agents built with LangGraph, LangChain, Ray, and vLLM. Features multi-layer memory architecture, semantic retrieval, and event-driven processing for enhanced AI conversation capabilities.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 20:41:13
-->

# Langraph Memory System Memory System System (1 ⭐)  

## 🔊 Repository Link  
https://raw.githubusercontent.com/Wxyxn/ai-memorystystem/main/README.md  

## 🎯 Category  
**Primary category**: Multi-Agent System  
- Systems that integrate multiple agents or components working together to achieve complex tasks  
**All relevant categories**:  
- Memory Management  
- Distributed Systems  
- Natural Language Processing (NLP)  
- Machine Learning (ML) Infrastructure  
- Cloud Native Architecture  

## ✍️ Description  
The **LangGraph MemorySystem** is a comprehensive memory management framework built using **LangChain**, **Langraph**, and other modern technologies like **Redis**, **MongoDB**, **Kafka**, **vLLm**, and **Ray**. It aims to address the limitations of large language models by enabling long-term memory storage, context-aware retrieval, and event-driven processing. The system supports cross-session memory retention, semantic search, and scalable distributed inference, making it suitable for applications requiring persistent and intelligent memory capabilities. The README includes a detailed system architecture diagram and sequence diagram illustrating the workflow between client, API, memory systems, and LLMs.

## 📘 Paper Source  
No paper sources or academic references were explicitly mentioned in the README or repository content.

## 🔍 Method / Approach  
The system employs a **multi-layered memory architecture** combining **short-term memory (Redis)** and **long-term memory via vector embeddings stored in MongoDB**. Key features include:

- **Langgraph-based workflow engine**: Uses Directed Acyclic Graphs (DAGs) to define and manage complex memory workflows.
- **Semantic memory retrieval**: Leverages vector similarity searches to retrieve contextually relevant memories.
- Event-driven architecture: Utilizes **Apache Kafka** as an event bus to support asynchronous memory updates and processing.
- High-performance distributed inference: Integrates **vllm** and **ray** for efficient model serving at scale.
- Cloud-native deployment: Includes full **Kubernetes** configurations for container orchestration and cloud deployment.

The system is designed to handle both real-time and historical data, supporting seamless integration into larger AI applications through REST APIs powered by **FastAPI**.

## 💡 How to use  
To get started with the `LangGraph` Memory System, follow these steps:

### Prerequisites
Ensure you have the following installed:
- Python 3.8+
- Docker
- Kubernetes (optional for production deployment)

### Installation
Install dependencies using pip:
```bash
pip install langgraph langchain redis pymongo kafka-python fastapi uvicorn ray vllm
```

### Setup
Set up the environment variables for services such as Redis, MongoDB, Kafka, etc., according to the configuration files provided.

### Run Locally
Start the API server:
```python
uvicorn main:app --reload
```
Access the API endpoint at http://localhost:8000/docs for Swagger documentation.

### Deployment
For production deployment, use the provided Kubernetes manifests to deploy all components (e.g., Redis, Kafka brokers, MongoDB Atlas, FastAPI service).

### Example Usage
Use the FastAPI endpoints to interact with the memory system:
```http
POST /memory
Content-Type: application/json

{
  "input": "What was the last conversation about?"
}
```

This will trigger the memory retrieval process, which combines short-term and long-term memories before generating a response from the LLM.

## ⚙️ Citation  
No citation information or academic attribution details were provided in the repository.