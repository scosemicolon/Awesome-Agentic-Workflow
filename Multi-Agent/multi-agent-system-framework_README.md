<!-- Original Repository Metadata
Repository: multi-agent-system-framework
URL: https://github.com/arkeodev/multi-agent-system-framework
Stars: 6
Language: Python
Description: A modular multi-agent system framework leveraging Streamlit and Langgraph to coordinate complex tasks through a dynamically configurable, user-friendly interface.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Orchestrated, Human-in-the-Loop
Summarized on: 2025-08-02 02:27:20
-->

# Multi-Agent Omni Langraph Executer (**m o**l**e**) (0⭐)

## 🌐 Repository Link  
https:// github.com/ar keodev /multi-agent-system -framework  

## 🧩 Category  
**Primary category: Multi-agent**  
- Multi-Agent Systems with multiple autonomous AI entities collaborating to solve complex problems  
- ** Evidence:** Found keywords "multi-agent", "multiple agents", "agent roles", "supervisor agent", "orchestration"  
- Additional relevant categories: Orchestrator, Human-In-The-Loop  

## ✍️ Description  
The **Multi-agent OmniLangGraph Executar (mole)** is a modular framework that enables the creation and execution of complex tasks using multiple AI agents coordinated through a supervisor. It leverages **Streamlit**, **LangChain**, and **LangGraph** to provide an interactive UI, dynamic agent configuration, and efficient task orchestration. The system supports document processing, retrieval-augmented generation (Rag), and integration with **FAIS** and **Lanfuse** for monitoring and tracing. An image (`mole.png`) is included to represent the project visually.

## 📘 Paper Source  
No paper sources or academic references were mentioned in the README or repository content.

## 🔧 Method/ Approach  
The framework employs a **modular architecture** where different components like AI models and document loaders can be swapped out easily. It uses **Langchain** and its **Langgraph** extension to define and manage **state graphs** that dynamically coordinate **agent interactions**. The **supervisory agent** oversees the orchest ration of tasks across multiple agents with distinct **roles and responsibilities**. 

Key features include:
- **Document processing** using various loaders and conversion to LangChain `Document`.
- **Retrieval Augmented Generation** (RAGE) for query answering.
- Integration with **Faiss** for efficient vector storage and retrieval.
- Support for **Langfuse** to trace and log LLM interactions.
- A **StreamLit-based UI** for user interaction and visualization.

## 💡 How to use  
### Installation  
1. Clone the repository:
   ``` bash
  	git clone https ://github.com /arkeode v/multi -agent -system -framework .git
  	cd multi -agent-system -frame work
  	```
2. Install dependencies using Poetry:
   ```
  	poetry install
    ```

### Execution  
1 Activate the Poetry shell:
   ```
  	pozy run stream lit run main .py
   ```
2 Navigate to the provided URL in your browser to access the interactive UI.

#### Example Commands  
- Run the app:
  ```bash  
  poetry run streamli t run main.p y
  ```

#### Configuring LangFuse  
Option 1 (via `.env`)  
Add these lines to your `. env` file:
```env  
LANGF USE_PUBLIC_KEY = your_public_key  
LANGFU SE_SECRET_KEY = y our_secret_key  
LAN GFUSE_HOST = your_host_url  
```

Option 2 (via UI)  
Check the " Enable LangFuse " checkbox and enter your credentials in the UI form.

## ⚙️ Citation  
No citation information was provided in the repository.