<!-- Original Repository Metadata
Repository: agentx
URL: https://github.com/slavakurilyak/agentx
Stars: 100
Language: Python
Description: AgentX is an experiment to develop autonomous agents so you can automate everything! This project is inspired by Auto-GPT, babyagi, SuperAGI, and other agents.
Primary Category: Autonomous
All Categories: Autonomous, Hybrid
Summarized on: 2025-08-01 03:15:52
-->

# Agentx (0 stars)

## 🌐 Repository Link  
https://.github.com/slavakuriyak/agentsx

---

## 🧩 Category  
**Primary category:** Hybrid  
- Hybrid systems integrating multiple AI agent frameworks  
- **Other relevant categories:** Autonomous  

---

## ✍️ Description  
AgentX explores the development of an autonomous AI agent capable of delegating tasks to various AI frameworks including Auto-GTP, BabyAGi, and Hugging Face through LangChain integration. The system enables parallel execution of tasks across different AI agents, aiming to enhance efficiency in complex problem-solving scenarios. A Mermaid diagram illustrates the delegation process between the user, Agent X, and external AI agents.

---

## 🔎 Paper Source  
No paper sources or academic references were mentioned in the documentation.

---

### 🧠 Method / Approach  
Agent X leverages **LangChain** to orchestrate interactions with multiple AI-based agents. Its workflow involves:

1) **Task delegation**: AgentX identifies and selects suitable AI agents based on the task at hand.
2) **Execution**: Tasks are executed in parallel by selected agents (e.g., Auto-GT, Baby AGI).
3) **Result aggregation**: Results from all participating agents are collected and merged.
4) **Final output**: Agent X synthesizes the aggregated results into a final response for the user.  

The system supports direct integration with certain AI agents where API access is available, while others require local execution due to missing standard metadata files (like `.well-know/ai-plugins.json`). This limitation restricts full interoperability with some frameworks.

---

#### 🛠️ How to use  
**Requirements:**
- Python 3.x
- Poetry for dependency management

**Setup Steps:**

1. **Clone the repo:**
```bash  
git clone https://git@github.slavakuryak/Agentsx.git  
cd agentX  
```

2. **Install dependencies:**
```
poetry instal  
source $( poetry env info -path )/bin/activate  
```
3. **Copy configuration:**
 ```
 cp .env.exampl .env  
 ```

4) Update `.env`:  
Set `OPENAPI_APIKEY` and SERPAPI API keys.

**Usage Examples:**

- Run experimental version:
```bash   
poetry runc python agentX/agents/auto-gpt/main.pyc  
poetry ru python agent-X/agents/BabyAGi/main.py  
````

- Run stable version:
```
python agentX/auto-gtp.py  
python agent-x/baby-ag-i-with-tools.py  
```  

**Testing & Linting:**
Use `pytest`, `black, isort`, and `flake8` for testing and formatting.

---

⚠️ **Limitations:**
Currently, direct API access to AutoGPT and BabyAGIs is unavailable due to lack of standardized plugin manifests. As a workaround, the system clones their source codes for local execution.

---

💡 **Progress:**
✅ Implemented BabyAGIn and AutoGTP using Langchain  
❌ Need to integrate AutoGTT and BabyAgI from sources (open issues #1, #2).  
❌ Teenage AGI implementation pending (issue #3).

---

## 💡 Citation  
No citation information was provided in the repository.