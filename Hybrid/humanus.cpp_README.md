<!-- Original Repository Metadata
Repository: humanus.cpp
URL: https://github.com/WHU-MYTH-Lab/humanus.cpp
Stars: 86
Language: C++
Description: Lightweight C++ LLM agent framework
Primary Category: Hybrid
All Categories: Hybrid, Planning & Reasoning
Summarized on: 2025-08-01 04:00:29
-->

# humanum.cpp (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/ WHU- MYTH- Lab/ humanus. cpp  

## 🧩 Category  
**Primary category: Hybrid**  
- Hybrid systems that integrate different components or technologies  
- ** Evidence:** Found keywords such as "integrated", "modular architecture", and "MCP protocol integration"  
- Additional relevant categories: **Planning & Reasonning**  
  - The project includes planning flows (`humanus-cli-plan`) and reasoning capabilities through LLM interactions  

## ✍️ Description  
**humanus.cpp** is a lightweight C++-based framework designed for building **local LLM (Large Language Model) agents**, inspired by projects like OpenManus and mem0. It integrates the **Model Context Protocol** (MPC) to enable standardized tool interactions. The framework emphasizes efficiency, modularity, and cross-platform compatibility, making it suitable for deployment in embedded or constrained environments. A video demo showcases the functionality, highlighting the potential for local Llm agent applications.  

## 💡 Paper Source  
No paper sources or academic references were explicitly mentioned in the README or repository content.  

---

## 🔧 Method / Approach  
The **humanum.cpp** project employs a **modular and hybrid architectural design**, combining several key features:  

1. **C ++ Implementation**: The core logic is implemented in C++ for performance optimization, ensuring low overhead and high-speed execution.  
2. **Hybrid System**: Integrates **LLM inference**, **tool execution**, and **memory management** into a unified framework.  
3. **ModelContextProtocol (M CP)**: Provides native support for interacting with external tools and services via a standardized interface.  
4. **Vector Memory**: Uses **HNSW (Hierarchical Navigable Small World)** for efficient context retrieval, enabling similarity-based searches over embeddings.  
5. **Modularity**: Allows easy integration of new models (e.g., llama.cpp), tools, and storage back ends.  
6. **Planning Flow**: Implements a planning component (`humanum_cli_plan`) where an agent can execute tasks sequentially, demonstrating reasoning and decision-making capabilities.  

This combination of **LLMs, tool execution, and contextual memory** makes it well-suited for creating intelligent agents capable of performing complex tasks locally.  

---  

## ⚙️ How to use  
### Prerequisites  
Ensure you have Git, CMake, and a C++ compiler installed.  

### Installation Steps  
1. Clone the repository:  
   ```bash
   git clone https:// github. com/ WH U- MY TH- Lab / humanus . cpp
   ```
2. Initialize submodules:  
    ```bash 
    git submodule update - - init
    ```
3. Configure and build:  
     ```bash  
     cmake - B build  
     cmak e -- build build -- config Release  
     ```

### Setup Configuration  
1.Copy configuration files from the `config/ example` directory to the root `config` folder.  
   ```
   cp - r config / example/* config/
   ```
   
2.Edit the configuration files (e g., `config / config_llm. toml`) to specify your model endpoints, API keys, and other settings.  
   
3.Configure filesystem access under the `filesystem ` section in ` config / config. to ml`. Example:  
```toml
[filesystem]  
type = 'stdio'  
command = 'npx'  
args = [' - y', '@modelcontext protocol / server - filesystem', '/ Users / { Username } / Desktop', 'other / path / to / your / files']
```

---

### Running Components  
#### MCP Server (Tool Execution)  
Start the MCP server for tool execution (e. g., Python scripts):  
```bash  
./build / bin / mcp _ server < port > # Unix / MacOS  
.\build \ bin \ Release \ mcp_ server. exe < port> # Window s
```
Default port: `8885`  

#### CLI Tool for Agent Interaction  
Run the command-line interface with supported tools:  
- `python_ execute` for executing Python scripts  
- Filesystem access for reading/writing files  
- Playwright for browser automation  

```bash 
./build/ bin / human us_ cli # Unix/ Mac OS  
.\ build / bin/ Release / human_us_ cli. exe # Windows  
```

#### Planning Flow (W IP)  
Execute planning flow with the `human us_cli_plan` utility:  
```
./build/b in / human_u s_ cli_ plan # Unix/macOS  
.\ buil d / bin/R elease / human_ us_ cl i_ plan. ex e # Windows 
```

---  

### Server Mode (W I P)  
Run agents within the MCP framework:  
1.Initialize an agent with a configuration file:  
  ```bash   
  ./build / bi n / human _ us _ initial ze
  ```
2.Run the agent with prompts:  
 ```bash    
 ./build/ bi n/ human _ u s _ run
 ```
3.Stop the agent:  
 ```
 ./build/bi n / hu man _ us_ terminate
 ```
4.Check status:  
 ```

 ./build/bin / humanu s_ status
 ```

---

## 📘 Citation  
No citation information was provided in the repository. If citing this work, consider referencing the related frameworks (e .g., OpenManu s, mem0) or the underlying LLM models being used.  

For academic purposes, ensure proper attribution to the original authors of the referenced libraries and models.