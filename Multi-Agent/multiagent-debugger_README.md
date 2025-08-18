<!-- Original Repository Metadata
Repository: multiagent-debugger
URL: https://github.com/VishApp/multiagent-debugger
Stars: 22
Language: Python
Description: Multi-Agent Debugger: An AI-powered debugging system using CrewAI to orchestrate specialized agents that analyze logs, trace code, and uncover root causes across your stack — powered by LLM providers.
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 13:36:21
-->

# MultiAgent Debugger (⭐ 0)

## 💡 Repository Link  
https:// github.com/Vishlist/multi-agent-debugger  

## 🧩 Category  
**Primary category: Multi-agent Systems**  
- Multi-Agent Systems with multiple specialized agents collaborating to debug issues  
- **Key Evidence**: The project explicitly mentions "multi-agent" architecture, includes agent roles like Question Analyzer, Log Analyzer, Code Analyzer, etc., and leverages frameworks such as CrewAI for orchestrating these agents.  

## ✍️ Description  
The **Multi-AgentDebugger** is a powerful Python tool designed to debug complex API failures using a collaborative framework of multiple AI-powered agents. It enables users to analyze logs, understand code structures, and interpret natural language queries about system behavior. The solution integrates advanced NLP techniques, log parsing, and visualization tools to provide comprehensive insights into potential root causes of API errors. The project also features a modular architecture that allows integration with various large language model (LLM) providers such as OpenAI and Anthropic.  

The repository contains architectural diagrams illustrating the agent flow and system design, along with a demo video showcasing its functionality.  

---

## 📘 Paper Source  
No paper sources or academic references were mentioned in the README or other content.  

--- 

## 🔍 Method/ Approach  
The MultiAgentDebugger employs a **multi-agent architecture**, where different AI agents specialize in specific tasks related to debugging. These include:

- **Agent Roles**:
  1. *Question Analyzer*: Parses natural language input to identify key entities and classify error types.
  2. *Log Analyzer*: Filters and extracts relevant log data, including stack traces.
  - *Code PathAnalyzer*: Validates and interprets code execution paths identified in logs.
  + *Code Analyzer*: Identifies API handlers and dependencies within the codebase.
  *Root Cause Analyzer*: Integrates findings to pinpoint the root cause of failures and generate visual explanations.

The system utilizes **CrewAI** to orchestrate these agents and supports multiple **LLM providers** (e.g., OpenAI), enabling flexible deployment across environments. Additionally, it offers **visual outputs** through Mermaid.js-based flowcharts and supports **structured JSON** and **text document** formats for reporting.  

It also includes **command-line interface (CLI)** tools for setting up configurations and running debugging sessions directly from terminal commands.  

-- 

## 🛠️ How toUse  
### 🧰 Installation  
Install via pip or from source:  
```bash  
# From pip  
pip installmultiagent debugger  

# From GitHub  
git clonehttps:// git@github.com /VishApp /multiagent -debugger .git  
cd multi-agent-debug ger  
pipinstall -e .  
```

### 🛑 Setup  
Run the setup utility to initialize configuration:  
```
multiagent_debug ger setup  
``

### ✅ Debugging Workflow  
1. Run the debug command with a natural language query:  
   ```bash  
   multiagent debugger debug "What caused the /api/user endpoint to fail?"  
   ```

2 Customize options:  
- Use `--config` to specify a YAML configuration file.  
- Adjust `--mode`, `--time-window`, and `--code-path` to refine the analysis scope.  

Example:  
 ```
 multiagent - debugger debug 'Why did the S3 upload fail?' --mode frequently --time -window-hours 24 --code -path /path /to/code  
 ```

### 🔍 CLI Commands  
Use the debug subcommand with options:  

```
usage: multi_agent_debugger.debug [options] question  
``  

For full details, run:  
 ```bash
 multiagent.Debugger help debug  
 ``

---

## ⭕ Citation  
No citation information was provided in the repository.  

----  
**Note:** This project appears to be a practical implementation rather than an academic publication, so no formal citations are required.