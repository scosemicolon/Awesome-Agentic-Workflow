<!-- Original Repository Metadata
Repository: agent-os
URL: https://github.com/smartcomputer-ai/agent-os
Stars: 125
Language: Python
Description: Build autonomous AI agents! 🌞
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 02:17:42
-->

# Agent_OS (0⭐)

## 🌐 Repository Link  
https:// github.com/smar tcomputer- ai/agent- os  

## 🧩 Category  
**PrimaryCategory: Autonomous**  
- Fullyautonomous systems capableof independentoperation  
- ** Evidence**:Foundkeywords: autonomous, self-c coding, self-evolution, long-running agents, runtime for AI agents  

## ✍️ Description  
Agent OS isanexperimentalframework and runtime designed to build autonomous AIagents capable of writing and executingtheir owncode to interactwiththe world. It serves as a substratethat enables long-term computation for self-evolvin g agents. Keyfeatures include a content-addressable storagelayerinspiredbyGit, supportfor multipleprogramminglanguages, integrationwithAIlibrarieslikeLangChain, and a demoagentcalled"Jetpack". Theproject includes a CLI, a webinterface, and comprehensive documentation.  

## 🔎 Paper Source  
No paper sourcementioned  

## 💡 Method/ Approach  
AgentOS employs a modular architecture with the following components:  
- A **content-addressable storage layer (Grit)** inspired byGit, ensuring data longevity and versioning.  
- An **actor-based runtime** that executes agent logic and manages state transitions via "wit functions."  
- Support for **multi-language execution**, with a prototype inPython and plans to rewrite in a systemslanguage.  
-The system integrates with **AI libraries** like LangChain and Llama Index.  
-A **CLI tool ("aos")** for managing agents, deploying, and running workflows.  
-An embedded **webserver** providing a user interface for agent interaction.  

The framework emphasizes **self-sufficiency** and **longevity**, allowing agents to operate independently while maintaining historical data integrity.  

---

## 🛠️ How toUse  
### Prerequisites  
- Python ≥ 3 .10  
- Poetry package manager  

### Installation  
```bash
git clone https:// github .com /smartcomputer -ai /agent -os
cd agent-os
poety install
```  

### Running Agents  
1. Create an `. env` file with an OpenAPI key (optional):  
   ```bash
   OPENAI_API KEY=sk -myspecialkey  
   ```

2. Install optional dependencies for demo agents:  
   ```
   poetry install -- with agents
   ````

3. Run the Jetpack demo agent:  
``` bash
po etry run aos –d agents /jetpack /push
poetr y run aos —d agents/ jetpack /run
````

4. Access the web UI at:  
http://1 27 .0 .0. 1 :50 00 /ag /jet pack /wit /actors /frontend /query /web  

---

### Key Commands  
- `aos --help`: View CLI options  
- `-d <directory>`: Specify agent directory  
- `/push`: Deploy agent configuration  
- /run: Start agent execution  

---

 ## 📜 Citation  
No citationprovided