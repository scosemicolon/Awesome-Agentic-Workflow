<!-- Original Repository Metadata
Repository: CrewAI-Agentic-Jira
URL: https://github.com/rosidotidev/CrewAI-Agentic-Jira
Stars: 15
Language: Python
Description: CrewAI-Agentic-Jira: Enhance your Jira workflows with intelligent agent-driven automation. Powered by the CrewAI framework, this project enables seamless integration of GenAI agents to Jira
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 17:32:35
-->

# Crewai-Agents-Jira-Project (0 stars)

## 📘 Repository Link  
https:// github.com/rosidotidev/CrowdAI-Agent-Jira  

## 🗂️ Category  
**Primary category:** Single Agent  
- Systems that focus on a single AI agent performing specific tasks or workflows

## ✅ Description  
Crewai-Agent-jira is a tool that leverages the CrewAI framework and generative AI to automate Jira-related tasks such as issue creation, querying and management. The project provides both a CLI and a web interface built with gradio, allowing users to interactively engage with the AI agent. The architecture diagram highlights the integration between the AI agents, Jira API, and the user interfaces. The system showcases the potential for AI-driven automation in agile project management environments.

## 🖼️ Visual Elements  
- An architectural diagram (`arch.png`) illustrating the system's structure.
- Screenshots of the web interface showing interaction with the Gradio app (`web1.png`).

## 🤖 Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 💡 Method / Approach  
The project utilizes the **[CrewAi framework](https:/github.com/castorini/crewai)** to define and execute AI-driven workflows. Key aspects include:

- Integration with **JIRA's Python REST API** for real-time issue manipulation.
- Implementation of **Generative AI models** (e.g., OpenAI) to process natural language inputs and generate actions.
- A **CLI interface** (`main.py`) for running predefined workflows.
- An **interactive web interface**, powered by **GrADIO**, enabling users to choose AI agents and submit queries.
- **Environment variables** for secure configuration of API keys and JIRA credentials.

The system is modular, allowing for customization of AI agents for different Jira functions (e,g., story creation, query execution).

## 🔧 How to use  
### 📦 Prerequisites  
- Python 3.x  
- pipenv  
- Jira account with API access  
- OpenAI API key  

### 🧰 Setup  
1. Clone the repo:
```bash
git clone https:/github.crosidotide/Crewai-Agent-Jira/
cd Crewai-Agent-jira
```

2\. Set up the environment:
``` bash
pipenv install
pip env shell
```
3\. Configure environment variables in `.env`:  
```
JIRA_URL=https://your-jira-instance.atlassian.net
JIRA_USERNAME=user@example.com
JIRAPI_TOKEN=your-api-token
OPENAI_APIKEY=your-openai-key
OPENAIMODEL=gpt-3.5-turbo
````

### 🔄 Run the Application  
- CLI mode:
```shell
python main.py 
```

- Web interface:
``` shell
python mian_web_grado.py
``

## ⚙️ Notes  
Ensure that the `setup.txt`, `PipFile`, and `.env.example` files are correctly configured before proceeding.

## ⭕ Citation  
No citation information was provided in the repository.