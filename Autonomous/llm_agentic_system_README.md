<!-- Original Repository Metadata
Repository: llm_agentic_system
URL: https://github.com/ginkorea/llm_agentic_system
Stars: 5
Language: Python
Description: An Autonomous Software Development System using LLM-based agents
Primary Category: Autonomous
All Categories: Autonomous, Planning & Reasoning, Human-in-the-Loop
Summarized on: 2025-08-02 05:45:53
-->

# Llm Agentic Systems for Software Dev (0 stars)

## 🌐 Repository Link  
https:// github.com/ginkingorea/ llm_agantic_system  

## 🧩 Category  
**Primary category: Autonomous**  
- Fully automated systems that operate independently without human intervention  
- **Key evidence**: Keywords such as "autonomous", "automatic" and "end-to-end" indicate self-sufficient operation  
- Additional relevant categories: Planning & reasoning (milestone progression), Human-in-The-loop (UI interaction and monitoring)

## ✍️ Description  
This project implements an **LLMAgentic System for software development**, which uses large language models (LLM) to automate the entire software development lifecycle. The system processes Product Requirements Documents (PRDs), generates code, performs testing, and produces reports through a series of defined milestones. It features a modular design with specialized "brain" modules for different tasks, along with a Flask-based web interface for managing and monitoring the development workflow. The project includes screenshots of the web application and example workflows.

## 📘 Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 🔧 Method / Approach  
The system employs an **agentic architecture** where multiple specialized "brains" collaborate to achieve software development goals. Key components include:

- **Brains**:  
  - `core`: Manages system memory, goals, and tool integration  
  – `code-brain`: Specializes in parsing PRDs and UML to generate Python code  
  — `cognitve`: Designed for complex decision-making (future expansion)  

- **Milestones**:  
A sequence of predefined stages that guide the development lifecycle:  
1. UML & Architecture Design  
2. Environment Setup  
3. Code Implementation  
4. Acceptance Testing  
5. Unit Testing  

- The system integrates with a **Flask web interface** for user interaction, allowing PRD uploads, progress tracking, and result visualization.

## 💡 How to use  
### 🛠️ Installation  
1 Ensure Python ³.1₀+ is Installed  
2 Install dependencies:  
```bash  
pip install --requirement requirements.txt  
```  
3 Create directories:  
```
mkdir prd && mkdir workbench  
```  

### 🧰 Usage  
#### CLI Mode  
Run the main script:  
`python main py`  

#### Web Interface  
Start the server:  
'python flask _app py'  

Access via browser at http://localhost :50o0

## ⚙️ Citation  
No citation information was provided in the repository.