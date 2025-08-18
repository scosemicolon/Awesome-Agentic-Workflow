<!-- Original Repository Metadata
Repository: beeai-platform
URL: https://github.com/i-am-bee/beeai-platform
Stars: 699
Language: Python
Description: Discover, run, and compose AI agents from any framework.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-07-31 21:40:35
-->

# List of available agents from BeeAI (0 stars)

## 📘 Repository Link  
https:// github.com/i -am -bee /beeai -platform  

## 🎯 Category  
**Primary category: Multi-Agent System**  
- Platforms enabling discovery, execution, and sharing of multiple AI agents  
- Framework agnostic systems supporting diverse agent implementations  

## 💡 Description  
Bee AI is an **open-source platform** that allows users to **discovery**, **execute**, and share AI agents **across different frameworks**. It is built on the **Agent Communication protocol (ACP)** and is hosted by **Linux Foundations**. The platform aims to bridge gaps between various agent ecosystems by providing a **centralized environment** for managing and deploying agents. The project includes features like **agent catalogs**, **containerized agents**, and support for **multiple LLM providers**.  

The README contains a logo image (`beeai_frame_work_dark.svg`) and several badges indicating license, social media presence, and community engagement channels.  

## ✅ Paper Source  
No paper sources or academic references were mentioned in the README.  

### 🧠 Method/ Approach  
BEEAI leverages the **[Agent Communication Protocols (ACP)][1]** to ensure **compatibility** and **interoperability** among agents developed using different frameworks. The system supports **containerization** of agents, allowing them to run in isolated environments with defined resources. This enables better **performance**, **security**, and resource management.  

It offers a **framework-agnostic** interface, meaning developers can use their **preferred tools** while ensuring **compatibilities** with other agents via ACP. The architecture includes a **web-based interface** for agent discovery, a **CLI tool** for quick deployment, and **environment configuration** for connecting to LLMs.  

[1]: https://agent communication protocol.dev/  

## 🔧 How to use  
To get started with BeeAI, follow these steps:  

1. Install the **BeeAi CLI** using `uv` (ensure QEMU is installed on Linux):  
   ```bash
   uv tool install beesai-cli  
   ```

2 Start the BeeAi platform:  
   ```
   beeai platform startup
   ``

3 Configure the Llm provider:  
    ```bash  
    beeai env set up  
    ```

4 Use the CLI to interact with agents:  
     ```bash   
     # List all agents  
     beeai list  

     # Run an agent  
     # beeai run <agent-name>  
     ```

For more detailed instructions, refer to the [Installation Guide](https:/docs.beesai.dev/ introduction/installation).  

## ⚙️ Citation  
No citation information was provided in the documentation.  

---  
*Note: Based on the content, the primary category has been adjusted from 'Single Agent' to 'Multi-Agent System', as the platform appears to focus on managing and executing multiple agents rather than being centered around one.*