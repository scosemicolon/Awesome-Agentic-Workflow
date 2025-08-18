<!-- Original Repository Metadata
Repository: LLM-agent-for-meeting-automation
URL: https://github.com/Ionio-io/LLM-agent-for-meeting-automation
Stars: 5
Language: Jupyter Notebook
Description: An Autonomous agent created using Langchain to create project proposals and automate meeting workflow
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-02 04:18:22
-->

# L LM Agent for Meeting Workflow Automation (0 stars)

## 💡 Repository Link  
https:// github.com/Ionio-io /LLM -agent -for -meeting -automation  

## 🧩 Category  
**PrimaryCategory: Autonomous**  
- Fullyautonomous systems capableof independentoperation  
- ** Evidence**: Foundkeywords: autonomous  

## ✍️ Description  
This project implements an autonomous agent designed to automate the meeting workflow by leveraging LangChain and its agents framework. The agent performs tasks such as gathering information about prospects and ideas, finding potential solutions, creating professional project proposals, and converting these proposals into shareable documents like Notion or Word files. The repository includes a diagram illustrating the architecture and a demo video showcasing the functionality.  

## 🔎 Paper Source  
No paper sourcementioned  

## 💼 Method/ Approach  
The system uses a combination of natural language processing and web search capabilities via the Perplexify API to gather relevant information about clients and their ideas. It then synthesizes this data to generate project proposals that include details like technology stack, timelines, and project links. The generated proposals can be saved as either Notion documents or Word documents. The architecture involves integrating multiple APIs (OpenAI, Perplexiy, Notion), utilizing Jupyter notebooks for execution, and employing LangChain's agent framework for orchestration.  

Key components include:  
- Web scraping and information retrieval using Perplexi API  
- Proposal generation using OpenAI models  
- Document conversion and storage via Notion API  
Architecture diagram highlights the integration points between different services and tools.  

### 📌 Key Features  
- Automates meeting preparation and follow-up  
- Generates professional project documentation  
- Integrates with external APIs for real-time data fetching  
- Supports export to various formats (Notion, Word)  

## ⛑️ How toUse  
### Prerequisities  
- Pythonand Anacondainstalled onyour machine  
- OpenAPI key  
- Perplexy API key  
-Notion API key  

### Setup Steps  
1. Clone therepository:  
   ```bash
   git clone https:// github .com /Ionio-io/L LM -agent-for-meetings-automation  
   ```
2. Create a `constants .py` file in the root directory with your API keys:  
    ```python
    OPENAI_API KEY = "<key_here>"
    PERPLEXITY API KEY ="<key_here>"  
    NOTION API KEY ="<key_here>"`
    ```
3. Open any Jupyter notebook in the repository  
4. Select an existing Python environment orcreate one using Anaconda  
5. Run thecode  

### Usage Examples  
- Run a Jupyter Notebook to trigger the agent workflow  
- Input parameters such as client information, idea, and meeting context  
- Output will be a professionally formatted proposal stored in Notion  

## ❓ Citation  
No citationprovided