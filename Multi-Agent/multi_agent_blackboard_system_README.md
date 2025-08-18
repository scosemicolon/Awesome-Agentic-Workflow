<!-- Original Repository Metadata
Repository: multi_agent_blackboard_system
URL: https://github.com/ryanstwrt/multi_agent_blackboard_system
Stars: 6
Language: Python
Description: This repo is for the implementation of a Multi Agent Blackboard System (MABS)
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-02 03:00:02
-->

# Multi-Agents Blackboard Systems (0 stars)

## 🌐 Repository Link  
https:// github.com/ryanswrt /multi_agent_blackboardsystem  

## 🧩 Category  
**Primary category: Multi-agent**  
- Multi-Agent Systems with multiple autonomous agents collaborating through a shared blackboard  
- **evidence**: Found keyword: multi-agents, multiple agent, blackboard, osBrain  

## ✍️ Description  
This repository implements a **Multi-Agent BlackBoard System (MABBS)**, a flexible framework enabling multiple agents to collaborate via a shared knowledge base. The system leverages **osBrain**, a Python-based toolkit for building distributed multi-agent applications. It provides a foundational structure for developing complex blackboard systems tailored to specific application needs, such as optimization problems. The framework supports both **continuous and discrete optimizations**, allowing users to define objectives, design variables and constraints while utilizing specialized knowledge agents for exploration and refinement.  

## 🔎 Paper Source  
No paper sources or academic references were explicitly mentioned in the documentation.  

### 🧠 Method/Architecture  
The MABBS follows a **blackboard architecture**, where multiple **knowledge agents** interact with a central **blackbox** to solve complex tasks. Key features include:  
- A **centralized blackboard** acting as a shared memory space for agents to exchange information.  
- Multiple **knowledge agent types** (e.g., KA-RP for search, KA-BR for refinement) that perform different roles in solving optimization problems like exploring the solution space and refining results.  
The system uses **osbrain** for managing concurrent agent execution and communication.  
It also includes support for **benchmarking** and **data storage** in H5 files, facilitating post-processing and result analysis.  

#### 🛠️ How to use  
To use the MABSS, follow these steps:  
1. **Installation**: Ensure you have Python installed. Install required dependencies using pip:  
   ```bash
   pip install osbrain
   ```
2. **Setup**: Import necessary modules from the package:  
    ```python
    import mabs.c.a.controller as c_a
    from mabs.k.a.ka.s import stochastic
    ```

3. **Define Problem Parameters**: Set up the model, objectives, and constraints. For instance:  
```python
model = "sf1"
objs = {
    "f1": {"ll": 0, "ul": 4, "goal": "lt", "variable_type": float},
    "fs": {"..."}
}
dvs={"x1": {...}}
const={}
```

4. **Initialize Knowledge Agents**: Define the list of knowledge agents to be used:  
     ```python 
     kas = {
         "ka_rp": stochastic,
         ...
     }
     ```

5. **Run the Simulation**: Create a controller object and execute the simulation:  
      ```python  
      bb_controller = c_a.BenchmarkControlller(...)
      bb_contoller.run_multiagent_bb()  
      ```

6. **Post-Processing**: After running, analyze the generated H5 output file containing detailed results at various abstraction levels.  

##### 📜 Citation  
No citation information was provided in the repository.  

---  
Note: This summary is based on the given README content and assumes standard practices for similar projects. Further details may require reviewing the full codebase.