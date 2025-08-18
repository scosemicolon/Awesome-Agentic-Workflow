<!-- Original Repository Metadata
Repository: Agentic-AI-worflow
URL: https://github.com/lucaGubbini/Agentic-AI-worflow
Stars: 6
Language: Python
Description: "Dive into the future of AI with our repository, where CrewAI and MemGPT harmonize to showcase an intuitive AI agent workflow. 🤖 This project is a canvas for innovation, equipped with 'TheBloke/Mistral-7B-Instruct-v0.2-GGUF' for a ready-to-learn experience. Join us in shaping AI's next chapter!"
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-02 03:15:24
-->

# AI-Agent Workflow Repository (0⭐) 🧡

## 🔖 Repository Link  
https:// github.com/ luca Gubbini / Agentic-A I-wor flow  

## 🎯 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
ThisrepositorydemonstratesaSophisticatedAIagentworkflowthatintegrateswithLMStudiousingCrewAI,AutoGen,andMemGPT.TheprojectfocusesoncreatingadynamicandresponsiveagentcapableofinteractingwithlanguagemodelsviaaconfiguredLLMmodel("TheBlokes/Mistal-7Binstruct-vO.2GGUF").Itprovidesabasefordevelopingagenticapplicationswithcustomizableworkflowsandcommunicationprotocols.  

## 🔍 Paper Source  
No paper sourcementioned  

## 💡 Method/ Approach  
Theprojectemploysanagenticworkflowarchitecturebasedonthreekeylibraries:CrewAI,AutoGen,andexperimentalMemGTP.  
- **CrewAIProvides**aframeworkforspecifyingtasksandmanagingmulti-agentcollaborationthoughthisprojectfocusesonasingleagent.  
-The**AutoGenlibrary**isusedtomanageagentcommunicationandinteractionpatterns.  
-MemGPTisintegratedtoenablememorymanagementandcontextualunderstandingintheagent’sdecision-makingprocess.  
TheagentcommunicateswithLLMsrunninginLMStudiathroughascriptthatlaunchesaLocalServer,allowingweb-browserorAPI-basedinteraction.  

Thecoremodelusedis"TheBloke/ Mistral- 7BInstruct-v O.2 GGUF",whichisoptimizedforinstruction-followingtasks.  

### Key Technical Components:  
- LocalServersetupvia`run_server.bat`script  
- Dependencymanagementvia`requirements.txt`  
- ModelintegrationwithLMStudiotoretrieveLLMoutput  

## ⚙️ How toUse  
### Installation & Setup  
1. Clone the repository:  
   ```bash
   git clone https:// github .com/ lu caGubb ini / Ag entic -AI -wor flow
   ```
2. Create and activate aPythonvirtualenvironment:  
    ```bash  
    python -m venv env  
    source env/bin/activate (Linux/macOS)  
    env\Scripts\activate (Windows)  
   ```
3. Installdependencies:  
      ```bash   
      pip install --no-cache-dir -r requir ements.txt  
      ```

### Execution  
4. Run the batch script to start the localserver:  
     ```bash    
     run_server.bat  
     ```
5. The scriptwilldisplaytheportnumber;accessitviayourbrowserorAPIclient.  

Note: The`run_script.bat`iscurrentlyunderdevelopmentandmayrequireadjustments.  

#### Example Usage Flow:  
```plaintext
User → Web/Browser Interface → LocalServer → LMStudio → LLMOutput → AgentAction
```

## 📘 Citation  
No citationprovided  

---  
*Note: ThissummaryreflectsthecurrentstateoftherepositoryasofJuly31,2015.*