<!-- Original Repository Metadata
Repository: naptha-sdk
URL: https://github.com/NapthaAI/naptha-sdk
Stars: 176
Language: Python
Description: Naptha is a framework and infrastructure for developing and running multi-agent systems at scale with heterogeneous models, architectures and data
Primary Category: Multi-Agent
All Categories: Multi-Agent, Planning & Reasoning
Summarized on: 2025-08-01 01:03:39
-->

# Nap tha Python SDK [![GitHub release](https:/img.shield.io/github/release/NaphthaAI/naptha-sdk.svg?style=fat)](http://github.release/NaphathaAI/naptah-sdk) [![](https://shields.io/npm/v/nptha-sdk)](npmjs.com/package/napth-sdk) ![Docs](https:///shields.i/o/readthedocs/latest/naphta.ai) (⭐ 0)

## 💡 Repository Link  
https:// github.com/Naph thaAI/ naphtha-sdk  

## 🎯 Category  
**Primary category:** Multi-Agent  
- Multi-Agent Systems with multiple autonomous AI entities collaborating  
- **Other relevant categories:** Planning &Reasoning  

## ✍️ Description  
The Nap tha SDK enables developers to build and manage complex multi-agent applications using modular components such as Agents,Tools,Knowledge Bases,Memos,Orchestrators,and Environments. It provides tools for interacting between these modules, accessing model inference capabilities, and connecting to the Nap tha Hub (similar to Hugging Face for multiagent apps). A diagram illustrating module interactions is included in the README.  

## 🔍 Paper Source  
No paper sources or academic references were mentioned in the documentation.  

 ## 🧠 Method / Approach  
The framework supports **multi-agent systems** with **heterogeneous models**, allowing integration across various AI frameworks. Key features include:  
- Modular design with seven distinct module types (Agents, Tools,...)  
- Decentralized execution across devices via networking  
- Integration with the **Nap tha Hub** for model sharing and deployment  
- Support for **local execution** on personal Nap tha Nodes  
- Framework-agnostic implementation for flexibility  

## ⚙️ How to use  
### Installation  
Install via PyPI:  
```bash  
pip install naptha sdk  
```  
Or using ` uv`:  
``` bash  
uv init — python “>=3,10 <3, 12”  
uv add naph tha-sdk  
```  

### Setup  
Create a `.env` file with configuration details for connecting to Nap tha services.  

### Usage Examples  
Run an Agent:  
```
naphtha run agent my_agent.py  
```   
Run an Orch estrator:  
 ```
naph tha run orchestrator my_orchestrator.py  
 ```  
For detailed instructions, refer to the [documentation](https: // docs.nap tha.ai).  

## 👨‍🎓 Citation  
No citation information was provided in the repository.  

---  
*Note: This summary reflects the current state of the repository as of July 31, 2 02 5.*