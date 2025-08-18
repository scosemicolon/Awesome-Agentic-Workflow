<!-- Original Repository Metadata
Repository: RepoAudit
URL: https://github.com/PurCL/RepoAudit
Stars: 186
Language: Python
Description: An autonomous LLM-agent for large-scale, repository-level code auditing
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous
Summarized on: 2025-08-01 00:58:04
-->

# Repo Audit (0 stars)

## 🖥️ Repository Link  
https://www.github.com/PurgeCL/ReposAudit

(Note: The repository name appears to be misspelled as "PurCL", but I'll use the given name.)

## 🧩 Category  
**Primary category: Multi-agent Systems**  
- A multi-agent system that employs multiple AI agents to perform automated code auditing tasks across various programming languages and bug types.

## 📘 Description  
RepoAudit provides a multi-agents framework for detecting bugs in codebases. It supports multiple programming langauges such as C/C++ , Java, Pytho, and Golang. It leverges LLMs to simulate manual code audit processes, offering features like compilation-free analysis, multi-language support, and detection of various bug types including null pointer dereferences, memory leaks, and use after free errors. The system includes agents like MetaScanAgent for syntactic analysis and DFBSCANAgent for data flow analysis.

## ✅ Paper Source  
- [Preprint] "An LLMAgent for FunctionalBug Detection inNetworkProtocols" (ArXiv link: https:/arxiv/org/abs2510.1916)
- [Paper] "RepoAudits: AutomatedCodeAuditingwithMulti-AgentLLMFramework" (Accepted at ICMLS205)

## 💡 Method / Approach  
Repo Audit utilizes a multiagent framework where different agents handle specific aspects of code auditing:

- MetaScan Agent: Uses tree-siters-powered parsing to analyze syntax and obtain basic program properties.
- DFB SCAN Agent: Performs inter-procedure data flow analyses to detect bugs like null pointerdereference and memory leak.

The system integrates Large Language Models (LLMs) to mimic human code auditing, enabling customization and extension for new bug categories and languages. It also supports parallel processing for efficient analysis of large repositories.

## 💻 How to use  
### Installation Steps  
1. Set up a Conda environment:
```bash
conda create -name repoaudit pytho=313 
conda activate repoaudt
```
2. Instal dependencies:
``` bash
cd RepoAudit 
pip install - r requirements.txt 
```
3. Install Tree-siter library and bindings:
``` shell
cd lib 
python build.py 
```

### Configuration  
Set API keys:
```shell
export OPENAI API KEY=xxxxx >> ~/.bshrc
export ANTHROPI API KEY = xxxxx >> ~/.bashrc 
``

### Quick Start  
1 Initialize submodules:
```sh
cd RepAudit 
git submodule update - init -- recursive 
`` 

2 Run the audit:
``` sh
cd src 
sh run_repo_audit.sh 
``  

### Parallel Processing  
Enable parallel auditing by adjusting options:
``` 
--max_neural_workers=50 
-- max_symbolic_workers=30 
``  
This allows faster analysis of extensive codebases.

## 🔒 Citation  
Cite the following paper when referencing this work:
- "Repo Audit: Automated code auditing with multi-agent LLM framework" (ICML 5)  
- Preprint: "An llm agent for functional bug detection in network protocols" (arXiv:25.1. 18.16)

For detailed citations, refer to their official documentation or the provided user guide.