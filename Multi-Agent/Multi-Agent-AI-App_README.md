<!-- Original Repository Metadata
Repository: Multi-Agent-AI-App
URL: https://github.com/GURPREETKAURJETHRA/Multi-Agent-AI-App
Stars: 12
Language: Python
Description: Multi-Agent AI App from Scratch in python without any depedency of framework
Primary Category: Multi-Agent
All Categories: Multi-Agent, Orchestrated
Summarized on: 2025-08-01 19:55:06
-->

# Multi.Agent-AI.App (0⭐)

## 🌐 Repository Link  
https:// github.com/GurpreetKaurJethra/Multi-Agent-AI_App  

## 🧩 Category  
**Primary category: Multi-Agnet**  
- Multi-Agent Systems with multiple autonomous AI entities collaborating to complete tasks  
- ** Evidence**: Found keyword: "multi-agent" in title and throughout the README  
- Additional relevant categories: **Orchestrated**  
  - The system uses a central Agent Manager to coordinate tasks among different agents, indicating some level of orchestration even though no orchestration framework is used  

## ✍️ Description  
A Python-based multi-agent AI system that leverages the OpenAI GPT4o API to build agentic applications without relying on orchestration libraries such as Crew AI. It features three main agents for medical text summarization, article writing, and data sanitization, along with corresponding validator agents to ensure output accuracy. The system includes a Streamlit frontend for user interactions and comprehensive logging capabilities. A diagram illustrating the system architecture is included in the README.  

## 🔍 Paper Source  
No paper sources or academic references were mentioned in the documentation.  

 ## 🧠 Method / Approach  
The system employs a **multi-agent architecture** where distinct agents handle specific tasks, and validator components ensure output correctness. Key aspects include:  

- **Task Specialization**: Three main agents are dedicated to summarizing texts, generating research articles and sanitization of medical data.  
- No external orchestration library is used; instead, a custom **AgentManager** coordinates tasks between agents.  
  This design allows for flexibility and learning without reliance on third-party frameworks.  
  
- Integration with **OpenAI’s GPT 4o** model for natural language processing tasks.  
   
- **StreamLit** is used for creating a user-friendly web interface for interacting with the agents.  

- A **logging mechanism** is implemented to track agent interactions, input/output data, and potential errors.  

The architecture is visually represented in a diagram showing the flow of tasks between user, streamlit app, agent manager, main agents, validator agents, and logger.  

### Architecture Summary  
- User → Streamlit UI → Agent Manager → Main Agents → Validator Agents → Logger  

## 💡 How to use  
### Prerequisite  
Ensure you have **Python version 3.x installed**.  

#### Step-by-step Installation  
1. Clone the repository:  
```bash
git clone https:// github .com/GurpreatKaurJettra/Multi -Agent -AI -App
cd Multi-Agent -AI-App  
```

2. Install dependencies:  
Make sure to install required packages listed in `requirements.txt` (if present), typically including `streamlit`, `openai`, and other utilities.  

3. Set up environment variables:  
Set your OpenAI API key in the `.env` file or directly in the script.  

4. Run the StreamLit app:  
Run the following command to start the web interface:  
```
streamlit run app.py
```

#### Usage Examples  
- Navigate to the StreamLite interface and select one of the available tasks (e.g., summarize medical text, generate article, sanitize data).  
- Input the required data and submit the request.  
The agent will process the task, and the result will be displayed along with validation feedback.  

For advanced users, the system can be extended by adding new agents or modifying existing ones.  

Note: The actual installation instructions may vary depending on the presence of `requirements`, `setup.py`, or other configuration files.  

---

## 📘 Citation  
No citation information was provided in the repository.