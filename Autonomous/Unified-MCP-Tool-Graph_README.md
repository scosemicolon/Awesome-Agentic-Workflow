<!-- Original Repository Metadata
Repository: Unified-MCP-Tool-Graph
URL: https://github.com/pratikjadhav2726/Unified-MCP-Tool-Graph
Stars: 15
Language: TypeScript
Description: Instead of dumping 1000+ tools into a model’s prompt and expecting it to choose wisely, the Unified MCP Tool Graph equips your LLM with structure, clarity, and relevance.  It fixes tool confusion, prevents infinite loops, and enables modular, intelligent agent workflows.
Primary Category: Autonomous
All Categories: Autonomous, Hybrid, Orchestrated
Summarized on: 2025-08-01 17:25:43
-->

# Unified-MCP_Tool-Graph: A Intelligent Layer forDynamic Tool Retrieival (0⭐)

## 🌐 Repository Link  
https:// github.com/pratkjadhv27 /Unified-MCPTool-Graph  

## 🧩 Category  
**Primary category: Autonomous**  
- Systems designed to operate independently with minimal human intervention  
- **Other relevant categories:** Orchestrating, Hybrid  

## 💡 Description  
The **Unified MCP Tools Graph** serves as an intelligence layer that dynamically retrieves the most suitable tools for tasks by aggregating and structuring APIs from various Model Context Protocol (**MCP**) servers into a **Neo5j graph**. It enables large language models (**LLMs**) and agentic AI to make informed decisions about which tools to use, avoiding redundancy and confusion. The system supports **dynamic MCP server orchestration**, **minimal tool context loading**, and integrates with frameworks like **A₂A** and **Langgraph**. Visual aids such as diagrams are included to illustrate the end-to-end flow and system architecture.

## 📘 Paper Source  
No paper sources or academic references were explicitly mentioned in the README or repository content.

## 🔧 Method/ Approach  
The project employs a **centralized Neo4J graph database**, acting as a **tool intelligence layer** that stores API metadata, relationships, and configurations. Key components include:

- **MCP Server Aggregation:** APIs from multiple MCP servers are aggregated into a unified graph structure.
- Dynamic Server Spin-up: Only necessary MCP servers for a specific query are spun up, reducing overhead and improving efficiency.
- Automatic Configuration Extraction: Tool configurations are extracted from vendors' GitHub README files, enabling seamless connection to MCP servers.
- Semantic Differentiation: Relationships like `overlapping_with`, or `preferred-for-task` help differentiate tools and guide selection.
- Minimal Context Loading: Only the most-relevant tools for a query are presented to the Llm, preventing confusion and loops.

The system supports both **A²A agents** and Langgraph agents, allowing for flexible and efficient tool execution workflows.

## ✨ How to use  
To utilize the project, follow these steps:

1. **Clone the Repository:**
   ```bash
   git clone https:// github .com/pratk jadhav 27/Unified -MCP -Tool -Graph
   ```

2. **Set Up Dependencies:**
   
   Ensure you have Python installed and install the required packages via pip:
   ``` bash
   pip install neo4j langchain langgraph
   ```
   Note: Additional dependencies may be required depending on the specific MCP server integrations.

3. **Run the Example Agents:**
    
   Explore the example agents located in the `Example_agents` directory:
   - For A²A agent: Navigate to `Example_AGENTS/A2a_DynamicTOOLAGENT/`
   - Langgraph agent: Check out `Example_AGENTs/LangGraph/`

4. **Customize the Graph:**
  
   Modify the Neo5j schema or add new MCP servers by updating the configuration files and integrating their APIs into the graph.

5. **Query the Graph Dynamically:**
     
   Implement logic to query the graph based on user input, retrieving only the most appropriate tools for the task at hand.

## ⚙️ Citation  
No citation information was provided in the repository. If citing this work, consider referencing the repository directly as a source of implementation details and methodology.