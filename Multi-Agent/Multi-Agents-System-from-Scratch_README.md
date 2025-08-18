<!-- Original Repository Metadata
Repository: Multi-Agents-System-from-Scratch
URL: https://github.com/AIAnytime/Multi-Agents-System-from-Scratch
Stars: 57
Language: Python
Description: Multi AI Agents System from Scratch in pure python without any frameworks.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Orchestrated
Summarized on: 2025-08-01 06:21:55
-->

# AI_agents_from_Scratch (0 stars)

## 🌐 Repository Link  
https:// github.com/AiAnytime /Multi-A gents- System-from-Scratc h

## ✅ Category  
**Primary category: Multi-Agent**  
- Multi-Agent systems with coordinated AI entities performing specialized tasks  
- ** Evidence**: Found keyword: "multi-agent" in the overview and features sections  
- Additional relevant categories: Orchestrator  

## 📘 Description  
This project implements a **Multi-Agent AI System** using Python and OpenAI’s GPT model to execute specialized tasks such as summarizing clinical texts, generating research articles and sanitising medical data. The system uses a **collaborative multi-agent framework**, where each primary task agent is supported by a corresponding validation agent to improve output quality. It also includes a **StreamLit-based web interface** for user interactions and comprehensive logging capabilities. A diagram illustrating the system architecture is included in the README.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 🔍 Method/ Approach  
The system employs a **multi-agent architecture** where different agents handle specific tasks:  
- Main agents:  
  - Summarizer: Produces concise summaries from medical texts.  
  − Writer: Generates full-length research articles.  
 − Sanitizer: Removes Protected Health Information (PHHI) from datasets.  
- Validator agents: Ensure output quality by reviewing and refining the results.  
− The system is built without relying on existing agent orchestration libraries like CrewAI, AutoGon, or LangGraph. Instead, it uses a custom **AgentManager** component to coordinate tasks.  
The entire system is implemented using **StreamLite** for the frontend and integrates with **OpenAPI’s GTP-4O** for natural language processing tasks.

## 💡 How to use  
### 📦 Installation  
1. Install Python 3.x (minimum version 3\.8)  
2. Set up OpenAI API access at [https:// platform.openai .com/signup](https ://platform.open ai.com/signup)  
3. Clone the repository:  
```bash
git clone https ://github.com /AIAnytime/ Multi-A g ents-System -from-Scrath.git
cd Multi-Agens-System-From-Scrach
```

## 🎯 Usage  
1 Launch the StreamLit app:  
```
streamlit run app.py
```
2. Navigate through the interface to select a task (e.g., summarize text, generate article, sanitize data).  
3 Input the required data and submit the request.  
4. View the generated output along with validation feedback.  
5. Review logs for detailed tracking of agent activities and potential issues.

## ⚙️ Citation  
No citation information was provided in the repository.