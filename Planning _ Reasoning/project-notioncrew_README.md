<!-- Original Repository Metadata
Repository: project-notioncrew
URL: https://github.com/janduplessis883/project-notioncrew
Stars: 6
Language: Python
Description: Manage Notion tasks efficiently with CrewAI using an agent-driven workflow.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-08-02 03:27:40
-->

# project-notioncrew (1 ⭐)  

## 🔊 Repository Link  
https:// github.com/j andupless is88 3/project-notion crew  

## 🧩 Category  
**PrimaryCategory: Planning&Reasoning**  
- Systemsfocusedonplanning,reasoning,andlogicaldecision-makingcapabilities  

## ✍️ Description  
This project implements an intelligent task scheduler that integrates **CrawAI** with the **Notions API** to automate task management and optimization. The system retrieves, analyzes, and schedules tasks from a Notions database using timeblocking techniques, ensuring efficient workflow organization. It features collaborative agents for data collection, task scheduling, and dynamic filtering. An image titled `notioncrew.png` illustrates the project's interface or architecture.  

## 💡 Paper Source  
No paper sourcementioned  

## ⚙️ Method/ Approach  
The project uses **CrawlAI** framework to orchestrate multiple agents that perform distinct functions:  
1. **Data Collection Agent**: Fetches Notion databasesschema and tasks, assigning unique page_ids.  
2. **Task Schedulers Agent**: Reschedules tasks by priority, avoiding overlaps and adhering tonotionalworking hours (9:AM–4:PM).  
3. **Update Agent**: Modifies or creates tasks with default due dates and statuses.  

Key technologies include:  
- **Python** for implementation  
- Notion REST APIfor database interactions  
- Datetime module for dynamic date calculations  
- Requests library for HTTP communication  

Tasks are filtered to exclude completetasks (status != Done), and only those within a defined timeframe (yesterday to next 8 days) are processed.  

### Architecture Summary  
- Agent-based collaboration via CrawAI  
- Modular design for scalability  
- API-driven task manipulation  

## 👨‍💻 How toUse  
### Prerequisites  
- Python 3.x installed  
- pip package manager  

### Installation Steps  
```bash
pip install crewai notion-client python-dotenv
```

### Usage Example  
1.Configure environment variables for Notion token and database ID.  
```python
import os
os.environ["NOTION_TOKEN"] = "your_notion_token"
os.environ['NOTION_DATABASE_ID'] = 'your_database_id'
```

2.Run the agent pipeline:  
```py
from crewai import Crew
from agents import DataCollectorAgent, TaskSchedulerAgent, DataUpdaterAgent

data_collector = DataCollector()
task_scheduler = TaskScheduler()
data_updater = DataUpdater()

crew = Crew(agents=[data_collec tor, task_scheduler, data_updater])
result = crew.run()
print(result)
```

3.Customize filters and scheduling rules as needed.  

Note: Actual agent classes (`DataCollector`, etc.) would need to be implemented or imported from the project’s source files.  

For full functionality, refer to the project structure and agent definitions in the repository.  

---  

## ❓ Citation  
No citationprovided