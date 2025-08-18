<!-- Original Repository Metadata
Repository: Multi-AI-Agent-Systems-with-crewAI
URL: https://github.com/ksm26/Multi-AI-Agent-Systems-with-crewAI
Stars: 106
Language: Jupyter Notebook
Description: Master the art of designing and organizing AI agents. Learn to automate complex, multi-step business processes by creating specialized AI agent teams using the open-source library crewAI.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Planning & Reasoning, Reflection & Adaptation
Summarized on: 2025-08-01 02:57:08
-->

# Multi-AI Agent Systems With CrewAI (⭐ 0)

## 🌐 Repository Link  
https://.github.com/frrankwwu.Multi-AI.Agent.Systems.with.CrewAI  

## 🧩 Category  
**Primary category:** Multi-Agent  
- Multi-Agent systems with AI entities collaborating to solve complex tasks  
- **Other relevant categories:** Planning &Reasoning, Refection &Adaptation  

## ✍️ Description  
This repository serves as a learning resource focused on building multi-AIU agent systems using the open-source library **CrewAI**. It provides insights into designing teams of AI entities that can collaborate to automate complex, multistep business processes. The content includes lessons on assigning roles, managing memory, integrating tools, handling errors, and enabling cooperation among agents. The repository appears to be associated with an online course led by João Mourra, the founder of CrewAI, aimed at professionals interested in leveraging AI for automation in their workflows.

## 📘 Paper Source  
No paper sources or academic references were explicitly mentioned in the README.

## 🔧 Method / Approach  
The method involves constructing **multi-agent systems** where each AI agent has a defined **role**, **goal**, and **backstory**. These agents are equipped with **memory mechanisms** (short-term, medium-term, shared), **tools** (pre-built or custom), and **guardrails** to manage errors and hallucinations. Agents can operate **in series, parallel, or hierarchally**, allowing for flexible task execution. The framework leverages **CrawAI**, an open-source tool, to orchestrate these agents and automate tasks like resume tailoring, article writing, customer support, and event planning.

## 💡 How to use  
While no direct installation instructions are provided in the repository, the content suggests using **CrawlAI** as the primary tool. To get started, users would need to:

1. Install `crewai` via pip:  
   ```bash
   pip install crewai
   ```

2. Define agent roles, goals and backstories in Python scripts.  
3. Integrate tools such as web search APIs or other external services.  
4. Configure memory systems and error-handling guardrails.  
5. Run agent crews to automate tasks such as resume customization, event planning, etc.

Example usage might involve setting up a simple agent crew like this:
```python
from crewai import Crew, Agent, Task

agent1 = Agent(
    role="Resume Writer",
    goal="Tailor a resume based on the job description",
    backstory="A skilled resume writer who understands industry standards."
)

task1 = Task(description="Write a tailored resume", agent=agent1)

crew = Crew(agents=[agent1], tasks=[task1])
result = crew.kickoff()
print(result)
```

## 🎓 Citation  
No citation information was provided in this repository. For academic use, refer to the official [CrewAi course page](https://deeplearning ai/short -courses/multi -ai -agent -systems -with -crewai/) for proper attribution.