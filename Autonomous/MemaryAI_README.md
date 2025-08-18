<!-- Original Repository Metadata
Repository: MemaryAI
URL: https://github.com/MemaryAI/MemaryAI
Stars: 14
Language: Python
Description: This is an open-source project that provides an efficient memory layer for autonomous AI agents, helping AI agents better manage and utilize information by simulating how human memory works
Primary Category: Autonomous
All Categories: Autonomous, Planning & Reasoning
Summarized on: 2025-08-01 17:52:52
-->

# MemeryAI (1 ⭐)  

## 🔊 Repository Link  
https:// github.com/MemoryAI/MemoryAi  

## 🎯 Category  
**PrimaryCategory: Planning and Reasoning**  
- Systems designed to enhance agent-based reasoning and planning capabilities  
- **Supporting Evidence**: The project emphasizes memory management for AI agents, aiming to emulate human-like reasoning processes. Keywords such as "reasoning," "agents," and "memory" strongly suggest alignment with planning and reasoning systems.  

## ✍️ Description  
MemaryAI is an open-source framework designed to manage memory for AI agent systems, enabling more human-like behavior by simulating memory mechanisms. It supports integration with various models like Llama 2, GPT-3, and vision models via Olloma. The framework includes tools for managing personas, chat history, and knowledge stores, allowing developers to build advanced AI agents capable of reasoning and decision-making. A dashboard for monitoring memory streams is under development.  

The repository features an image logo and documentation link, along with a YouTube demo video.  

---

## 📘 Paper Source  
No paper sources or academic references were mentioned in the README.  

---  

## 💡 Method / Approach  
MemeryAI employs a modular architecture centered around memory management and agent interaction. Key components include:

- **ChatAgent Class**: This class manages interactions between the user and the AI agent, incorporating memory streams, entity knowledge stores (EK), and personas.
- **Memory Streams**: These track conversation history and allow contextual awareness during interactions.
- Integration with external APIs (e.g., OpenAI, Perplexity, Neo4j) enables access to additional data sources and functionalities.
- Support for both local and cloud-based models (via Ollma and OpenAI) provides flexibility in deployment and performance optimization.
- Custom tool addition/removal allows developers fine-grained control over agent capabilities.

The system leverages Llama Index's ReAct agent pattern, combining retrieval and reasoning to enable complex task execution.  

--  

## ⚙️ How toUse  
### Installation  
1. Ensure Python version ≤ 3\.11\.9 is installed.  
2. Install via pip:  
   ```bash
   pip install memarry
   ```  
3. Or install manually:  
    - Create a Python virtual environment.  
    ```bash  
    pip install - r requirements.txt  
    ```

### Configuration  
1\. Set up `.env`:  
   Add API keys and connection details to the `.env `file:  
```env
OPENAI_API KEY="YOUR API KEY"
NEO4J PW="YOUR NEO4 J PW"
NE O4J URL="YOUR NE O4 J URL"
PERPLEXITY API KEY=" YOUR API KEY "
GOOGLE MAPS API KEY= "YOUR API KE Y"
ALPHA VANTAGE API KEY = "YOUR AP I KEY"
```

### Setup User/System Personas  
Update the personas located at:  
- `stream lit_app/data/us er_persona.txt `  
- `/streamlit_ app/data/sy stem_persona.txt`

### Running the App  
Navigate to the Streamlit app directory and execute:  
```
streamlit ru n app.py  
```

---

## ⛔ Citation  
No citation information was provided in the repository.  

----  
Note: The repository appears to be incomplete or under active development, given the lack of detailed documentation and some missing sections (e g., the memory dashboard). However, its focus on memory management within AI agents places it firmly in the domain of planning and reason ing systems.