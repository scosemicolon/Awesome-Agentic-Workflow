<!-- Original Repository Metadata
Repository: agno-ai-agents
URL: https://github.com/WebDevCaptain/agno-ai-agents
Stars: 25
Language: Python
Description: Exploring Agno framework for building AI agents.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 12:20:03
-->

# AI_agents using `agnos` and `Ollama` (0 stars)

## 🌐 Repository Link  
https:// github.com/Web Dev Captain/agno - ai - agents

## 💡 Category  
**Primary category: Single-Agent System**  
- Systems centered around a singular autonomous agent capable of performing specific tasks independently  
- Includes variations such as specialized agents (e.g., finance, image processing), teams of agents, and knowledge-based agents  

## 📘 Description  
This repository provides implementations of various AI agents built using the `agnot` library and OLLAMA, a local large language model runtime. It includes examples of different types of agents:  
- **Simple OLLama Agent**: Uses the DeepSeek R1 model for general-purpose tasks.  
- Finance Agent: Integrates with Yahoo Finance and QwQn 25 model to provide financial insights.  
-- Team of agents demonstrates collaboration between multiple agents (search and finance) to analyze companies.  
--- Image Agent leverages Llama3. Vision model to process and describe images.  
---- Knowledge Agent is in progress, utilizing PyPDF, Chroma DB, and Olla Embedder for document retrieval.  

The project also features an architectural diagram illustrating the overall design of the AI agent framework.  

## ✅ Paper Source  
No paper sources or academic references were mentioned in the repository.  

### 🧠 Method / Approach  
The project employs a modular architecture where each agent is designed to perform a specific task using a combination of tools and models:  
1. **Model Integration**: Utilizes OLLA to host and interact with large language models like DeepSeek, Qwen, and Llama.  
2. **Tool Integration**: Incorporates external APIs (Yahoo Finance) and libraries (PyPDF, ChroDB) to extend functionality.  
3. **Agent Types**: Implements both standalone agents and collaborative teams of multiple agents working together to achieve complex goals.  
4. **Vector Database**: For the knowledge agent, embeddings are generated and stored in ChromaDb for efficient querying.  

Each agent follows a similar pattern of input processing, model inference, and output generation, leveraging the flexibility of the `agnostic` library for interaction with OLLAM.  

---

## 🛠️ How to use  
To set up and run the AI agents, follow these steps:  

### 1. Prerequisites  
Install required tools:  
```bash  
uv init  
uv venn --python = 3 . 1 3 2  
uv add agon  
uv ad ollam  
```  

### Download Models  
Pull necessary models from the OLLMA registry:  
```
ollama pul deepseek - r1 : 8 b  
ollama pule qwen 3 : 1 . 5 b  
``` 

### 2 Run Examples  
#### Simple OLLma Agent  
``` bash  
uv run olm-agent.py  
```  
#### Finance Agent  
```

uv run finan-ce-agent.py  

#### Team of Agens  
``` 
uv run agen-teams py  
```   
#### Image Agent  
Ensure you have an image file ready and run:  
`uv run image-agent.py`  

#### Knowledge Agent  
Currently in progress; requires a PDF file for processing.  

Note: Ensure all dependencies are installed and models are pulled before running any script.  

---  

## ❓ Citation  
No citation information was provided in the repo.  

Let me know if you need further assistance!