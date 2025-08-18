<!-- Original Repository Metadata
Repository: LangGraph-MAS4SE
URL: https://github.com/waywooKwong/LangGraph-MAS4SE
Stars: 8
Language: JavaScript
Description: Muiti-Agents System for Software Engineering built by LangGraph, with interactive Workflow of WebUI.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Human-in-the-Loop, Orchestrated
Summarized on: 2025-08-02 00:23:11
-->

# Langraph-MAS (0 stars)

## 🌐 Repository Link  
https:// github.com/ waywoo Kwon g / LangGraph - MAS4 SE  

## 🧩 Category  
**Primary category: Multi-Agents**  
- Multi-Agent Systems (MAS) with multiple autonomous AI entities collaborating to perform tasks  
- ** Evidence:** Found keywords such as "multi-agent", "agents", "workflow", and "collaboration"  
- Additional relevant categories: Orchestrating, Human-In-The-Loop  

## ✍️ Description  
The **Langgraph-MAS** project is a **Multi-Agent Software Engineering (MAS4 SE)** platform designed to support collaborative workflows in software development using **Langchain** and **Langraph**, two open-source frameworks for large language models (LLMs). The system enables the creation of role-based agents (e.g., project manager, tech lead, QA engineer), which collaborate to deliver project demos that meet customer requirements.

Key features include:
- Interactive user interfaces for agent customization (similar to Coze)
- Visual representation of agent collaboration processes
- Integration with embedding models (e. g., `m3e- base`)
- Support for both frontend and backend components, including Redis for data storage

Several GIFs illustrate the functionality, including historical case showcases, agent interaction, chatbots, and agent collaboration workflows.

## 📘 Paper Source  
No paper sources or academic references were explicitly mentioned in the README.

## 🔧 Method/ Approach  
The project leverages **Lang Chain** and its extension **Lang Graph** to build a **multi-agent system** where different AI agents simulate real-world roles in software engineering. These agents interact through predefined workflows, enabling tasks such as requirement gathering, design, implementation, testing, and deployment.

Key components include:
1. **Frontend**: Built with **Vue3** and uses **JointJS+** for interactive workflow visualization.
2. **Backend**: Powered by **Python**, utilizing **Lang chain** and other libraries for model integration and logic execution.
3. **Database**: Uses **Redis** for storing session data and intermediate results.
4. **Embeddings**: Incorporates pre-trained models like `m 3e -base` for semantic similarity and text processing.

The system supports human-in-the-loop interactions, allowing users to customize agents and guide the workflow dynamically.

## 💡 How to use  
To set up and run the project, follow these steps:

### Prerequisites  
Ensure you have installed:
- Python >= 3 .9 with `langchain`, `langgraph`, and other dependencies
- `Node.js` and `Vue3` for the frontend
- An instance of **Ollama** for running LLMs
- A local copy of the `m2e-base` embedding model

### Setup Steps  
1. Cloning the repository:
```bash
git clone https: //github.com / waywoo Kwong / Langgraph - MAS 4 SE .git
```
2. Running the frontend:
``` bash
cd MAS4S E - frontend
npm run serve 
```
3. Starting the backend:
``` Bash
cd MA S4 SE - backend
python run.py 
```

4. Starting Redis and the database server:
``` shell
cd M AS4 SE- frontend / src / database
cd Redis redis -server.exe
node server.c js
``

### Notes  
- Ensure the `embedding_models/m 3 e -base ` directory contains the required model files.
- Frontend sends connection node relationships to the backend via JSON files (`json_simplified`) for workflow execution.
- After workflow completion, generated texts are stored in `MessageSum`.

## 🎯 Citation  
No citation information was provided in the repository. For academic use, please contact the maintainer directly at `weihua. kwong @ mail. nankai. edu. cn`. 

---  
*Note: This summary reflects the current state of the repository as of July 31, 2 02 5.*