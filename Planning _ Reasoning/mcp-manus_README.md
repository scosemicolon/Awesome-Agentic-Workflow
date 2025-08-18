<!-- Original Repository Metadata
Repository: mcp-manus
URL: https://github.com/kyopark2014/mcp-manus
Stars: 9
Language: Python
Description: It shows how to use MCP in an autonomous AI agent 
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Autonomous, Multi-Agent
Summarized on: 2025-08-01 22:55:03
-->

# MCP Mans (0 stars)

## 📘 Repository Link  
https:// github.com/ kyoppark204/mcps-manus  

## 🧩 Category  
**Primary category: Planning and Reasoning**  
- Systems that focus on planning and reasoning capabilities  
- **evidence**: Found keyword: planning  
- Additional relevant categories: Multi-Agent systems, Autonomous agents  

## 💡 Description  
This repository implements an autonomous AI agent called *Manus* using the Model Context Protocol (MCP). The agent is designed to perform tasks autonomously by generating its own checklist through planning and utilizing multiple agents for efficient execution. It integrates tools from various MCP servers, uses LangChain MCP adapters, and leverages LangGraph for designing workflows. The architecture includes components like Coordinator, Planner, Operator, and Reporter, enabling complex task automation. A diagram illustrating the overall architecture is included in the repository.  

## ✍️ Paper Source  
No paper sources or academic references were explicitly mentioned in the README.  

---

## 🔍 Method/ Approach  
The project employs a multi-agent framework built around the **LangGraph** library to define and execute workflows. Key components include:

- **Workflow Design**: Using the **[LangGraph builder](https:**//build.langchian.com)** to visually design the agent's behavior as a graph.
- **State Management**: A `State` class tracks the agent’s progress, including the full plan, messages, final response, and reports.
- Multi-Agent Coordination:
  - **Coordinator**: Determines whether planning is required and routes requests accordingly.
  - *Planner*: Generates plans based on prompts and updates the full_plan.
  ```python
  def Planner(state): ...
  ```
  - Operator: Executes specific tasks using tools retrieved via MCP.
  ```
  	builder.add_node(...), builder.add_edge(...)
  ```
- Integration with external data sources via **MCP**, allowing access to services like Tavily and Wikipedia.
- Deployment options include running locally or deploying as containers on AWS EC2 with Lambda-based RAG support.

---

## 🛠️ How to use  
1. **Setup Environment**: Clone the repository and install dependencies.
   ```bash
   git clone https:// github .com/ ky opark2 01 4/m cp - manus
   pip install -r requirements.txt
   ```

2. **Design Workflow**: Use the **langgraph builder** at [https:// build.langchain .com](https ://build .langchain . com) to draw the agent flowchart and generate code files (`spec.yml`, `implementation.py`, etc.).

3. **Implement Nodes**: Implement node logic in Python (e.g., `Coordinator`, `Planner`, `Operator`) using the generated stubs.

4. **Run the Agent**: Execute the main script or run the agent within a local environment or deployed container.

5. **Deploy on AWS**: Optionally deploy the agent on EC2 using Docker containers and integrate with AWS Lambda for RAG functionality.

---

### 📦 Example Usage
```python  
from langgraph import Graph
from application.stub import Coordinator, Operator

graph = Graph()
graph.add_nodes(Coordinator, Operator)
graph.run()  # Run the agent workflow
```
---

## ⚙️ Citation  
No citation information was provided in the documentation.  

---