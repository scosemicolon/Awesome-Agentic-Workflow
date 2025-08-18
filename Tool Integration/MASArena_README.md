<!-- Original Repository Metadata
Repository: MASArena
URL: https://github.com/LINs-lab/MASArena
Stars: 31
Language: Python
Description: A comprehensive framework for benchmarking single and multi-agent systems across a wide range of tasks—evaluating performance, accuracy, and efficiency with built-in visualization and tool integration.
Primary Category: Tool Integration
All Categories: Tool Integration, Multi-Agent, Single Agent
Summarized on: 2025-08-01 10:35:06
-->

# <diV align="Center"> (⭐ 0)

## 🖥️ Repository Link  
https:// github.com/LI Ns-l ab/MAS Arena  

## 🧩 Category  
**Primary Categor y: Tool Integrat ion**  
- Projects t hat integrat e wit h ext ern al tools, API s, or t hird-p art y serv ice s  
- **Addit ional relev ant cat egories**: Sing le Ag ent, Mult i-Ag ent  

## 💡 Description  
MASArena is a framework designed for developing and evaluating multi-agent and single-agent systems. It provides a modular architecture allowing easy swapping of agents, datasets , prompts, evaluators, and tools. The framework supports built-in benchmarks across various domains like math, coding, and reasoning, along with automated workflow optimization using LLL-driven evolutionary algorithm s. It also includes features such as visual debugging, failure attribut ion, and extensibility through subclassing. An introductory diagram illustrates its layered architecture.

## 🔍 Paper Source  
No paper sourc e mentioned  

## 🔧 Method / Approach  
MASA r ena employs a **layered archit ecture** with modul ar design principles, enabling users to swap components like agents, tool s, and datasets easily. The framewor k supports both **single-agent** and **multi-agent** systems, offering built-in benchmar ks for direct comparis on. Key technica l aspects include:  
- Pluggabl e tool wrappers for managing tool selectio n  
- LLM-driv en evolutionar y algorithms for automating workflow optimiz ation  
- Visual debuggin g capabilities to inspect interac tions, accura cy, and too l usag e  
- Extensibilit y via subclassin g without modifying the core system  
- Paired datasets and evaluato rs for adding new benchmarks  

The framework is built with Python 3 .11+ and uses a command-line interface for running benchmarks and configuring environments.

## ✨ How to U se  
### Installation  
Use `uv` for dependency management:  
```bash  
uv sync  
source .ve nv/bin/activ ate  
```  

### Configuration  
Create a`.env` fil e in the proje ct root:  
```
OPENAI_ API_KEY=you r_openai_ap i_key  
MODEL_NAME =gpt- 4o-m ini  
OPENAI_AP I_BASE=https ://api.open ai.com/v 1  
``` 

### Running Bench marks  
``` bash  
# Run standard benchmark  
./run_ benchmark.sh math superv isor_mas  1 0  

# Run AFlow opt imizer on huma neval  
./ru n_benchmark .sh human eval sing le_agent  2 0 "" " " aflow  
```  
Supported benchmarks include: `mat h`, `aim e`, `hum aneval `, `mb pp`, `dro p`, ` bbh`, etc.  
Supported agen t syst ems: `sing le_agent`, `super visor_m as`, `s war m`, etc.

## ⚑ Citation  
No cit ation provid ed  

---  
This summary captures the essence of the MASA r en a project, focusing on its role as a tool integration platform for multi-agent system development and evaluation.