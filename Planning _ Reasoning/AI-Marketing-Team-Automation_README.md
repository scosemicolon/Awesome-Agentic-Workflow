<!-- Original Repository Metadata
Repository: AI-Marketing-Team-Automation
URL: https://github.com/othmansamih/AI-Marketing-Team-Automation
Stars: 5
Language: Python
Description: A project showcasing how to leverage CrewAI to automate marketing strategies using autonomous AI agents.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Autonomous
Summarized on: 2025-08-02 04:47:48
-->

# AI-MarkETING-TEAM-AUTOMATION PROJECT (0⭐)

## 🌐 Repository Link  
https:// github.com/ oth mansamih / AI-MARKETING- TEAM-AUT OMATION  

## 🧩 Category  
**PrimaryCategory: Planning&Reasoning**  
- Systemsfocusedonplanning,reasoning,andlogicaldecision-makingcapabilities  
- ** Evidence:**Foundkeywords:planning,strategy  
- Additionalrelevantcategories:Autonomous  

## ✍️ Description  
ThisprojectautomatesInstagramcontentcreationusingCrewAI,anagent-basedframeworkthatstreamlinesresearch,planning,contentstrategy,copywriting,imagegeneration,andschedulingforInstagrampages.Theprojectincludesastructuredworkflowwithdefinedagents,tasks,tools,andeasy-to-useconfigurationfiles.  

## 🔍 Paper Source  
No paper sourcementioned  

## 💡 Method/ Approach  
Theprojectemploysanagent-basedsystemusingC rewAIto automate marketing workflows. The architecture includes:  
- Four specialized agents: MarketResearcher, ContentStrategist, Copywriter, and VisualArtist  
- Five sequential tasks: market research, content calendar creation, copywriting, image description generation, and compilation of weekly content  
- Custom search tools for web/Instagram data extraction  
- Modular structure with YAML configuration files for agents and tasks  
- Integration with OpenAI and Serper APIs for external data retrieval  

The system uses a pipeline that takes user inputs (Instagram page description and weekly topic) and generates a complete 7-Day content plan with captions, hashtags suggestions, and image descriptions.  

Key components include:  
1. **Agents.yaml**: Defines roles and responsibilities of each agent in the system  
2. **Tasks.yaml**: Specifies the sequence and execution order of tasks  
3. **SearchTools.py**: Implements custom functions for web scraping and social media data collection  
4. **Crew.py**: Contains the core logic for orchestrating agent interactions and task execution  
5. **Main.py**: Entry point to run, train, and test the automation workflow  

## ⚙️ How toUse  
### Prerequisities  
- Python >=3. 10 <=3.  
- OpenAIAPIkey  
- SerperAPIkey  

### Installation  
1.Clone therpository:  
```bash  
git clone < repository-url>  
cd instagram  
```  
2.Installdependencies:  
```
pip install - r requirements.txt  
```  

3.Create a`. env`fileandaddyourAPIkeys:  
 ```
SERPER_API KEY= <your-serp er-api-key>  
OPENAI_API KEY = <your-open ai-api-key >  
LANGCHAIN_TRAC ING_V2 = true  
LANGCHAIN_ENDPOIN T= "https:// api.sm ith.lang chain.com"  
LANGCHA IN_API_KEY = < your-langchain -api-key >   
LANGCHAIN_PROJECT = "project-name"  
``` 

### RuntheCrew  
Execute the workflow:  
 ```bash  
crewai ru n  
```   
You'llbepromptedtoprovide:  
 - Instagrampage description  
 - Topicoftheweek  

## ❓ Citation  
No citationprovided  

---  
*Note: This summary is generated based on the provided README content and repository metadata.*