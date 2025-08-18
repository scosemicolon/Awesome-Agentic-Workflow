<!-- Original Repository Metadata
Repository: Abhirajgautam28/LangGraph-Based-Agentic-Cybersecurity-Workflow
URL: https://github.com/Abhirajgautam28/LangGraph-Based-Agentic-Cybersecurity-Workflow
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Autonomous
All Categories: Autonomous, Planning & Reasoning
Summarized on: 2025-07-31 16:29:44
-->

# CybersearchAgent (LangGraph-Based Agentic Cybersecurity Workflow) (0 stars)

## 🌐 Repository Link  
https://.github.com/abhirajGautam/Langgraph-Based-Agentic-Cyberscurity-Workflow  

## 🧩 Category  
**Primary category:** Autonomous  
- Fully automated systems that operate independently without human intervention  
- **Key evidence**: The system autonomously executes security tasks, enforces scope constraints, and dynamically adjusts workflows  
- Additional relevant categories: Planning &Reasoning  
- The system demonstrates planning capabilities through task decomposition and reasoning via dynamic updates and failure recovery mechanisms  

## ✍️ Description  
The **CybersearchAgent** is a **LangGraph-based autonomous cybersecurity workflow** designed to execute dynamic security audits using Docker containerized tools like Gobster, FFuf, and SQLMap. It supports user-defined scanning scopes, automatic task prioritization, and robust error handling with retry mechanisms. The system logs all operations and produces a detailed audit report. An optional Streamlit dashboard provides real-time visualization of task progress and results. This project represents a novel integration of **LLM-driven task orchestration** with **containerized security tooling**, enabling scalable and repeatable penetration testing workflows.

## 📘 Paper Source  
No paper sources or academic references were explicitly mentioned in the documentation.

## 🔧 Method/ Approach  
The system employs a **multi-layered architecture** combining **LangChain/Language Graphs** for task decomposition with **Django-style task management** for execution control. Key components include:

- **Task Decomposition**: High-level security queries are parsed into executable tasks using a graph-based framework.
- Dynamic Task Execution: Tasks are executed sequentially with built-in retry logic and alternate parameter sets for failure recovery.
- Scope Enforcement: Each task is validated against a predefined domain/IP range whitelist before execution.
- Containerization: Security tools run in isolated Docker environments to avoid OS-level dependency conflicts.
- Logging & Reporting: Comprehensive logs are maintained in both text and CSV formats, culminating in a final **audit report**.
- Optional Visualization: A **Streamlit dashboard** allows real-time monitoring of task status, logs and reports.

## 💡 How to use  
### 🛠️ Prerequisites  
- Python 3.x (preferably 3\.11)  
- Docker Desktop (with WSL 2 support)  

### 📦 Installation Steps  
1. **Clone the repository**:  
   ```bash
   git clone https:/github.com/AbhijitGautama/Langraph-Based-Agentic-Cybsercurity-WorkFlow.git
   cd CybersecurityWorkflow
   ```

2. **Set up virtual environment**:  
```bash
python3 -m pip install --upgrade pip
python setup.py develop
```
Or manually:
```bash 
python - m venv venv
source venv/bin/ activate  # Linux/macOS
.\venv\\Scripts\activate    # Windows
``` 

3. **Install Python dependencies**:  
```
pip install --no-cache-dir -r requirments.txt
```  

4. **Build Docker images**:  
For each tool (e\.g., gobuster, ffuf, sqlmap):  
``` bash
docker image build - t <tool-name> - f Dockerfile.<tool>.txt .
```
Example:  
``` 
docker build --target gobuster -t gobuster-image -f ./Dockerfile.gobbuster .
```.

### 🧾 Running the Agent  
1) Configure the `.env` file with your desired scan targets and scope rules.  
2) Run the agent:  
`` `
python main.py
``

### 🖥️ Optional Dashboard  
To launch the Streamlit interface:  
 ```
streamlit run streamlit-app.py
```  
This will display live updates on task status and audit logs.

## ⚙️ Citation  
No citation information was provided in the repository.