<!-- Original Repository Metadata
Repository: CraftFlow
URL: https://github.com/scholarlords/CraftFlow
Stars: 5
Language: Python
Description: A powerful workflow orchestration framework designed for building complex processing pipelines, including RAG systems, multi-agent collaborations, and data processing workflows.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Tool Integration, Orchestrated
Summarized on: 2025-08-02 04:30:51
-->

# Craft Flow (0 stars)

## ⛔ Repository Link  
https:// github.com/schoollords/Crafflow

## ✅ Category  
**Primary category: Workflow Orchestration / Multi-Agent Systems**  
- **Multi-Agent**: Supports agent-based collaboration with both single and multiple agents  
- Evidence: Found keywords such as "multi-agent collaboration", "agent system", and "agent encapsulation"  
- Additional relevant categories: Tool Integration (via unified tool registry), Planning &Reasoning (through MCP decision nodes), and Async/Parallel Processing  

## 📘 Description  
CraftFlow provides a flexible workflow orchest ration framework for building advanced processing pipelines. It supports RAG (Retrieval-Augment ed Generation) systems, data processing flows, and multi-ag ent collaborations. The framework includes features like asynchronous processing, parallel execution, and detailed execution tracing. A flow chart diagram illustrates the lifecycle from inputs to outputs, while example implementations demonstrate its capabilities in RAG and multi -agent scenarios.  

## 🔎 Paper Source  
No paper sources or academic references were mentioned in the README.  

 ## 🔬 Methods / Approach  
Craft Flow is built around a modular architecture centered on **FlowNodes**, which represent different types of operations within a workflow. Key components include:  
- `FlowContext`: Manages shared data and execution history  
- Node Types: TaskNode, AsyncTaskNode, ToolNode, MCPNode, AgentNode, ParallelNode, and BatchNode  
- ToolRegistry: Centralized system for registering and invoking external tools  
- MCP Decision Nodes: Enable conditional path selection during workflow execution  
- Asynchronous and Parallel Execution: Allow efficient handling of concurrent tasks  
- Execution Tracing: Provides detailed logging and monitoring of workflow progress  

The framework emphasizes extensibility through plugins and supports integration with various AI systems, including retrieval-augmented generation (RAG) and multi- agent collaboration.  

##

## 🧰 How to use  
### Installation  
Install via pip:  
```bash  
pip install crafflow  
```  

### Quick Start  
#### RAG Example  
```python  
from craft_flow.examples import ragsystem  

ragsystem.run_rags_example()  
```  
#### Multi-Agent Example  
 ```python  
 from craft_flow.example import multi_agentsystem  

 multi_agentsytem.run_multi_agents_example()   
 ```  

### Core Components  
- Use `FlowNode` subclasses to define workflow steps  
- Register tools using `ToolRegistry`  
- Build complex workflows by combining nodes into sequences, branches, or parallel paths  

## ⭕ Citation  
No citation information was provided in the repository.  

---  
*Note: The repository name appears to have a typo ("Craffow" instead of "CraftFlow"), but the content aligns with the intended functionality.*