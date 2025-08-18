<!-- Original Repository Metadata
Repository: CLI-Cursor-Lite
URL: https://github.com/mannyzzle/CLI-Cursor-Lite
Stars: 5
Language: Python
Description: A sample project that turns a Google Gemini (OR any LLM) into a CLI CursorLite, a lightweight command-line coding agent. The bundled calculator app is only a sandbox—the real purpose is to explore agentic, tool-calling workflows.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-08-02 05:09:52
-->

# 🌟 CLI-Cursors-Lite  

## 🔖 Repository Link  
https:// github.com/m Mannyzzle/ CLI-Cursur-Lite  
  
## 🧩 Category  
**PrimaryCategory: Planning&Reasoning**  
- Systemsfocusedonplanning,reasoning,andlogicaldecision-makingcapabilities  
- ToolsforbuildingagenticworkflowsandLLM-drivencodeagents  
  
## 💡 Description  
CLI-CursorsLiteisaprojectthatdemonstrateshowtoconvertaGoogleGemini(oranyLLM)intocli-basedcodingagent. Itprovidesasandboxenvironmenttosafelyexploreagenticworkflowsthroughtool-calling,includingfileinspection,modification,execution, andverification. ThesamplecalculatorappillustrateshowLLMscanbeusedtodiagnoseandfixbugsautomatically.  
  
## ✅ Paper Source  
No paper sourcementioned  
  
## 🔍 Method/ Approach  
TheprojectemploysanagenticframeworkwhereanLLMinteractswitha setoftools toperformtasks ona codebase. Keycomponentsinclude:  
- **Tools**: Functions like`get_filesinfo`, `getFilecontent`, `writeFile`, and`runPythonFile` enable interaction with the filesystem and execution of Python scripts.  
- Workflow: TheLLMuses a feedback loop to plan, execute, observe, and iterate until thetask is completed.  
  - Inspect codebase  
  − Modify code in-place  
  → Execute and verify changes  
  ← Iterate until completion  
- Architecture: A modular structure separates the agent driver, tool layer, and target application (e.g., calculator).  
- Safety: The system includes guardrails such as working directoryscoping and requires sandboxing to prevent unintended side effects.  
  
  
## 🛠️ How toUse  
### Installation  
1. Clone the repository:  
   ```bash  
   git clone https:/ /github.com/ mannyzzle /CLI-Curs ur-Lite  
   cd CLI-Cur sor-Lite   
   ```  
2. Set up a virtual environment:  
    ```bash   
   python -mvenv venv  
   source venv /bin/activate (Linux/Mac)  
   venv\Scripts\ activate (Windows)  
    ```
3. Install dependencies:  
     ```bash
   pip install - r requirements.txt
     ```
4. Add API key:  
      ```bash 
      echo 'G EMINI_API KEY="your_ api_key_here "' > . env
      ```

### Usage Examples  
1\. Reproduce the bug in calculator:  
```bash  
python calculator /main.py " 3+7*2"  # → Output should be 17 (correct), but currently outputs 2 0 (bug)
```

2\. Run the agenttoauto-fixthebug:  
 ```bash    
python main. py "fixthebug : 3  +7* 2shouldn'tbe20 " -- verbose
 ```

The agent performs the following steps:  
1\.\ List files  
2\.\ Read `pkg/calculator. py`  
3\.\ Patchoperatorprecedence  
4\.\ Run tests (`tests.py`)  
5\.\ Print “Raned 9tests” ✓  
  
## ⚠️ Citation  
No citationprovided  
  
## 👨‍💻 Additional Notes  
- The project serves as a template for extending to more complex tasks, including refactoring, adding new features (like exponents or modulo), or integrating other models (e g., GPT4o or Llama).  
 - Safety precautions are emphasized, including sandboxing and using a throw-away repo for experimentation.  
 - The flowchart diagram illustrates the agent’s workflow from user input through LLM processing to tool execution and final output.