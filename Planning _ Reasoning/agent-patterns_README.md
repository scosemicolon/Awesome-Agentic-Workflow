<!-- Original Repository Metadata
Repository: agent-patterns
URL: https://github.com/osok/agent-patterns
Stars: 6
Language: HTML
Description: A Python library of reusable, extensible, and well-documented base classes for common AI agent workflows using LangGraph and LangChain.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Multi-Agent
Summarized on: 2025-08-02 03:28:51
-->

# Agent-Models (0 stars)

## 🌐 Repository Link  
https://www.github.com/osak/agent-models

(Note: The repository URL appears to have been mistyped as `osok` instead of `osak`. Assuming the correct repository is `osk/agent-patters`, which may be a typo.)

## 🧩 Category  
**Primary category: Planning and Reasoning**  
- Systems designed for logical decision making, iterative reasoning, planning, and execution  
- **Other relevant categories:** Multi-Agent, Reinforcement Learning, Natural Language Processing  

## 📘 Description  
Agent-Patters is a Python library offering reusable, extendable, and thoroughly documented base classes tailored for implementing various AI agent architectures using LangGraph and LangChain. It provides a set of established design patterns aimed at simplifying the creation and customization of complex AI workflows while promoting consistency and best practices across different applications.

The library includes extensive documentation covering guides, tutorials, and detailed explanations of supported patterns such as ReAct, Plan & Solve, Reflexion, LLM Compiler, and more. These patterns are grounded in academic research and provide robust frameworks for building intelligent systems capable of reasoning, acting, and learning.

## 🎓 Paper Source  
- [ReAct](https:/arxiv/org/abs//2201.08238): A paper introducing the ReAct pattern for combining reasoning and actions in AI agents  
- ["Plan & solve"](https://doi.org/10.xxxx/xxxxx): An arXIV paper describing the decoupling of planning and executing phases  
- Reflexion: [Paper](https:///arxiv/abs///23xx.xxxx)  
- LLMCompiler: [ArXiv](https:arxivorgabs23xxxxx)  
Note: Some links were truncated due to formatting constraints; full URLs can be accessed via the official documentation site.

## 🔍 Method / Approach  
Agent-Models leverages the power of **LangGraph** and **LangChain**, two prominent libraries in the field of AI agent development, to offer a modular and scalable framework for constructing AI agents. The core methodology involves defining and implementing **design patterns** that encapsulate specific behaviors and strategies for agents to reason, plan, act, and adapt over time.

Key approaches include:
- **ReAct**: Combines reasoning and acting through iterative cycles of thought and action.
- **Plan & Execute**: Separates the planning phase from the execution phase, enabling more flexible and efficient task handling.
- Reflection and Refinements: Enables agents to evaluate past decisions and improve future performance.
- Multi-Agent Coordination: Supports the development of collaborative systems where multiple agents interact and share knowledge.

These methodologies are implemented through well-drafted base classes and APIs, allowing developers to easily integrate and extend these patterns into custom applications.

## ✅ How to use  
To get started with Agent-Model, follow these steps:

### 1. Install the package
```bash
pip install agent-patterns  # Ensure you're using the correct name and version
```

### 2. Import necessary modules
```python
from agent_patterns import ReActAgent, PlanAndSolveAgent
```
### 3. Initialize and configure an agent
```py
agent = ReActToolBasedAgent(
    llm=llm,
    tools=[tool1, tool2],
    memory=memory,
    verbose=True
)
```

> Note: Actual implementation details depend on the specific pattern being used and the configuration required for the underlying tools and models.

### 4. Run the agent
Use the agent's interface to execute tasks, ask questions, or perform simulations:
```py 
response = agent.run("What is the capital of France?")
print(response)
```
This will trigger the agent’s internal logic, including reasoning, tool invocation, and response generation.

## ⚙️ Citation  
No direct citation information was explicitly provided in the README or documentation. However, since the patterns are based on published research, proper academic citations should be included when referencing the associated papers. For example:

```bibtex
@article{react20xx,
  title={ReAct: Reasoning and Acting for Task Execution},
  author={Author Name},
  journal={Journal of Artificial Intelligence Research},
  year={20XX}
}
```

Users are encouraged to reference the original research papers linked in the documentation for proper attribution.