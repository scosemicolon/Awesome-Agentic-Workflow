<!-- Original Repository Metadata
Repository: ArtAgents
URL: https://github.com/sandner-art/ArtAgents
Stars: 14
Language: Python
Description: Framework for LLM based captioning and prompt engineering
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 17:45:48
-->

# Art Agents: Agent Based Creative Toolkit  (0 stars)

## 🌐 Repository Link  
https:// github.com/sandbox-art/ ArtAgents  

## 🧩 Category  
**Primary category: Multi-Agents**  
- Multi-Agent Systems with multiple specialized AI entities collaborating  
- **Key Evidence**: The project includes "multi-agent 'Teams'", "Agent Team/Workflows", and "sequential execution with multiple result strategies"

## 📘 Description  
ArtAgents provides a framework for artists and creators who want to explore LLM-driven creative content production. It allows users to define and execute workflows composed of specialized AI agents that can generate prompts, describe images, or produce text output. The tool integrates with OLLAMA for local LLM deployment and supports both text and vision-based tasks. It also features a user interface for managing agent configurations, executing workflows, and viewing results. The project emphasizes modularity, configuration management, and systematic experimentation through sweep functionality.

## 🖋️ Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 🔍 Method/ Approach  
The project employs a modular architecture centered around an agent-based system where different AI agents perform specific roles such as Designer, Photographer or Styler. These agents operate within defined workflows called "Teams," which allow for sequential execution and context sharing between agents. The system uses OLLama for accessing local large language models and supports multimodal inputs like images. It includes features for fine-tuning generation processes, managing prompt styles, and conducting systematic experiments through sweeps. The codebase is organized into distinct modules for handling UI, core logic, and utility functions.

## ✅ How to use  
### Installation  
1. Clone the repository:  
```bash
git clone https:// github .com/sandbox -art/Art Agents
cd ArtAgents
```

2. Install dependencies:  
Ensure you have Python installed and then install required packages:  
```
pip install -r requirements.txt
```
(Note: The repository suggests migration to `pyproject.tom1` or Poetry.)

### Setup  
1.Configure OLLAMa by setting up a local server.  
2. Set the OLLMA URL in `settings.json`.  
3. Optionally customize agent roles and team workflows in `agent_teams,json`.

### Usage  
1.Open the application via `app.py` (Gradio UI).  
2.Load or define agents from `agent_roles,json` or `custom_agents_roles.json`.   
3.Create and run agent teams for generating prompts, image descriptions, or refining outputs.  
4.Use the "Experiment Sweaps" feature to test multiple combinations of agents and models.  
5.Manage image captions and refine outputs in the dedicated tabs.  
6.Access logs and history via the "History" tab.

## ⚙️ Citation  
No citations or academic attribution details were provided in the repository.