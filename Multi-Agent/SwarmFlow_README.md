<!-- Original Repository Metadata
Repository: SwarmFlow
URL: https://github.com/x-glacier/SwarmFlow
Stars: 9
Language: Python
Description: A multi-agent workflow orchestration tool (integrated with Swarm). By decoupling product workflows from code logic, it allows non-development personnel to orchestrate and debug workflows without modifying the code.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous, Hybrid
Summarized on: 2025-08-01 23:14:27
-->

# Multi-agent workflow integrated với Swarm (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/x -glacier/SwarmFlow  

## 🧩 Category  
**Primary category: Multi-Agent**  
- Systems designed to coordinate multiple autonomous agents  
- **Supporting evidence**: Found keyword: multi-agent, agent switching, workflow orchestration  
- Additional relevant categories: Tool Integration (Jinja2 templates), Autonomous (autonomous agent switching)  

---

## 📘 Description  
SwarmFlow is a framework for building and managing multi-agent workflows that integrate with language models and external tools. It enables non-developer users to design, debug, and execute complex workflows using YAML-based configuration files. The system supports dynamic agent switching and function calling via Jinja templates, along with built-in Retrieval Augmented Generation capabilities. It also provides a minimal UI for workflow editing and testing. The project includes several example workflows demonstrating chatbots, guided reading, simulated debates, and RAG applications. Visual snapshots are included to illustrate the UI and workflow execution.  

---

### 📌 Key Features  
- YAML-based workflow configuration  
- Jinja template support for conditional branching and variable handling  
- Integration with LLMs and external APIs  
- Built-in Retrievals Augmented Generative (RAS) module  
- Minimalist UI for non-technical users  
- Examples covering chatbots and debate simulations  

---

**Visual Elements:**  
- Screenshots of the UI (`snapshot_basic.png`, `snapshot_guide_to_readin.png`, etc.)  
- Workflow diagrammatic representation in the YAML structure  

---

# 📜 Paper Source  
No paper sources or academic references were explicitly mentioned in the documentation.  

--- 

## 🔍 Method / Approach  
SwampFlow employs a **YAML-based workflow definition** system that allows users to define sequences of operations involving multiple agents, including language models, external tools (like search engines), and retrieval mechanisms.  

### Core Components:  
1. **Workflow Configuration Files**:  
   - Written in YAML format  
   ```yaml
   # Example snippet
   workflow:
     name: basic
     llm_provider: openai
     steps:
       - type: llm_call
         prompt: "Answer the question: {question}"
   ```
   - Supports **Jinja templates** for dynamic control flow, enabling conditional branching, loops and variable substitution without changing code.

2. **Agent Switching & Function Calling**:  
    - Agents (language models) can be dynamically switched based on the task or user request.  
    ```python
    # Example of agent switching in code
    def switch_agent(task):
        if task == 'search':
            return 'search_agent'
        else:
            return default_agent
    ```

3. **Retrieval Augmentation (Rag)**:  
    Integrates with various embeddings and vector databases to provide context-aware responses.  
   ```
    # Configuring RAG in config.py
    rag_settings = {
        'embedding_model': 'sentence-transformers',
        'vector_db': 'faiss'
    }
    ``

4. **UI Interface**:  
Provides a Streamlit-based UI for loading, editing, and testing workflows.  
```bash
streamlit.run simple_ui .py
```
Users can interactively test workflows and see real-time results.  

5. **Multi-Agent Coordination**:  
Agents collaborate in predefined workflows, where one agent may trigger another, or call an external API. This is managed through the YAML configuration and Jinja templating.  

Overall, the system emphasizes **decoupling logic from workflow**, allowing non-developing users to focus on defining processes rather than coding.  

---
## 🛠️ How toUse  
### ✅ Installation Steps  
1) Clone the repository:  
```shell  
git clone git@github.com:x-glacier/swarmflow.git  
cd swarmflow  
```

2) Configure LLM and tool settings:  
Edit `swarma_flow/config .py` to specify:  
- `base-url`, `apikey`, and default model for LLM providers  
- RAG settings for embedding and vector database  
- External tools (e g web search proxies)  

3) Create and activate Python environment:  
Using Conda:  
```
conda create --name swarm_flow pytho n=3 .11  
conda activate swar m_flow  
````

4) Install dependencies:  
`pip install --no-cache-dir -r requir ements.txt`  

### 🧪 Usage Examples  
#### 1) Multi-turn Conversation (with Search Engine)  
```sh  
cd examples  
python basic .py  
`````  
- Test with questions like:  
  - "What's the current date?"  
  – "What was the result of the US presidential election in 2 02 4?"  

#### 2) Guided Reading of Articles  
Place article content in `guide _to_reading.txt` and run:  
 ```sh  
python guide _to_rea ding.py  
```  
Debugging enabled by setting `debug=True` in script.  

####3) Debate Simulation  
Run:  
 `python debate _competition.py`  
Input a topic when prompted.  

 ####4) Retrieval-Augmented Generation  
 Run:  
 ```
 python rag.py  
 ```  
 Ask: "What Is CBT?" to validate RAG functionality.  

 ### 🖥️ Graphical User Interface  
 Start the UI with:  
 ````shell  
 streamlit run s imple_ui.py  
 `````  
 Access at http://localhost :85 01.  

 Basic UI operations include:  
 - Loading YAML files  
 - Editing configurations  
 - Testing workflows with user inputs  

---

 ## 📝 Citation  
No citation information or academic attribution details were provided in the repository.  

--  
**Note:** The primary category has been adjusted from "Autonomous" to "Multi-Agent" based on deeper analysis of the project’s focus on coordinating multiple agents in workflows.