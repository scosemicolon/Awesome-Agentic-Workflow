<!-- Original Repository Metadata
Repository: ai-crewai-multi-agent
URL: https://github.com/botextractai/ai-crewai-multi-agent
Stars: 28
Language: Python
Description: Multi AI agent system for financial analysis with crewAI
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous, Planning & Reasoning
Summarized on: 2025-08-01 11:23:31
-->

# Multi Agent System for Financial Analysis with crew.ai (0 stars)

## 🌐 Repository Link  
https://.github.com/bbotextractai.ai-crew.ai-multi-agent  

## 🧩 Category  
**Primary category: Multi-Agents**  
- Multi-Agent Systems with multiple autonomous AI entities collaborating to perform complex tasks  
- **evidence**: Found keyword: "multi-agent", "agents", "crewAI", "team", "cooperate", "workflow"  
- Additional relevant categories: Autonomous, Reasoning, Planning  

## ✍️ Description  
This project demonstrates a multi-agent system using `crewAI` to analyze publicly traded companies via SEC filings. It leverages OpenAI’s GPT-4 model along with the SEC API to generate comprehensive financial reports. The system enables agents like Financial Researchers and Analysts to collaborate sequentially or hierarchically, utilizing tools such as FAISS for semantic search and processing SEC filings without requiring GPU resources.  

## 🔎 Paper Source  
No paper sources or academic references were mentioned in the documentation.  

### 🧠 Method / Approach  
The system employs a **multi-agent architecture** built around the `crew.ai` framework, which allows for the creation of autonomous AI roles that work collaboratively. Key components include:

- **Crew**: Defines the structure and workflow of the team of agents.
- **Agents**: Each has a defined role (e.g., Financial Research, Analyst) and goals, enabling specialized tasks.
- *Tools*: Utilizes external APIs (like SEC API) and internal libraries (such as FA ISS) for data collection and semantic search.
- Task Assignment: Tasks are distributed among agents based on expertise, supporting both sequential workflows and hierarchical coordination.

The system emphasizes **autonomy**, **reasoning**, and **planning** by allowing agents to make decisions based on contextual inputs and prior knowledge.

## 🛠️ How to Run  
To run the application, you would need to:

1. **Install dependencies**:
   ```bash
   pip install crewai langchain openai sec-api faiss-cpu
   ```

2. **Set up environment variables**:
    - `OPENAI_API_KEY`: Your OpenAI API key for accessing GPT models.
    - Other configuration settings may be required depending on the specific tools being used.

3. **Run the script**:
```python
from crewai import Crew
from agents import FinancialResearchAgent, FinancialAnalysisAgent
from tasks import AnalyzeSECReportTask

# Initialize agents
research_agent = FinancialResearchagent()
analysis_agent = FinancalAnalysisAgent()

# Define tasks
task1 = AnalyzeSecReportTask(research_agent)
task2 = GenerateFinancialReportTask(analysis_agent)

# Create and execute the crew
crew = Crew([research_agent, analysis_agent])
result = crew.run(task1, task2)
print(result)
```

> Note: Actual implementation details may vary; the above is illustrative based on the described functionality.

## ⚙️ Citation  
No citation information was provided in the repository.  

---  
*Note: The actual implementation might differ slightly from the outlined structure due to missing documentation or incomplete code samples.*