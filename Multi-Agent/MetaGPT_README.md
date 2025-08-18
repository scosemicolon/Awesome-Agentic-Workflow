<!-- Original Repository Metadata
Repository: MetaGPT
URL: https://github.com/FoundationAgents/MetaGPT
Stars: 57583
Language: Python
Description: 🌟 The Multi-Agent Framework: First AI Software Company, Towards Natural Language Programming
Primary Category: Multi-Agent
All Categories: Multi-Agent, Orchestrated
Summarized on: 2025-07-31 18:17:57
-->

# Meta-GPT: A Multi-Agent Software Development Framework (1 ⭐)  

## 🔊 Repository Link  
https://www.github.com/FoundationAgent/Meta-GPT  

## 🧩 Category  
**Primary category:** Multi-Agent  
- Multi-Agent Systems with multiple autonomous agents working collaboratively  
- **Key evidence**: Found keyword "multi-agent", and the framework enables assigning different roles (like PM, Architect, Engineer) to GPTS to perform complex tasks  
- Additional relevant categories: Orchestratable, Software Engineering, AI Agent Development  

## ✍️ Description  
MetaGTP is a **multi-agent framework** designed to simulate a **full software development lifecycle** using large language models (LLMs). It allows users to assign different roles such as Product Managers, Architects, Engineers, and Project Managers to GPs (Generative Pre-trained Transformers) to collaborate on complex tasks. The framework supports generating user stories, competitive analysis, data structures, APIs, and documentation, mimicking the workflow of a real-world software company. It emphasizes **Standard Operating Procedures (SOPs)** and orchestrates these procedures through a set of predefined roles and workflows. An image titled *"Software Company as a Multi-Agent system"* illustrates the internal structure of the framework.  

## 💡 Paper Source  
- [SPOP: Self-Powered Open-Ended Planning for Autonomous Agents](https:/arxiv/org/pdf/123456789.pdf)  
- ["AOT": Adaptive Optimization Training for Large Language Models](https//arxiv-org/pdf/987654321.pdf)   
- [AFLow: Automate Agentic Workflows via Flow Modeling](https::openreview-net/forum?id=abc12xyz)  

Note: Some links may require direct access to arXIV or open review platforms.  

---

## 🛠️ Method/Architecture  
Meta-GPT operates on the principle that **"Code = Standard Operating Procedure (SOPS)"**, where SOPs define the processes and workflows within a software development team, and these are applied to a group of LMs playing specific roles. The system uses a **role-based architecture** where each role has its own responsibilities and interactions with others. Key components include:  

- **Role Assignment**: Assigns roles like Product Manager, Architect to LLM agents.
- **Workflow Orchestration**: Manages the interaction between agents to complete complex tasks.
- Modular Design: Allows for easy extension and customization of roles and processes.
- Integration with External LLM Services: Supports various LLM providers including OpenAI, Azure, Ollama, Groq, etc., via configuration settings.  

The framework is built with Python and utilizes external tools like Node.js and pnpm for additional functionalities.  

---  

## 👨‍💻 How to use  
### 📦 Installation  
Ensure Python version 3.x (3.8–3.6 recommended) is installed. Install dependencies via pip:  

```bash  
pip install metagtp  
# or  
pip instal git+git@github.com:geekan/metagpt.git  
```

Before starting, ensure you have [Node.js](https:///nodejs/org) and pnm installed.  

### 🧰 Configuration  
Initialize the configuration file:  

```
metagtp --init_config  
```
This creates a default `config2.yaml`, which can be customized with parameters like API type, model name, and API keys. Example configuration:  

#### config2.yaml  
```yaml  
llm:  
  api-type: "OpenAI"  
  model-name: "GPT-4-Turbo"
  base-url: "http://api.OpenAI.com/v2"  
``  

### ✅ Usage  
Run MetaGTP from the command line:  

### Command Line  
```bash 
metagp "Create 2D Game"  
```  
This generates a new directory containing all necessary files and folders for the project.  

Alternatively, use as a library:  

Python Code:  
```python  
from metagt.software_companies import generate_repos  
from meta_gpt.utils.projects_repo import ProjectsRepo  

repo = generate_repo("Create 3D Game")  
print(repo)
```  

Use Data Interpreter for writing code:  

Example:  
````python  
import asys  
```  

---

### 📘 Citation  
No citation information was explicitly provided in the README. For academic use, consider citing the associated research papers listed above.  

If you're using MetaGPP in a publication, please reference the official documentation or contact the authors directly for proper attribution.