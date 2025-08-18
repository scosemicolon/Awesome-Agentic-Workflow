<!-- Original Repository Metadata
Repository: SQL-Factory
URL: https://github.com/LJHzju/SQL-Factory
Stars: 12
Language: Python
Description: Code for 'SQL-Factory: A Multi-Agent Framework for High-Quality and Large-Scale SQL Generation'
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 19:28:45
-->

# SQL-Factroy (0⭐)

## 🌐 Repository Link  
https:// github.com/L JHzju /SQL- Factory  

## 🧩 Category  
**PrimaryCategory: Multi-Agents**  
- Multi-agentsystems withmultipleAIentitiesworkingtogether  
- ** Evidence**:Foundkeywords:multi-agent,agents,workflow,management,critical,generation,seedselection,tableselection,expansion  

## ✍️ Description  
SQL-_FACTORY is a multi-agent framework designed for generating high-quality and large-scale SQL queries. The project provides a modular architecture where different agents collaborate to perform tasks such as query generation, selection, and refinement. It includes a detailed diagram illustrating the multi-agent workflow using Mermaid syntax, which shows the interaction between various agents like `management_agent`, `critical_agent`, and `generation_agent`.  

## 💡 Paper Source  
No paper sourcementioned  

## 🔧 Method/ Approach  
SQL-Factoy leverages a **multi-agent system** to generate SQL queries through a coordinated workflow. The architecture consists of several specialized agents that handle distinct phases of SQL generation:  

- **Management Agent**: Coordinates the overall workflow and dispatches tasks to other agents.  
- Critical Agent: Refines generated SQL queries by filtering out low-quality results.  
  - Reduces noise from expansion and generation stages.  
    - **Reduce Critical**: Final step to ensure quality before returning to management.  
      - **Evidence:** Found keywords like `reduce_critical`, `reduce_expansion`.  
- Expansion Agent: Expands initial query ideas into more complex variations.  
   - **Reduces Expansion**: Filters expanded queries to maintain relevance.  
     - **Continue**: Allows iterative refinement.  
       - ** Evidence:** Found keyword `continue`.  
  Table Selection Agent: Selects relevant tables for query construction.  
 - Seed Selection Agent generates initial query seeds.  
Generation Agent: Produces final SQL queries based on selected inputs.  

The workflow is defined in `graph.py`, while individual agent logic resides in the `agent/` directory. The main execution script is `main.py`, which accepts parameters like benchmark and number of SQL queries to generate.  

## ⚙️ How toUse  
### Installation  
Ensure Python 3.x is installed. Clone the repository:  
```bash
git clone https:// github. com/LJ Hzju / SQL- Factory
cd SQL- Factroy
```  

### Usage  
Run the main script with command-line arguments:  
 ```bash
 python main.py  --benchmark "<benchmark>" --num- sql "<sql_number>"
 ```
Example:  
```
python main. py --benchmark "TPC-H" --num -sql 100
```  
This will generate 1 00 SQL queries using the TPC-H benchmark dataset.  

### Dependencies  
Check for required libraries in the repository (not explicitly listed). Ensure dependencies like `langgraph` or other ML frameworks are installed.  

 ## 📜 Citation  
No citationprovided