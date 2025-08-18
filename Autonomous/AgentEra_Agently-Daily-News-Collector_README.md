<!-- Original Repository Metadata
Repository: AgentEra/Agently-Daily-News-Collector
URL: https://github.com/AgentEra/Agently-Daily-News-Collector
Stars: 544
Language: Python
Description: An open-source LLM based automatically daily news collecting workflow showcase powered by Agently AI application development framework.
Topics: llm-agent, llm-agents, llm-application, llm-apps, news, news-agent, search-agent
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-07-31 16:47:11
-->

# Agately-Daily-New-Collector  (554 ⚡)

## 🌐 Repository Link  
https:// github.com/ AgentE ra/ Agently- Daily- News- Collector  

## 🧩 Category  
**Primary category: Autonomous**  
- Fully automated workflows using AI agents  
- **Supporting evidence**: Keywords such as *automatically*, *AI agents*, and *workflow* indicate self-operating capabilities without manual intervention throughout the process  

## ✍️ Description  
AgentlyDailyNewsCollector is an **open-source LLaMA-based workflow** that demonstrates how to build an **autonomous news collection system** using the **Agently AI framework**. The tool allows users to define a news topic and generates a comprehensive, high-quality news report in Markdown format through a series of AI-driven tasks including web searching, summarizing, and organizing content. It supports both Markdown and PDF output formats and provides real-time logging during execution.  

## 💡 Paper Source  
No paper sources or academic references were explicitly mentioned in the documentation.  

---

## 🔍 Method / Approach  
This project leverages **LLM-powered agents** to automate the entire news collection pipeline. Key components include:  

- **Topic Input**: Users specify a news theme or subject area.  
- Automated **Web Search**: Uses AI agents to fetch relevant articles from the internet.  
  - Supports multiple search engines or APIs depending on configuration.  
      - Example log: `Search NewsCount: 8`  
- Article **Filtering & Summarization**: Agents filter results based on criteria like relevance, recency, and popularity.  
    - Example: `{'column_title':'Latest News','column_requirements':...}`  
- Content **Organization**: Articles are grouped into sections (e.g., Latest News, Hot News, Related News).  
- Output **Generation**: Final reports are exported in either Markdown or PDF format.  

The system uses **Agentially**, which is built upon **LangChain** and **LangSmith**, enabling modular agent design and integration with various LLM providers via API keys.  

--- 

## 🛠️ How to use  
### Installation Steps  
1. **Clone the Repository**  
   ```bash
   git clone git @github.com : AgentE era / Agently - Daily - News - Collector .git
   ```

2. **Configure Settings**  
    Edit the `SETTINGS.yaml` file located at the root directory:  
    ```yaml
    # Example configuration snippet
    api_key: YOUR_MODEL_API_KEY
    model_name: gpt-4o
    output_format: markdown
    ```

3. **Install Dependencies**  
     Run the following command to install required libraries:  
     ```bash  
     pip install - r path /to /project /requirements.txt  
     ```

4. **Run the Application**  
      Execute the main script to initiate the news collection process:  
      ```bash   
      python path / to / project / app.py  
      ```

5. **Input Topic Prompt**  
       After launching, enter the desired news topic when prompted:  
       ```
       Please input the topics of your new collection: AI Models
       ```

6. **Output Results**  
        The system will generate a detailed news report and save it as a `.md` or `.pdf` file in a specified location.  

### Example Log Snippets  
```log
22-44-27 INFO Outline Generated
23-45-19 INFO Column Data Prepared
```
These logs provide visibility into the internal operations of the agent-based workflow.  

-- 

## ⚙️ Citation  
No citation information was provided in the repository. For proper attribution, please reference the **[Agently Framework Documentation](https:/ /github.com / Maplemx / Agely)**.  

Let me know if you'd like help setting up or customizing this project!