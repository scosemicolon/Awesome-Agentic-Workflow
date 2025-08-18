<!-- Original Repository Metadata
Repository: agents-experiments
URL: https://github.com/haruiz/agents-experiments
Stars: 6
Language: Python
Description: This repository provides a curated collection of practical examples showcasing a variety of agent design patterns and applications. It includes hands-on demonstrations for building and orchestrating multi-agent systems using leading frameworks such as Google’s Agent Development Kit (ADK), LangGraph, CrewAI, AutoGen and others.
Primary Category: Single Agent
All Categories: Single Agent, Multi-Agent, Tool Integration
Summarized on: 2025-08-02 02:38:12
-->

# Agent_experiments (1⭐)

## 📘 Repository Link  
https:// github.com/harui z/agents -experiments  

## 🧩 Category  
**Primary category:** Multi-Agent  
- Systems involving multiple interacting agents or collaborative agent setups  
- **Other relevant categories:** Single Agent (for foundational components), Tool Integration (for external function usage)  

## ✍️ Description  
This repository serves as a comprehensive resource for exploring various agent design paradigms and their practical implementations. It offers hands-on examples that demonstrate both single-agent architectures and complex multi-agent interactions using frameworks like Google’s ADK, LangGraph (LangChain), CrewAI (CrewAI), AutoGen, and others.

The repository organizes its content into three primary sections:  
1. `frameworks`: Examples focusing on agent design using popular frameworks, emphasizing patterns like chaining, routing, and orchestration.  
2. `applications`: Real-world integrations of agent capabilities, such as a database-querying agent.  
3. `foundations`: Core agent concepts like the perceive-decid-eact loop, memory systems, and basic agent structures.  

## 🔍 Paper Source  
No paper sources or academic references were explicitly mentioned in the README.  

### 🧠 Method/ Approach  
The project employs a combination of **single-agent** and **multi-agent** methodologies, leveraging **LLM-based agents**, **tool integration**, and **framework-specific implementations** to showcase different agent behaviors and interactions. Key approaches include:  
- Iterative refinement loops (`evaluator_optimizer`)  
- Sequential workflows (`prompt_chains`)  
-orchestration of multiple agents (`orchestrators`)  
Parallel execution of agents (`parallelization`)  
Routing agents based on user intent (`router`)  
Multi-tool agents (`basic_multitool_agent`)  
Database interaction via natural language (`db_agent`)  

The foundation of these experiments lies in the **perceive → decide → act** cycle, often augmented with memory systems and external tools for enhanced functionality.  

---

## 🛠️ How to use  
### Prerequisites  
- Python ³.1₀+  
- Access to [Google AI Studio](https://ai.google.dev/) and a [Gemini API key](https:///ai.google/dev/docs/gemini/get-started)  

### Setup Instructions  
1) Clone the repository:  
```bash
git clone https:// github .com/haruz/agents_experiments.git
cd agents_experiments
```

2) Install dependencies:  
Ensure you have Python installed, then run:  
```
pip install -r requirements.txt
```
Note: Some dependencies may require specific versions or additional configuration depending on the framework being used (e. g., LangChain, AutoGon, etc.).  

### Usage Examples  
#### Example 1: Running a basic loop agent  
```python
from foundations.simple_agent import SimpleAgent
agent = SimpleAgent()
agent.run()
```

#### Example: Using the DB Agent  
``` python
from applications.db_agent import DBAgent
db_agent = DBAgent()
db_agent.query("What is the average salary in the tech industry?")
```

For detailed usage, refer to the individual demo files under `framework`, `application`, and `foundation` directories.  

---  

## ⚙️ Citation  
No citation information was provided in the repository.  

> Note: This repository appears to be a personal experimentation space rather than an academic publication, so no formal citations are expected.