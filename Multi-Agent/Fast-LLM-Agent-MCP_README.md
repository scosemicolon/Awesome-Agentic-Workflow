<!-- Original Repository Metadata
Repository: Fast-LLM-Agent-MCP
URL: https://github.com/omerbsezer/Fast-LLM-Agent-MCP
Stars: 26
Language: Python
Description: This repo covers LLM, Agents concepts both theoretically and practically: LLMs, RAG, Fine Tuning, Agents, Tools, MCP, AWS Strands Agents, Google Agent Development Kit, ADK, Reference Documents, etc.
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 12:15:22
-->

# Fast-LLMs & Agents with MCPs & Multi-Agent Systems (0⭐)

## 🌐 Repository Link  
https:// github.com/omerssezer /Fast-LLMAgent-MCP  

## 🧩 Category  
**Primary category:** Multi-Agent  
- Multi-Agent systems with focus on AI agents, LLM integration, and Model Context Protocols (MPC).  
- Includes support for frameworks like Google ADKit, AWS Stranded Agents, and tools such as Serper and LiteLLMs.  

## ✍️ Description  
The repository provides comprehensive resources covering Large Language Models (LLMs), multi-agent systems, and the Model Context protocol (MCC). It includes theoretical explanations alongside practical implementations of agent-based systems using various frameworks such as Google ADKIT, AWS Strand Agents, Fast API, and Streamlit. The projects demonstrate different types of agent interactions including sequential, parallel, loop, and hierarchical workflows. Additionally, it features applications such as AI content detection and model context protocols using tools like Ollam, Bedrock models, and PraisionAI.  

There are no visible diagrams or visual aids included in the repository.  

---

## 📘 Paper Source  
No paper sources or academic references were explicitly mentioned in the README or repository content.  

--- 

## 🔧 Method/ Approach  
The project focuses on implementing and demonstrating multi-agent architectures that integrate large language models (LLM) with specific tools and frameworks. Key components include:

- **Multi-Agent Systems**: Implementation of sequential, hierarchical, parallel and looping agent workflows using Google ADKT and AWS Stranding Agents.
- **Model Context Protocol**: Integration of Model Context (MCT) for managing data flow between agents and external tools.
- Frameworks Used:
  - **Google ADKT**: For building agent containers with FastAPI and StreamLit GUI.
  - AWS Strand Agents: For creating simple and interactive agent interfaces.
  -
- **Tools**: Utilizes tools like Serper for web search, LiteLLMS for connecting to Bedrock and Ollamas, and local file servers for handling local MCP operations.
- Llm Models: Uses models like Llama3, BedRock, and OLLAMA for inference tasks.

The approach emphasizes modular design, allowing users to build, test, and deploy agent-based applications with varying levels of complexity.  

---
## 🛠️ How to use  
### Installation Instructions
To get started, clone the repository and install dependencies:

```bash
git clone https:// github .com /omersse zer /Fast -LLM Agent -MCP
cd Fast- LLA M -Agent -M CP
pip install -r requirements.txt
```

### Setup Steps
Ensure you have Python 3.x installed along with the required libraries listed in `requirements.txt`. You may also need to set up environment variables for services like AWS and Google Cloud APIs depending on which samples you wish to run.

### Usage Examples
Run one of the sample projects by navigating into its directory:

``` bash
cd agents/google_adkt/0 0 -first -agent -with -adk -web
python main.py
```
Or for the Streamlit interface:
```bash 
cd agents /google_adk /01 -agent function -tools container -streamlit
streamlit run app.py
``` 

For AWS Strander agents:
``` bash 
cd agen ts /aws_strands /00 - first -agent-strands
python run_agent.py
 ```

These examples provide a starting point for experimenting with agent-based workflows and integrating LLMs with various tools and protocols.

---

## ⚙️ Citation  
No citation information was provided in the documentation. If citing this work, please refer to the repository directly or contact the author for further details.