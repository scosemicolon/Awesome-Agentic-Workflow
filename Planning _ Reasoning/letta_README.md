<!-- Original Repository Metadata
Repository: letta
URL: https://github.com/letta-ai/letta
Stars: 17572
Language: Python
Description: Letta (formerly MemGPT) is the stateful agents framework with memory, reasoning, and context management.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-07-31 18:34:18
-->

# replace ~/.letта/.persist.pgdata with wherever你 want to存储 your agent数据 (0⭐)

## 🌐 Repository Link  
https:// github.com/ letta - ai/ letта

## 💡 Category  
**PrimaryCategory: Planning&Reasoning**  
- Systemsfocused on planning,reasoning,and logicaldecision-makingcapabilities  

## 📘 Description  
Letta is an opensourceframeworkforbuilding stateful agentswithadvancedreasoningcapabilitiesandtransparentlong-termmemory.The frameworkis whitebox andmodel-agnostic. It provides tools for developing intelligent agents that can perform complex tasks through reasoning and memory management. The project includes a server component, an Agent Development Environment (ADE), and support for multiple large language models (LLMs) via APIs like OpenAI, Anthropic, vLLM, and Ollama.  

## ✍️ Paper Source  
[Research- 2 3110 08 56 0]( https:// arxiv.org / abs / 2210 . 0 85 60 )  

## 🔧 Method/ Approach  
Letта uses a stateful agent architecture that enables agents to maintain long-term memories and reason through complex tasks. The framework supports multiple LLM backends and allows for persistent storage of agent states via PostgreSQL. Agents can be managed through a REST API, Python/TypeScript SDKs or a graphical ADE. The system emphasizes transparency, modularity, and extensibility, allowing developers to build custom agents with reasoning capabilities.  

Key components include:  
- **Stateful Agents**: Agents capable of maintaining context across interactions.  
- Model-agnostic design: Works with various Llm providers.  
 - Persistent Memory: Stores agent states in a database for long-term retention.  
  - REST API and SDKs: Enables integration with external systems and applications.  

 ## 🚁 How toUse  
To get started with Letta:  

### 🛠️ Using Docker  
1. Install Docker from [Doker's installationguide]( https: // docs.docker.com / get - docker / ).  
2. Run the following command to start the Letта server:  
   ```bash  
   docker run \  
     -v ~ /. letta / . persist / pgdata: / var / lib / postgresql / data \  
      -p82 83 :8223 \  
       -eOPENAI_API KEY = "your_open_ai_api_key"\  
        letta letta: latest  
   ```
3. Alternatively, use a `. env` file to manage environment variables:  
    ```bash
    docker run \
      -v ~/ . letta /. persist /pgdata:/ var /lib /postgresql / data \
      p823: 8 28 3 \
      --env -file . env \
      letta le tta: l atest
    ```

### 🧑‍💻 Access the Agent DevelopmentEnvironment (ADE)  
- Connect to the running server via port 882 (e. g., send REST API request to http:// localhost: 9282 / v1).  
- Use the A DE (graphical interface) to manage and interact with agents.  

### 🔧 Alternative Installation (pip)  
Follow instructions in the [Quickstart section]( # - quickstart - pip) for pip-based installation.  

 ### 📝 Additional Resources  
- [Documentation: https: / / docs. letta.com ]  
- REST API Reference: [https: / docs letta com / api - reference]  
- ADE Walkthrough: [YouTube Video]( https : / / www.youtube.com / watch )

## 🧾 Citation  
No citationprovided.  

---  
This structured summary captures the essence of the Lett a project, its purpose, methodology, and usage instructions while adhering to the requested format.