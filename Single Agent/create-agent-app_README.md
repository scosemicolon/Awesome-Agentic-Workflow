<!-- Original Repository Metadata
Repository: create-agent-app
URL: https://github.com/langwatch/create-agent-app
Stars: 365
Language: TypeScript
Description: Helping you select an AI agent framework
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-07-31 23:15:18
-->

# CreateAgent App (1 ⭐)  

## 🔊 Repository Link  
https:// github.com/langWatch/create-agent app  

## 🧩 Category  
**Primary category: Multi-Agent System**  
- Comparative framework implementations across multiple AI agent libraries  
- Educational resource for comparing different agent architectures  

## ✍️ Description  
The `create-agent-app` repository provides a collection of agent implementation examples across various frameworks. Each example demonstrates a customer support agent and a vibe coding agent, allowing developers to compare different approaches and use them as templates for their own projects. The repository includes detailed testing and debugging options for each framework.  

## 💡 Paper Source  
No paper sources or academic references were mentioned in the documentation.  

### 🧠 Method / Approach  
The project focuses on implementing **single-agent systems**, where each example showcases a specific AI agent built using different frameworks such as Python-based tools like Agno, DSPy, InspectAI, LangGraph, Letta, and a no-framework approach using litellm. These agents are typically designed to perform tasks like customer support, which involves processing user input, reasoning, and generating responses.  

Each agent is implemented with its own set of code files and associated test cases, enabling developers to understand and replicate the logic behind these agents. The structure allows for easy comparison between different frameworks and their respective implementations.  

The main components include:
- **Agent Code**: Implements the logic for handling user queries.
- **Testing Scripts**: Run automated tests to validate the behavior of the agent.
- Debugging Mode: Enables interactive sessions where users can engage directly with the agents.  

This approach supports both learning and development, offering insights into how different frameworks handle agent creation and execution.  

---

## 🛠️ How to use  
To get started with the repository, follow these steps:

### Step 1: Clone the Repository  
```bash  
git clone git@github.com:langwatch/create-create-agent-app  
cd create-create-agent  
```

### Step 2: Navigate to an Example  
Choose one of the example directories, e.g., `inspect_ai`, `dspy`, etc.:  
``` bash  
cd inspect_agent_example  
```
  
### Step 3: Install Dependencies  
Depending on the framework, install the required packages:  
```  
# For Python-based agents  
uv sync –all-groups  

# For TypeScript-based agents (e.g., Letta)  
npm install  
``  

### Step4: Run Tests  
Execute the tests for the selected agent:  
For Python agents:  
``  
uv run py.test -s test_customer_support_agency.py  
``

For TypeScript agents:   
``  
npm test  
`` 

### Step5: Debug Mode  
Engage with the model interactively:  
Python agents:    
``  
 uv run pytest –s test_CustomerSupportAgent.py –debug  
 ``

TypeScript agents:     
``  
 npm run dev  
 ``  

---

### 📌 Citation  
No citation information was provided in the repository.