<!-- Original Repository Metadata
Repository: crewlit
URL: https://github.com/alexnodeland/crewlit
Stars: 24
Language: Python
Description: 🚣 Crewlit brings the power of CrewAI to your browser, making multi-agent AI systems accessible to everyone.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Tool Integration
Summarized on: 2025-08-01 12:55:26
-->

# 🛥️ Crewlit  

## �ink Repository Link  
https:// github.com/alexnode land/cre wlit  

## 🧩 Category  
**PrimaryCategory: Multi-Agents**  
- Multi-agentsystems withmultiple AI entitiesworkingtogether  
- ** Evidence:** Foundkeywords:multi-agent, crew, agents  
- Additionalrelevantcategories: ToolIntegration  

## ✍️ Description  
Crew lit isan open-sourceStreamlitapplicationthat leverages[CrewAI] (https:// crewai.com /) to enableusers tocreate, manage, and executeAI agent crews through a user-friendl yinterface. The tool allows users to define tasks, assemble crews, integrate tools, and monitor executions via a dashboard. A screenshot of the homepage is included to illustrate the UI.  

## 💡 Paper Source  
No paper sourcementioned  

## ⚒️ Method/ Approach  
C rewlit is built on top of the [ CrewAI ](https:// crews ai.com / ) framework, which enables the creation and coordination of multi-agent systems. The application uses Streamlit as its frontend to provide an interactive web interface where users can:  
- Define roles, goals, and backstories for AI agents  
 - Assign tasks to agents  
  - Assemble crews from multiple agents  
   - Integrate external tools to enhance agent capabilities  
    - Monitor execution progress in a real-time dashboard  

The backend relies on Python and Poetry for package management, with a focus on modular design and extensibility. The architecture supports configuration management, allowing users to set up API keys, default parameters, and other global settings.  

Key components include:  
1. **Agent Management System**: Enables customization of AI agents.  
2. **Task and Crew Configuration**: Facilitates the definition of workflows and team structures.  
3. **ToolIntegration Layer**: Supports the addition of third-party tools to extend agent functionality.  
4. **Dashboard UI**: Provides real-time monitoring and visualization of crew execution.  

The application is designed to be lightweight and easy to deploy, with both automated and manual setup options.  

 ## 🚁 How toUse  
### Prerequisities  
- Python3. 12orhigher  
- Poetryfordependencymanagement  

### Installation  
1.Clone the repository:  
```bash  
git clonehttps:// git hub.com / alexn odeland / cre wlit .git  
cd crew lit  
```  

2.Run the application:  
a.Using the providedscript (recommended):  
``` bash  
./scripts/run. sh  
```  
This script will:  
 - Checkif Poetryisinstalled andinstall it ifnecessary  
 - Installorupdateprojectdependencies  
 - RuntheStreamlitapp  

b.Alternatively, use manualsetup:  
 ```bash  
poetry install&& poetry runapp  
```   
This command installsdependencies andruns the appusing Poetry.  

3.Openyourbrowser at[`http:// localhost:8 50 1`]( http://localhost :85 01 ) tostart using Crew lit!  

### UsageExample  
After launching the app, users can navigate through the interface to:  
 1. Create new agents with custom roles and goals  
 2. Define tasks for agents to complete  
 3.Assemble crews by combining agents and their assigned tasks  
 4.Integrate tools to expand agent capabilities (e.g., APIs, databases)  
 5.Launch and monitor crew execution in real time  

For detailed instructions, refer to the[ Crewlit Guide ]( GUIDE.md ).  

## ❓ Citation  
No citationprovided  

## 😊 Acknowledgments  
The project acknowledges the contributions of the creators behind [C rewAI ] (https: // crewai. com / ), [Stream lit ]( https:// streamlit. io / ), and other open- sourceprojects that make this tool possible.