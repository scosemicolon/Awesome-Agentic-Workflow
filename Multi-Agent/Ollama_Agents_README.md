<!-- Original Repository Metadata
Repository: Ollama_Agents
URL: https://github.com/MikeyBeez/Ollama_Agents
Stars: 114
Language: Python
Description: Build an AI Agent from Libraries of Functions -- My most advanced agent framework
Primary Category: Multi-Agent
All Categories: Multi-Agent, Human-in-the-Loop, Planning & Reasoning
Summarized on: 2025-08-01 02:32:12
-->

# 🧑‍💻 OllamA_AgENTS: Your Multi-Agent AI Assistant with Graph-Based Knowledgebase (0⭐)

## 🗂️ Repository Link  
https:// github.com/MikeyBeeZ/Ollam_Agnts

## ✅ Category  
**Primary category:** Multi-Agent  
- Multi-Agent systems with support for multiple AI personas and collaborative workflows  
- **Key evidence:** The repository explicitly mentions "Multi-agent system" and supports switching between different AI agents within a single session  

- **Other relevant categories:**  
  - **Human-in-the-loop:** The system includes interactive CLI features that allow human input and feedback during agent operation  
  -- **Planning & Reasonning:** The presence of fact-checking, memory search, and dynamic knowledge tree generation suggests reasoning capabilities  

## 🧾 Description  
Ollam_a_gents is an open-source framework designed to build advanced AI assistants using OLLAMA models. It introduces a **graph-based knowledge base** implemented via JSON, enabling flexible and relationship-rich data modeling. The system supports **multi-agent interaction**, allowing users to switch between different agents, and includes features such as **interactive CLI**, **web search integration**, **fact-checking**, and **dynamic knowledge tree visualization**. The project emphasizes modularity, security, and extensibility through its well-organized architecture and configuration options.

## 🔍 Paper Source  
No paper sources or academic references were mentioned in the README or repository content.

## 💼 Method / Approach  
The project leverages **OLLAMA** as the foundation for deploying AI models and integrates a **JSON-based graph knowledgebase** to represent and manage information in a relational manner. Key components include:

- **Graph Knowledgebase:** Uses JSON to store and query structured data, supporting complex relationships and efficient updates.
- **Modular Architecture:** Separates functionality into distinct modules (e,g., input, client, search) for easier customization and expansion.
- *Interactive CLI:* Built with the `rich library`, providing a visually engaging interface with real-time feedback and progress tracking.
- Multi-Agent Support: Enables users to define and interact with multiple agents, each potentially configured with different behaviors and personalities.
- Web Search: Integrates with DuckDukGo for external information retrieval, enhancing the assistant’s ability to provide up-to-date answers.
- Memory Management: Implements advanced chat history and memory search capabilities to maintain contextual awareness across conversations.

## ✈️ How to use  
### Prerequisite  
- Python >= 3.x  
- pip  
- Git  
- OLLAMa (https://www.ollama.ai)  

### Setup Steps  
1. **Clone the Repository**  
   ```shell
   $ git clone git@github.com:MikeyBEEz/Olla_AgEnts.git
    cd Olla_Agent
   ```
   
2. **Set up Virtual Environment**  
    ```shell  
    $ python - m venv env  
    source env/bin/activte  # Linux/macOS  
    .\env\Scripts\\activate  // Windows  
    ```

   3.Install Dependencies  
    ```
    $ pip install --requirement requirements.txt  
    $$

   4.Configure Environment  
    - Edit `config.pY` to customize AI behavior and personality  
    Set up API keys in `.env`, using `.env.exampl` as reference  

### Run the Application  
```shell
$ python -M src.main  
```

### Additional Commands  
- To install OLLama: Follow instructions at https://ollamai.com/  
- For running specific modules:  
  ```shell 
  $ python docs/input_module.py  
  $ pip show rich  
  ```

## ✍️ Citation  
No citation information was provided in the repository.