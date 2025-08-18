<!-- Original Repository Metadata
Repository: golem-gpt
URL: https://github.com/Dingolytics/golem-gpt
Stars: 13
Language: Python
Description: Framework for building actionable agents to achieve goals specified by user, powered by OpenAI GPT-4 and GPT-3.5
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 18:22:57
-->

# golems-gpt-0 (0⭐)

## 🌐 Repository Link  
https://.github.com/Dingo.lytics/golems-gpt  

## 🧩 Category  
**PrimaryCategory:** Single Agent  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
Golem-gpT is a framework for creating actionable agents that execute tasks based on user-defined goals using OpenAI's GPT models. The framework includes features such as goal definition, action planning, memory management, and safety checks through a built-In moderator called Codex. It supports various actions like file operations, HTTP requests, and script execution, and provides options to run via Docker or directly with Python. The project emphasizes simplicity, extensibility, and cost-effectiveness by leveraging GPT3.  

## 🔎 Paper Source  
No paper sources mentioned  

## 💡 Method/ Approach  
Golem-gpt follows a modular architecture centered around the concept of **Golem**, an actionable agent capable of executing tasks to achieve specific goals. Key components include:  
- **Goal**: User-defined objectives at varying levels of specificity.  
- CogniTron: A language model (e.g., GPT4/GPT35) that generates action plans.  
Lexicon: Rules and dictionaries for prompt generation and interpretation.  
Action Plan: Structured output from CogniTrom specifying steps to achieve a goal.  
Actions: Predefined executable functions interacting with the system environment.  
Memory: Stores the agent’s state for continuity.  
Codex: A safety mechanism ensuring actions align with expected behavior.  

The framework is designed to be extensible, allowing customization of actions, policies and roles. It uses Python functions for implementing actions and supports both local and containerized execution.  

### Key Features:  
1. **Modular Design**: Easy to extend with custom actions and policies.  
2. **Safety Mechanism**: Codex ensures safe and predictable behavior.  
3. **Cost-effective**: Uses GPT 35 for affordable task execution.  
4. **Interactive Tool**: Designed for human-AI collaboration rather than full autonomy.  

---

## 🛠️ How toUse  
### Installation & Setup  
1.Download and install prerequisites:  
   - Docker orPython 38+  
   OpenAIAPIkey  

2.Set up environment variables in`.env`:  
```bash  
OPENAI-APIKEY=...  
OPENAIOrgID=...   
OPENAIModel=gpt4  
```  

3.Run via Docker:  
``` bash  
docker-compose build &&docker-compose run app  
```  
Or via Python:  
Install package:  
`pip install--upgrade golemsgpt`  
Run:  
python -mgolemgt  

### Running Jobs  
Start a New Job:  
```
python - mgolemgt  
``` 

Continue Saved Job:   
```
 python -mgolemsgpt - j <job_key>  
```   

### Code Formatting  
Use Ruff formatter:  
ruffformat--line-length80  

---

### Supported Actions  
- ask_humaninput  
- get_osdetails  
- readfile  
- writefile  
httpdownload  
runscript  
explain  
rejectjob  
finishjob  

---

#### Development Workflow  
1.Setup Virtual Environment:  
    ```bash  
    python - mvenv .venve  
    source .venvbina/activate  
    pip install--upgrad pip piptools  
    pippip-compile  
    piinstall - rrequirements.txt  
    ```

2.Start a NewJob:  
     ```
    python-m golemgt  
    ```
3.ContinueSavedJob:   
    ```
    pythongolemgt-j<job_key>
    ```
4.Terminate with ^c or emptyinput.  

---  

## ⚙️ Citation  
No citationprovided  

---  
**Note:** This project appears to be in active development and may require additional configuration or updates to function correctly. Always review documentation and ensure compliance with OpenAI terms of service before deployment.