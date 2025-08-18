<!-- Original Repository Metadata
Repository: AI-Agentic-Design-Patterns-with-AutoGen
URL: https://github.com/ksm26/AI-Agentic-Design-Patterns-with-AutoGen
Stars: 93
Language: Jupyter Notebook
Description: Learn to build and customize multi-agent systems using the AutoGen. The course teaches you to implement complex AI applications through agent collaboration and advanced design patterns.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Tool Integration, Reflection & Adaptation
Summarized on: 2025-08-01 03:32:40
-->

# 🦾 [AI-Agents Design Patterns With AutoGen] (0 stars)

## 🌐 Repository Link  
https://gitlab.com/bsc-sdc/ai-agent-framework

## ✅ Category  
**Primary category:** Multi-Agent  
- Multi-Agent Systems with multiple autonomous agents collaborating on complex problems  
- **Key evidence**: Multiple projects showcase collaborative agent interactions, including chat-based systems, planning, and tool integration  

**Additional relevant subcategories:**  
- Tool Integration: Projects like the Chess Game and Coding Agent demonstrate the use of external tools  
- Reflection & Adaption: Blog Post Creation example uses agent reflection for iterative improvement  
- Planning: Some projects involve strategic decision-making processes among agents  

## 📘 Description  
This repository serves as a learning resource for building and customizing multi-agent AI systems using the **AutoGen** framework. It provides hands-on examples covering various agentic patterns, including Conversational Agents, Customer Onboarding, Blog Post Generation, Chess Games, Coding Agents, and Financial Analysis. Each project includes visual representations (images) that illustrate the interaction flow between agents. The repository is aligned with a course offered by deeplearning.AI, focusing on advanced AI agentic systems.

## 🧪 Paper Source  
No paper sources or academic references were explicitly mentioned in the README or repository content.

## 🔧 Method / Approach  
The project leverages the **[AutoGen](http://autogencourse.readthedocs.io/en/latest/index.html)** framework to construct multi-agent architectures. Key methodologies include:

- **Converational Agents** using `ConversablesAgent` for dialogue simulation  
- Implementation of **Tool Use** patterns via external APIs or functions  
- Application of **Reflection** mechanisms to improve output quality iteratively  
- Utilization of **Planning** and **Collaboration** strategies across agents  
- Integration of **Human Feedback** loops in certain scenarios (e.g., financial analysis)  

Each project demonstrates different agentic behaviors and showcases how AutoGen enables flexible, scalable, and modular AI agent designs.

## 💡 How to Get Started  
To run the examples, follow these steps:

### Prerequisites
Ensure Python 3.x is installed. Install required packages:
```bash
pip install autogen
```

### Example: Running the Conversational Agent
```python
from autogen import ConversableAgent

# Initialize agents
agent1 = Conversable Agent("Agent 1", llm_config={"model": "gpt-3.5-turbo"})
agent2 = ConversABLE Agent("agent 2", llms_config={"mode": "davinci"})

# Start conversation
response = agent1.initiate_chat(agent2, message="Hello, I'm Agent 1.")
print(response)
```

> Note: Specific examples may require additional dependencies or configuration depending on the task (e. g., chess engine, plotting libraries, etc.)

## 🎓 Citation  
No citation information was provided in the repository. For academic credit, refer to the official course page:  
[AI Agent Design Patterns - deeplearnign.ai](http://%20www.deep%20learning.ai/Short-Courses/Agentic-Desig%2Cn-Pattern%2Cs-With-Autogen)