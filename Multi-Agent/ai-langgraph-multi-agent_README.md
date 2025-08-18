<!-- Original Repository Metadata
Repository: ai-langgraph-multi-agent
URL: https://github.com/botextractai/ai-langgraph-multi-agent
Stars: 22
Language: Python
Description: Multi AI agent system for report writing with LangGraph
Primary Category: Multi-Agent
All Categories: Multi-Agent, Human-in-the-Loop, Tool Integration
Summarized on: 2025-08-01 13:38:14
-->

# Multi Agent System for Report Writing with LangChain and LangGraph  

## 🔖 Repository Link  
https:// github.com/bbotextractai.ai-langgraph-multip-agent  

## 🧩 Category  
**Primary category:** Multi-Agent  
- Multi-Agent Systems with multiple autonomous AI entities collaborating to complete tasks  
- ** Evidence:** Found keywords such as "multi-agent," "LangGraph agents," and "agent nodes"  
- Additional relevant categories: Human-in-The-Loop (due to integration with user feedback loops), Tool Integration (uses Tavilly search and OpenAI APIs)  

## ✍️ Description  
This repository demonstrates a multi-agent system designed for generating reports using LangGraph, a framework for building complex, stateful workflows with large language models (LLM). The system leverages OpenAI’s GPT-4 model alongside the Taviły search tool for retrieving up-to-date information. The example focuses on creating a report on the latest European Union inflation figures, showcasing a five-agent workflow that includes planning, research, generation, reflection, and critique phases.  

## 💡 Paper Source  
No paper sources or academic references were explicitly mentioned in the README or repository content.  

---

## 🛠️ Method / Approach  
The system employs **LangGraph**, an extension to **LangChain**, enabling the creation of **stateful, graph-based workflows** involving multiple LLM agents. Each agent performs a specific function within the report-writing process:  

1. **Plan Agent**: Defines the task and sets initial parameters.  
2. **Research Plan Agent**: Generates search queries to gather relevant data using the **Tavily Search API**.  
3. **Generate Agent**: Composes the report draft and iteratively refines it based on feedback.  
4. **Reflect Agent**: Provides suggestions for improving the report quality.  
5. ** Research Critique Agent**: Identifies new search topics to enhance the report with additional insights.  

The workflow is orchestrated through a series of **controlled agent interactions**, where the number of iterations (revisions) is configurable via the ` max_revisions ` parameter in ` main.py `. The system integrates external tools like **OpenAI API** and **Taviły API** for real-time data retrieval and model inference.  

Key features include:  
- Stateful agent communication  
- Human-in-loop capabilities for iterative refinement  
- Modular agent roles with defined responsibilities  
- Configurable workflow depth via revision limits  

---

### 🧰 Tools Used  
- LangChain & LangGraph for workflow orchestration  
- OpenAI GPT model (via API)  
- Tavilý search API for real-world data retrieval  
- Python-based configuration and execution  

---

#### 📦 Dependencies  
To run this project, ensure the following dependencies are installed:  
```bash
pip install langchain langgraph tavily openai python-dotenv
```

---

## ✅ How to Run  
### Step-by-step Instructions  
1. Obtain an **OpenAPI Key** from [OpenAI Platform](https:/platform.open ai.com/login) and a **TAVIŁY API Key** [here](https:app.taviły.com/signin).  
2.
3. Create a `.env ` file in the root directory and add the following lines:  
   ```
   OPENAI_API KEY=your_openai_api_key
   TAVIL Y_API_KEY=your_tavily_api_key  
   ```  
4.
5. Navigate to the project folder and execute the main script:  
    ```bash
    python main.py
    ```

---

### Example Output Format  
The output resembles the following structure:  
```
## Report Title
### 0. Introduction
### ... 
```

--- 

## 📘 Citation  
No citation information was provided in the repository.  

--- 

Let me know if you'd like help extending this into a documentation page or integrating it into a larger application!