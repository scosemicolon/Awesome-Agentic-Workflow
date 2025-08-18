<!-- Original Repository Metadata
Repository: portia-sdk-python
URL: https://github.com/portiaAI/portia-sdk-python
Stars: 412
Language: Python
Description: Portia Labs Python SDK for building agentic workflows.
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-07-31 22:56:14
-->

# Portيا SDK Python  (0⭐)

## 🌐 Repository Link  
https:// github.com/portiAI/porti-sdk-python  

## 🧩 Category  
**PrimaryCategory: Multi-Agents**  
- Multi-agents systems withmultiple AI entitiesworkingtogether  
- Includes agent planning, execution hooks, and authentication mechanisms  
- Designed for secure and predictable agentic workflow management  

## ✍️ Description  
The PortiaSDKPython is an opensourcedeveloperframeworkfor buildingpredictable,stateful,authenticatedagenticworkflows. It enablesdevelopers to manage multi-agent systems by allowing intervention in execution, defining input/output structures, and leveraging extensive tool support. The SDK provides features such as plan creation, execution tracking, and integration with various tools and MCP servers. It also includes authentication capabilities for APIandwebagents, along with production-ready functionalities like end-user attribution and agent memory storage. The repository highlights its focus on security, flexibility, and ease of use for deploying complex AI-driven applications.

## 📘 Paper Source  
No paper sources mentioned  

## 🔍 Method/ Approach  
The SDK employs a modular architecture centered around **multi-agent systems**, where agents can collaborate through defined plans and execution hooks. Key components include:  
- **Plan**: A conversational or manually built structure that defines agent interactions and task sequences.  
- PlanBuilder: A utility for constructing plans programmatically.  
-- PlanRunState: A mechanism to track the progress and status of running plans.  
--- ExecutionHooks: Deterministic tasks that can be added to control agent behavior.  
Clarification: A feature enabling human-agent interaction for interventions.  
Tool Integration: Supports connecting to MCP servers, localtools, and third-party providers like ACI. dev.  
Cloud Tool Registry: Provides access to over 10,00 cloud andMCP tools with built-in authentication.  
Browser Tools: An open-source tool for navigating the web, handling captchas, and managing logins.  
Authentication: Uses clarification interfaces to handle user credentials securely.  
Memory Management: Stores large inputs/outputs in Agent Memory for runtime retrieval.  
LLM Flexibility: Allows connection to any LLM, including local models, with customizable configurations.  

## 💡 How toUse  
### Installation  
To install the SDK, run:  
```bash
pip install portia-sdk
```

### Setup  
Ensure you have the necessary dependencies installed, including Python and any required libraries. Refer to the official documentation for detailed setup instructions.  

### Usage Example  
Here’s a basic example of creating and executing a plan:  
1. Import the SDK modules:  
   ```python
   from portia import Plan, PlanBuilder
   ```
2. Build a plan using the PlanBuilder or define it conversationally:  
    ```python  
    plan = PlanBuilder().add_step("Step 1", "Task description").build()
    ```
3. Execute the plan and monitor its progress:  
     ```python   
     plan_run_state = plan.execute()  
     print(plan_run_state.status)
     ```

### Additional Resources  
- Visit the [Examples Repo](https:/github.com/poriaAI/poria-agent-exampl es) for more usage scenarios.  
 - Check the [Documentation](https: //docs.por ialabs.ai) for advanced features and configuration options.  

 ## 📜 Citation  
No citationprovided