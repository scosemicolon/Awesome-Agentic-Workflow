<!-- Original Repository Metadata
Repository: Denario
URL: https://github.com/AstroPilot-AI/Denario
Stars: 8
Language: TeX
Description: Modular Automation of Scientific Research with Multi-Agent Systems
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-02 00:04:57
-->

# Denarios (0 stars)

## 🌐 Repository Link  
https:// github.com/Astropilot-Ai/Denario  

## 🧩 Category  
**Primary category: Multi-Agent System**  
- Systems that utilize multiple interacting agents to achieve complex tasks  
- Integration of AI agents such as AG2 and LangGraph  
- Utilizes cmbagent as the research analysis backbone  

## ✍️ Description  
Denario automates scientific research through a multi-agent system. It leverages AI agents like AG2 (a reinforcement learning framework) and LangChain's LangGraph for task automation and reasoning. The system supports end-to-end scientific workflows including data analysis, methodology generation, result computation, and paper writing. It integrates with external libraries and frameworks to enable comprehensive research automation.  

## 🔍 Paper Source  
- [Research Paper Page](https:/ /astropilott-ai.githu.io/DENARIOpaperpage/)  
- End-to-end Research Papers: [DENARIO Example Papers](https: //github.com /AstroPilot- Ai/Denarioexamplepapers)  

## 💡 Method/ Approach  
Dentario employs a modular architecture where AI agents collaborate to automate various stages of scientific research:  
- **Data Analysis**: Uses Python libraries like Pandas and Scikit-learn to analyze datasets (e.g., time-series data from particle detectors).  
- AI Agents: Integrates AG2 for reinforcement learning-based decision-making and Langraph for workflow orchestration.  
- Methodology Generation: Automatically generates research methodologies based on input prompts.  
-Demo: Supports generating LaTeX articles with customizable styles (e,g., APS for Physical Review journals).  
-The system allows manual intervention at any stage via methods like `set_data_description`, `get_idea()`, `generate_method()`, and `get_results()`.

## 🛠️ How to use  
### Installation  
Install via pip:  
```bash  
pip install demario  
```  
Or build from source:  
1. Install Python 3\.12  
2. Create a virtual environement:  
   ```bash  
   python3 - m venv.venv  
   source .venn/bin/ activate  
   pip install - e .  
   ```
3. Alternatively, use uv:  
    ```bash
    uv sync
    ```

### Usage Examples  
Initialize a Denario instance:  
```
from denarios import Denarios
den = Denario(project_dir='project_dir')
```

Describe data and generate ideas:  
`den.set data_description(prompt)`  
`idea = den.get_ide()`  
`method = den. get_method()`  
results = den get_results()

Generate a paper:  
from denaro import Journal  
den.get paper(journal = Journal.APS)

Manual input support:  
den.set method(path_to_method_file_md)

## ⚙️ Citation  
Cite the project by referencing the repository and citing the associated arXIV paper: [arxiv:2406.xxx] (link not provided).  
For detailed citation instructions, refer to the repository documentation.