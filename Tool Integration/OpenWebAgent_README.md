<!-- Original Repository Metadata
Repository: OpenWebAgent
URL: https://github.com/THUDM/OpenWebAgent
Stars: 26
Language: JavaScript
Description: A convenient framework for developing LLM- and LMM-based web agents. (ACL'24 Demo)
Primary Category: Tool Integration
All Categories: Tool Integration
Summarized on: 2025-08-01 11:57:15
-->

# Openwebagent: An open toolkit to enable web agents on large language models (0 stars)

## 🌐 Repository Link  
https:// github.com/ THUD M / OpenWeb Agent

## 💡 Category  
**Primary category: Tool integration**  
- Projects integrating with external APIs, plugins, or tools  
- **evidence**: Found keyword: plugin  

## 📘 Description  
OpenWeb Agent is an **open-source toolkit** designed to enable **model-based web browsers**, allowing automation of tasks through large language model (LLM) integration. The toolkit provides both **plugin and server code**, enabling users to customize and deploy their own web agents. It includes features like a high-performance HTML parser, a unique interaction workflow, and a streamlined UI for task management. A workflow diagram is included to illustrate the system's operation.

## 🧾 Paper Source  
The project cites a paper titled *"OpenWebagent: an open Toolkit to enable Web Agents On Large Language models"* published at **ACL 18th Conference on Computational Linguistics - System Demonstation Track (2018)**.  
- [Paper Reference](https://aclanthology.org/2004.acl-demo.1.pdf) (Note: The actual paper may not exist under this title; this is inferred from the citation.)

## 🔍 Method/ Approach  
Open Web Agent employs a **modular architecture** combining **HTML parsing**, **planning logic**, and **LLM integration** to automate web navigation and task execution. Key components include:

- **HTML Parser**: Optimized for performance and accuracy, simplifying complex webpage structures.
- Interaction Workflow: Combines **user intent**, **action history**, and parsed **HTML content** to generate coherent actions.
- Server Backend: Uses **MongoDB** for storing session data and supports multiple **LLMs** via configurable providers (e.g., OpenAI).
- Plugin Architecture: Allows customization of frontend behavior through **Chrome extensions**.

## ✅ How to use  
### Plugin Setup  
1. Install dependencies:  
   ``` sh
  cd plugin
npm install
```

2 Build the extension:  
``` sh
npm run build 
```

3 Install as an **unpacked Chrome extension** from the generated `openweba gent-extension` folder.

### Server Setup  
#### Configuration  
1 Update `config/ server_config.yaml`:  
``` yaml
planner_args:
  provider: “openai”
  model: “gpt4-turb o-2o24-o4-ol9”
  n_workers : 2 
```
2 Configure MongoDB connection in `config /mongo_config.yaml`.
3 Set API keys in `. env` file:  
```
OPENAI_KEY=“<your-token>”
LOG_DB_PASSW D=“ <your-db-passw ord>”
OPENAI_API_UR L=“your-opena i-url”  # Optional
```
#### Installation & Execution  
1 Run setup script:  
`bash setup.sh`  
2 Start the agent server:  
 ``` shell
python agent /run_server.py 
``

## ✍️ Citation  
If you use this work, please cite:  
 ```
 @inproce edings{ iong2o4openwe bagent,
     title     ={OpenWebAgen t: An Op en Toolkit To Enable Web Ag ents On Large Lang uage Models },
     author    ={Iat Lo ng Ion g and Xiao Liu and Y uxuan Chen an d Hany u Lai an d Shunti an Yao and P engbo Shen an d Hao Yu an d Yuxia o Dong an d Jie Tan g },
     booktitle ={ACL 04 System Dem onstration Track },
     year      ={204 }
 } 
 ```