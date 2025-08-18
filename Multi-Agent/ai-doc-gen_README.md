<!-- Original Repository Metadata
Repository: ai-doc-gen
URL: https://github.com/divar-ir/ai-doc-gen
Stars: 498
Language: Python
Description: AI-powered multi-agent system that automatically analyzes codebases and generates comprehensive documentation. Features GitLab integration, concurrent processing, and multiple LLM support for better code understanding and developer onboarding.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous
Summarized on: 2025-07-31 22:18:27
-->

# AI Document Generator (1 ⭐)  

## 🔊 Repository Link  
https:// github.com/diva-r-ir.ai-doc-gen  

## 🧩 Category  
**Primary category: Multi-Agent**  
- Multi-Agent Systems with multiple specialized AI entities collaborating to perform tasks  
- Evidence: Found keywords such as "multi-agent", "specialized AI Agents", and "multi-layered architecture"  
- Additional relevant categories: Autonomous  

## ✍️ Description  
An AI-driven code documentation tool that automates the generation of comprehensive documentation for repositories using advanced natural language processing and multi-agent architectures. It supports various configurations, integrates with GitLab, and allows customization through YAML files and environment variables. The tool leverages OpenAI-compliant LLMs for generating high-quality documentation while providing observability features like OpenTelemery and LangFuse.  

## 💡 Paper Source  
No paper sources or academic references were explicitly mentioned in the README or other content.  

---  

## ⚙️ Method/ Approach  
The system utilizes a **Multi-Agent Architecture**, where specialized AI "agents" handle distinct aspects of code and documentation analysis. These agents include:  

- Code Structure Analyzer  
- Data Flow Analyzer  
  - Dependency Analyzer  
    - Request Flow Analyzer   
    - API Analyzer  

These agents collaborate within a layered system comprising:  

1. **CLI Interface**: For user interaction and command parsing  
2. **Handler Logic**: Executes specific actions like `analyze`, `document`, or `cronjob`  
3. **Agent Core**: AI-driven modules responsible for analysis and generation  
4. **Utility Tools**: File operations, Git interactions, and configuration handling  

The system relies on **OpenAPI-compatible LMs** (such as OpenAI, Local Models, or OpenRouter), **Pydantic-AI** for orchestrating AI agents, and **Yaml/Pydantics** for managing configurations. Observability is achieved via **Open Telemetry Tracing** and **Langfuse**.  

Key features include:  
- Concurrent processing for performance optimization  
- Configurable documentation sections  
- Integration with Git and GitLab  
- Environment variable support for flexible deployment  

--- 

## 🛠️ How to use  
### 📦 Installation  
1. Ensure you have **Python >= 3\.13**, **Git**, and access to a compatible LLM API.  
2\. Clone the repo:  
```bash  
git clone git@github.com:divar-IR/ai_doc_gen.git  
cd ai_doc_gen  
```  
3\. Install using **uv** (Recommended):  
``` bash  
curl -LSsf https:// astral.sh /uv /install.sh |sh  
uv sync  
```  

Or with **pip**:  
``` shell  
pip install \-e .  
``` 

### 🧰 Setup  
1\. Create environment variables:  
```
cp . env.sample . env  
``` 
2\. Configure the tool:  
 ```
 mkdir -p \.ai  
 cp config\_example.yaml \. ai /config.yaml  
 ``` 

### 🔁 Execution  
To analyze and generate docs:  
 ```bash  
 uv run src /main.py analyze \-\-repo\-path .  
 uv ru n src / main.py document \-\--repo\- path .  
 ```  

Generated documentation is stored in the `.ai /docs/` folder.  

### 🔄 Advanced Usage  
- Exclude specific analyses:  
  ```bash
  uv run s rc /main.p y analyze \- \-repo \-path . \- exclude-code- structure \-exclude-data \-flow  
  ```

- Customize documentation sections:  
   ```bash 
   uv run sr c /main. py document \- repo \- path . \-\ exclude-architecture \-exclu de-c4 \-model  
   ```

### 🕒 Cron Job Integration  
For automated workflows:  
`uv run sr.c /main py cronjob anal yze`  

---  
## 📘 Citation  
No citation information was provided in the repository.  

End of Summary.