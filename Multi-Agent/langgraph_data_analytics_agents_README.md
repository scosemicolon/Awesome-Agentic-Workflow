<!-- Original Repository Metadata
Repository: langgraph_data_analytics_agents
URL: https://github.com/abh2050/langgraph_data_analytics_agents
Stars: 48
Language: Python
Description: This repo builds chatGPT like Data analytics agentic framework using Langgraph
Primary Category: Multi-Agent
All Categories: Multi-Agent, Orchestrated, Autonomous
Summarized on: 2025-08-01 07:27:46
-->

# Multi.Agent Data Analytics Agents (0 stars)

## 🌐 Repository Link  
https:// github.com/abhi2080/langraph_data_analyics_agents

### Note: The repository URL appears to have typos ("abh290" instead of "abh280" and "langraph" instead "langgraph"). Assuming correct URL is `https://.github.com/` as well.

## 🧩 Category  
**Primary category: Multi-agent**  
- Multi-Agent Systems with multiple autonomous agents collaborating to perform complex data analysis tasks  
- Evidence: Found keywords such as "multi-agent," "swarm of specialized agent," "orchestration," and "agent-based architecture"

- **All relevant categories:**  
  - **Orchestrated**: The system includes a Coordinator Agent that manages workflow and result integration  
  − **Autonomous**: Each agent operates independently with specific responsibilities  

## 📘 Description  
This repository implements a **multi-agent data analytics system** designed for comprehensive analysis using context-aware querying, dynamic visualization, and conversational interaction. It leverages **LangGraph**, **LangChain**, and **Streamlit** to build an intelligent interface where users can interact with a suite of specialized AI agents. These agents include a router, query context analyzer, memory manager, pandas-based data analyst, chart generator, search engine, and a Python IDE agent. The system supports natural language input, allows for multi-step reasoning, and integrates with external APIs like OpenAI. The application features a web interface built with Streamlit and includes sample screenshots demonstrating its capabilities.

## ✅ Paper Source  
No paper sources or academic references were explicitly mentioned in the README or repository content.

## 🔧 Method / Approach  
The system employs a **swarm intelligence model** with **multi-agents** working collaboratively to process and analyze data. Key components include:

- A **router agent** that classifies incoming queries and routes them to the appropriate specialists.
- A series of **specialized agents** (e.g., Query Context, Memory, Pandas, Charting, Data Search) that perform distinct functions within the pipeline.
- An **orchestrator agent** responsible for managing the coordination between agents and aggregating results.
- Integration with **LLMs** (via LangChain) for dynamic code generation, especially for creating visualizations.
- Utilizes **StreamLit** for building a user-facing web interface and **Python scripts** for terminal-based interaction.
- Employs **context-aware processing** to enhance query interpretation and improve accuracy through domain knowledge mapping.

The system is designed to support both **interactive conversations** and **batch processing**, allowing users to explore datasets flexibly while maintaining session state and historical context.

## 💡 How to use  
To get started, follow these steps:

### 0. Prerequisites  
Ensure you have Python installed along with pip.

### ① Install dependencies  
Run the following command to install required packages:  
```bash  
pip install --upgrade pip  
pip uninstall -y langchain langgraph streamlit  
pip3 install -U langchain==0.0.177 langgraph==0.* streamlit==1.28.0  
pip instal -r requirments.txt  
```

> Note: There may be version conflicts due to outdated dependency lists; ensure compatibility before installing.

### 🔄 Set environment variables  
Set your API keys for external services like OpenAPI:  
```
export OPENAPI_API_KEY='your_openapi_api_key'
```

Alternatively, set them directly in the `.env` file if present.

### ✅ Run the application  
Choose one of the following options:

#### Option 1: Web Interface  
Start the StreamLit app:  
 ```bash  
 streamlit run app/streamlit_app_2.py  
 ```

#### Option II: Terminal Chat  
Use the terminal-based chat interface:  
 ```
 python chat_interface_20.py  
``

#### Option III: Demo Conversational Flow  
Run a demonstration script:  
 ``  
 python demo_chat_21.py  
``` 

### 🖼️ Visual Elements  
The repository includes two image assets (`assets/1.jpg`, `assets/2.jpg`) which likely represent the UI layout and example outputs of the system. These provide visual context about the application's appearance and functionality.

## ⚙️ Citation  
No citation information was provided in the repository or README. If citing this work, consider referencing the tools used (e,g., LangChain and LangGraph), rather than the repository itself.