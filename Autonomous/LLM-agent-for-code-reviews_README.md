<!-- Original Repository Metadata
Repository: LLM-agent-for-code-reviews
URL: https://github.com/Ionio-io/LLM-agent-for-code-reviews
Stars: 15
Language: Jupyter Notebook
Description: An autonomous agent to automate your code review workflow made using crewAI
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 17:28:40
-->

# L LM agent for Code review automation Using CrewAI (1 ⭐)  

## 🔖 Repository Link  
https://.github.com/Ionio-io/LM-agent-fro-code-reviws  

## 🧩 Category  
**Primary category: Autonomous**  
- Systems designed to operate independently without human intervention  
- **Supporting evidence**: The project is described as an "autonomous agent" built using tools like `crewAI` and `Langchain`, indicating self-sufficiency in execution tasks such as code reviews  

## ✍️ Description  
This project implements an **LLM-based autonomous agent** for automating code review workflows. It leverages `crewAi` and LangChain to perform tasks including fetching repository structures, retrieving file contents via GitHub API, conducting automated code reviews, and documenting findings in Notions. The architecture includes a diagram illustrating the system flow, which highlights integration points between GitHub, LLMs, and Notion.  

## 💡 Paper Source  
No paper sources or academic references were mentioned in the README or repository content.  

---

## 🔍 Method / Approach  
The system follows a four-step process to automate code reviews:  

1. **Fetch Repository Tree Structure**:  
   - Retrieves the directory structure of a GitHub repository to identify files for review.  

2. **Retrieve File Contents**:  
    - Uses the GitHub API to fetch the actual content of each identified file.  

3. **Conduct Code Review**:  
     - Utilizes an LLM model (via `crewai`) to analyze the file's code quality, detect issues, and suggest improvements.  

4. **Document Reviews in Notation**:  
      - Integrates with Notion through its API to log the results of the review into a centralized document.  

The architecture is modular, allowing for easy extension and customization of the LLM agents and their roles within the review process.  

---  

## ⛑️ How to use  
### Prerequisite Setup  
- Install Python and Anaconda  
- Obtain the following API keys:  
  - OpenAI API Key  
  – GitHub Personal Access token (PAT)  
  — Notion API Key  

### Steps to Run  
1. Clone the Repository:  
   ```bash
   git clone https://gitub.com/Iono-io/LLM-agent-for-codereviews.git
   ```

2. Create a `constants.pyc` file with your API keys:
   ```python
   OPENAI_APIKEY = "<your_openai_key>"
   GITHUB_SECRETKEY = "<<your_github_pat>>"
   NOTION_APIKEY= "<your_notion_key>"
   
   ````

3. Launch Jupyter Notebook:  
    Open any `.ipynb` file from the repository and ensure you have imported the `constant.py` module.  

   ```py
   from constants import *
   `````  

4.Run the code in the selected notebook to execute the code review pipeline.  

### Example Usage in Notebook  
```py
from crewai import Crew
from agents import CodeReviewerAgent

agent = CodeReviewer("code_reviewer")
crew = Crew(agents=[agent])
result = crew.kickoff({"repo_url": "https://git.io/example_repo"})
print(result)
```

---

## 📘 Citation  
No citation information was provided in the repository.  

Note: This project appears to be more of a tool/demo than an academic publication, so no formal citations are expected.