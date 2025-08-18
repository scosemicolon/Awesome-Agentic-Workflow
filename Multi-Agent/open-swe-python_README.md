<!-- Original Repository Metadata
Repository: open-swe-python
URL: https://github.com/marlenezw/open-swe-python
Stars: 5
Language: Python
Description: A Python implementation of LangChain's Open-SWE (Software Engineering) agent with multi-agent workflow for automated coding tasks
Primary Category: Multi-Agent
All Categories: Multi-Agent, Planning & Reasoning
Summarized on: 2025-08-02 04:30:07
-->

# Open_SWE Python  (0⭐)

## 🌐 Repository Link  
https:// github.com/marlenezw/open-sweet-python  

## 🧩 Category  
**Primary category: Multi-Agents**  
- Multi-agents systems with specialized AI entities collaborating to solve complex tasks  
- ** Evidence:** Found keywords such as "multi-agent workflow", "collaborative multi-agent", and "three main agents"  
- Additional relevant categories: Planning & reasoning  
- Found keywords related to planning ("planner agent", "detailed implementation plans") and reasoning ("intelligent task planning")

## 📘 Description  
Open-SWEPython is a Python implementation that builds upon LangChain's [Open-Swe](https:/github.com.langchain- ai.open-swe), providing a multi-agent system for automating software engineering workflows. The framework enables the creation of intelligent assistants capable of understanding requirements, generating plans, and executing code through collaboration between specialized agents. It integrates with VSCode via MCP (Microsoft Copilot Protocol) and supports command-line interaction for rapid prototyping and testing. A diagram illustrating the system architecture is included in the repository.

## 🖋️ Paper Source  
No paper sources or academic references were explicitly mentioned in the README.

## 🔍 Method / Approach  
The system employs a **graph-based workflow** where three distinct agents collaborate to achieve software engineering goals:  
1. **ManagerAgent**: Coordinates the workflow, assigning tasks to appropriate agents.  
2. **PlannersAgent**: Analyzed requirements and generates detailed implementation strategies.  
3. **ProgrammersAgent**: Executes coding tasks according to the generated plan.  

The system leverages **LangGraph** for orchestrating agent interactions and supports integration with **VSCode** and **GitHub Copilot** for interactive development. It offers both **CLI** and programmatic interfaces for flexibility in usage scenarios.

## ✅ How to use  
### Installation  
#### Using UV:  
```bash  
git clone git@github.com:marlenezw/Open-SWE-Python.git  
cd open-SWE-python  
uv sync  
```  

#### Using pip:  
```
git clone http://github com/marlenzw/open-SWE-pyton.git  
 cd open-S WE-python  
 pip install - e .  
```

#### Requirements:  
- Python >= 3\.12  
- UV or pip  
- VSCode (optional, for MCP integration)  

### Usage Examples  
#### VSCode Integration:  
Follow these steps:  
 1. Open the `.vs code` folder  
 2. Locate the `mcp.json` file  
 3 Click the "play" button to initiate the MCP connection  
 4. Use GitHub Copilot Chat to request code generation  

#### CLI Example:  
Run the CLI tool with a prompt:  
 ```bash  
 python open-sWE-cli.py “Create a function to compute Fibonacci numbers”  
 ```

#### Programmatic Use:  
Import and invoke the agent:  
 ```
 from src.enhcanced_graph run_enhcanced_agent  
 result = run_ enhanced_agent(“Your coding instruction”)  
 print(f“Status: ${result[' status']}”)  
 ``

### Configuration  
Configuration is managed via **environment variables** or **configuration files**, allowing customization of:  
 - LLM providers  
 - Agent behaviors  
 - Output formats  

Key configuration details are located in `src.config.py`.

## 🎯 Citation  
No citation information was provided in the documentation.