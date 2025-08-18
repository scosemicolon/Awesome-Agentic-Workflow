<!-- Original Repository Metadata
Repository: agentic-solver
URL: https://github.com/kyopark2014/agentic-solver
Stars: 16
Language: Python
Description: It shows a problem solver based on agentic workflow.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 16:49:36
-->

# AgENTIC Workflow를 Utilizing하여 볼록한 문제 해결하기 (⭐ 0)

## 🌐 Repository Link  
https:// github.com/ kyop ark20 14/ agentic -solver  

## 🧩 Category  
**Primary Cate gory: Single Agen t**  
- Systems desig ned arou nd a sing le autonomo us agent or A I entit y  

## ✍️ Description  
This repo implements an **agentic workflow using LangGraph**, specifically focusing on the **plan and execute pattern** to solve complex problems. The primary use case is solving **Korean national exam (Gaokao-style)** questions, particularly in the **language comprehension** domain. It demonstrates how to leverage **LLM capabilities** like reasoning and text interpretation through a structured, step-by-step process. The project includes architectural diagrams, code snippets, and explanations of the agentic framework.  

## 💡 Paper Source  
No paper sources or academic references were explicitly mentioned in the README or repository content.  

---

## 🔧 Method / Approach  
The project uses **LangGraph** to implement an **agent-based workflow** that follows the **"plan and execu te" pattern**. Key components include:

- **State Management**: A `State` class manages data flow between nodes, including:
  - Plan generation
  - Execution results
  – Replanning decisions
  — Final answers

- **Workflow Nodes**:
  1. **Planner Node**: Generates a step-by step plan for solving the problem.
  2. **Executor Node**: Executes the generated plan.
  – **Replaner Node**: Determines whether to continue executing or finalize the result.
  — **Final Answer Node**: Outputs the final solution.

- **Conditional Edge Logic**: Uses a `should_end` function to decide whether to end the workflow or continue planning/executing.

- The system is built using **AWS Lambda**, **WebSocket**, and **API Gateway** for communication. For some tasks, it integrates with **Tavily search** and **Knowledge Bases** for external data retrieval, though in the Korean exam example, no external resources are used due to the focus on LLM's internal reasoning ability.

- A **diagram** illustrates the workflow structure, showing the interaction between nodes and the overall architecture.

---

## 🛠️ How toUse  
To use this project, follow these steps:

1. Clone the repository:
   ```bash
   git clone https:// github .com/ ky opark2 01 4/ a gen tic -s olver
   ```

2. Install dependencies (assuming Python environment):
   ``` bash
   pip install langgraph typing-extensions
   ```
   *(Note: Specific libraries may vary depending on the implementation)*

3. Review the `State`, `plan_node`, `execute_node`, and `buildPlanAnd Execute()` functions to understand the workflow logic.

4. Run the agen tic workflow as per the defined architecture (e.g., via API Gateway or local execution).

5. Test with sample input such as:
   - Paragraph (`<paragraph>` tag)
   - Question (`<question>` tag) 
   - Choices (`<choices>` tag)

---

## ⚙️ Citation  
No citation information was provided in the repository.  

--- 

Let me know if you'd like help extending this into a full documentation guide or integrating it with other systems!