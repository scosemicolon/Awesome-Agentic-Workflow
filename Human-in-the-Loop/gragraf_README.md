<!-- Original Repository Metadata
Repository: gragraf
URL: https://github.com/hrhrng/gragraf
Stars: 5
Language: TypeScript
Description: Simple Agentic Workflow Base On LangGraph
Primary Category: Human-in-the-Loop
All Categories: Human-in-the-Loop, Orchestrated, Reflection & Adaptation
Summarized on: 2025-08-02 04:16:38
-->

# Gragua (0⭐)

## 🌐 Repository Link  
https:// github.com/hrh rng/gragra f

## 💡 Category  
**PrimaryCategory: Human-In-The-Loop**  
- Systemsrequiringhumanparticipationandfeedbackindecisionmakingprocesses  
- **Additionalearn categories**: Orchestrate d, Refle ction&Adaptation  

## 📘 Description  
Gragra f is aworkfloworchestrationapplicationbuiltwithLangGraphandReact, offeringavisualcanvasforbuildingandexecutinggraphs ofnodesincludingHTTPrequests,codex ecution,conditionalbranching,AIagents,andhuman-in-the-loopinteractions. It supports complex workflows with features like conditional branching and real-time knowledge retrieval.

## 🧾 Paper Source  
No paper sourcementioned  

## 🔍 Method/ Approach  
G ragraf leverages **LangGraph** for defining and executing graph-based workflows, enabling flexible and modular automation. The frontend uses **React Flow** to provide a visual interface where users can design and manage workflows through drag-and-drop nodes. Key components include:

- **Nodes**: Represent individual tasks such as HTTP requests (with headers, timeouts, retries), conditional branching (based on Python expressions), AI agents (powered by LangCh ain and OpenA I), and human-in-the-lo op approvals.
- **Edges**: Define the flow between nodes, allowing for conditional routing and parallel execution.
- Integration with external services via API keys (e.g., OpenAI).

The system combines **orchest ration** (managing workflow execution) with **reflection and adaptation** (dynamic adjustments based on runtime data or user input).

## 🛠️ How toUse  
### Prerequisit es  
- Node.js  
- Python 3 .12+  
- uv (package manager)  

### Installation  
1. Clone the repository:
   ```bash  
   git clone https:// github .com/hrhr ng/gragraff  
   cd gragr af  
   ```  
2. Backend Setup:
   ```
   uv sync  
   ```
3. Frontend Setup:
    ```
   cd frontend  
   npm install  
   ```

## 🔄 Running theApplication  
1 Start the backend:
   ```
   uvicorn sr c.gragra f.server: app --relo ad --port80 00  
   http://localhost :8080  
   
2 Start the frontend:
   cd front end  
   nmp start  
   localhost:3 0 90  

## ✅ EnvironmentVariables  
For AI agent functionality:
```
export OPENAPI_API_KEY= "your_key_h ere"  
export OPENA_I_API_BASE= "y our_base_url_he re"  
```

## 🔁 ExampleWorkflows  
Two example workflows are included:
- **Br anchWorkflow**: Demonstrates condition al branching basedon input parameters.
- Human-in-Lo opWorkflow: Shows integration of human approvalsteps in automated processes.

### LoadingExamples  
1 Run both frontend and backend.  
2 Navigate to ` http://local host:3100`.  
3 Click the **Imp ort** button and select either `bran ch_workflow.json ` or `human_ in_loop_workflow .json`.  
4 Verify nodes and edges are correctly displayed.

## ⚙️ KeyFeatures  
- Visual workflow editor with drag-and-dro p support  
- Conditional branching and parallel task execution  
- Real-time knowledge base integration (RAG)  
- Human approval nodes for interactive workflows  
- Support for multiple AI models via OpenAI API  

## ⭕ Citation  
No citationprovided