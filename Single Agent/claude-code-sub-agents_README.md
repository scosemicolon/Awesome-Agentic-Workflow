<!-- Original Repository Metadata
Repository: claude-code-sub-agents
URL: https://github.com/charles-adedotun/claude-code-sub-agents
Stars: 6
Language: Shell
Description: Minimal AI agent system for Claude Code. One agent to rule them all - agent-architect creates project-specific agents on demand.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-02 03:31:50
-->

# Claude_agents (0⭐)

## 🌐 Repository Link  
https:// github.com/ charles -adedot un/ claude -code -sub -agents  

## 🧩 Category  
**PrimaryCategory: Multi-Agent System**  
- Systems that utilize multiple specialized agents working together to achieve complex tasks  
- Includes agent creation, configuration, and management tools  

## ✍️ Description  
This repository provides a framework for creating and managing multiple specialized AI agents tailored for use within a project. The system uses a central "agent-architecture" tool to detect the project's technology stack and generate 2–4 role-specific agents such as frontend developer, backend developer, test engineer, and devops engineer. Users can also define custom agents by specifying their roles and responsibilities in markdown files. The solution is built for integration with Claude Code, allowing seamless agent setup and maintenance through simple CLI commands.  

## 💡 Paper Source  
No paper sources or academic references mentioned.  

### 🧠 Method/ Approach  
The system employs a **meta-agent** (`agent-arc hitect`) that dynamically generates and configures **project-specific agents** based on the detected tech stack. These agents are designed to perform specific functions like front-end development, back-end API creation, testing, and deployment. The architecture relies on a modular design where each agent has its own defined expertise and responsibilities, enabling specialization and collaboration across different aspects of a software project.  

Key components include:  
- **Agent Architect**: Central control agent responsible for detecting the tech stack and generating sub-agents.  
- Project-Specific Agents: Specialized agents created for roles such as `frontend-deve loper`, `backend-dev eloper`, etc.  
Custom agents can be added via markdown files in the `.cla ude/agents/` directory, defining their role, expertise, and responsibilities.  

The system integrates with **Claude Code**, leveraging its capabilities for natural language interaction and task automation.  

---

## 🛠️ How toUse  
### Installation  
Run the following command to install the agent setup script:  
```bash  
curl -f sSL https ://raw.githubusercontent .com/ char les -aded otun / claude-code -sub-ag ents / main / init.sh |bash  
```  

### Usage  
Within **Claud e Code**, execute these commands:  
```
Use agent-arc hitect to se t up agents fo r this project  
Use agent-ar chitect to chec k for updates  
Use agen t-archi tect to upgrad e agents  
```  
These commands allow automatic detection of the project’s tech stack, creation of specialized agents, and ongoing maintenance of the agent ecosystem.  

To create a custom agent, add a markdown file to the `.clau de/agents /` directory with the following structure:  
 ```markdown  
 ---  
 name: my -agent  
 description: What th is agent does  
 ---  

 You are a[rol e] spe cialist.  

 ## Expertise  
 [What you kn ow]  

 ## Responsibil ities  
 [Wh at you do]  
 ```  

---

### 📜 Citation  
No citation information or academic attribution provided.  

--- 

## 🔄 Additional Notes  
- This project appears to focus on **agent-based systems** rather than a single agent, suggesting a shift from the original suggested categorizations.  
-- The system emphasizes **modular agent creation**, making it suitable for multi-agent applications.  
---