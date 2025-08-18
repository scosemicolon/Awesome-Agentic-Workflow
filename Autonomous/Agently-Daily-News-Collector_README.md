<!-- Original Repository Metadata
Repository: Agently-Daily-News-Collector
URL: https://github.com/AgentEra/Agently-Daily-News-Collector
Stars: 545
Language: Python
Description: An open-source LLM based automatically daily news collecting workflow showcase powered by Agently AI application development framework.
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-07-31 22:03:17
-->

# Agately-Daily-New-Collector  (554 ⚡)

## 🌐 Repository Link  
https:// github.com/ AgentE ra/ Agently- Daily- News- Collector  

## 🧩 Category  
**Primary category: Autonomous**  
- Fully automated workflows using AI agents  
- **Supporting evidence**: Keywords such as *automatically*, *AI agents* indicate self-operating capabilities without manual intervention throughout the news collection process  

## ✍️ Description  
AgentlyDailyNewsCollector is an **open-source LLaMA-based news collection workflow** built using the **Agently AI framework**, showcasing how to automate the gathering and summarizing of daily news across various topics. The tool allows users to define a news topic, and then AI agents autonomously perform web searches, summarize findings, and save results in both Markdown and PDF formats. It serves as a demonstration of how AI agents can be applied in real-world data collection scenarios.  

## 💡 Paper Source  
No paper sources or academic references were explicitly mentioned in the documentation.  

---

## 🔍 Method / Approach  
This project leverages **LLM-powered agent systems** to execute a multi-step news collection pipeline:  

1. **Topic Input**: Users specify a news theme or subject area.  
2. **Automated Search**: AI agents perform targeted web searches using specified keywords and filters.  
3. **Content Filtering & Summarization**: Agents filter relevant articles and summarize key points.  
4. **Output Generation**: Results are compiled into structured Markdown files and optionally exported as PDFs.  

The implementation uses the **[Agently framework](http:/ agently.tech)** which enables the orchestration of multiple AI agents working collaboratively to complete complex tasks. Key features include logging of task progress and support for customizable search parameters.  

--- 

## 🛠️ How to use  
### Installation Steps  
1. Clone the repository:  
   ```bash
   git clone git @github.com : AgentE era / Agently - Daily - News - Collector .git
   ```

2. Configure the `SETTINGS.yaml` file:  
    - Enter your preferred LLM API keys (e.g., OpenAI, Anthropic).  
    ```yaml
    model_api_key: YOUR_API_KEY_HERE
    ```

3. Install dependencies:  
     ```bash 
     pip install - r path /to /project /requirements.txt 
     ```

4. Run the application:  
      ```bash  
      python path / to / project / app.py
      ```

### Usage Example  
After launching the script, enter a news-related topic when prompted:  
```bash
[Please input your daily new collection topic]: AI Models
```
The system will then automatically gather, summarize, and export the latest news related to the topic.  

### Log Output Example  
```log
22-44-27 INFO Outline Generated
23-45-32 INFO Start Generate Column Latest News  
23:47:13 INFO Search News Count 8  
22:-48:55 INFO Picked News count 2  
...  
```

---

## 📘 Citation  
No citation information was provided in the repository. For academic use, consider citing the **original Agently framework** at:  
[https:// agently .tech /features /model _request .html](https:/ agentially.tech /features/model_request .html)  

---  
Let me know if you'd like further details or assistance with deploying this project!