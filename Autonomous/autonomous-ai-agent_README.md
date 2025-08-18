<!-- Original Repository Metadata
Repository: autonomous-ai-agent
URL: https://github.com/aindilis/autonomous-ai-agent
Stars: 5
Language: Prolog
Description: Prolog-Agent/SPAMI/Autonomous BDI+LLM agents
Primary Category: Autonomous
All Categories: Autonomous, Human-in-the-Loop
Summarized on: 2025-08-02 05:28:04
-->

# Autonomous-AI Agent forControlling ComputerUI (0⭐)

## 🌐 Repository Link  
https:// github.com/pi yush-sute ri/Autonomo us-AI-Ag ent

## ✅ Category  
**PrimaryCategory: Autonomous**  
- Fullyautonomous systemscapable ofindependentoperation  
- **Evidenc e**: Foundkeywords: autonomous  

- **Additio nal relevan t categorie s**: Human-i n-the-Lo op  

## 📘 Description  
TheAutonomous AI Agent enable s AI tointeractwithyourcomputeronyourbehalf. It usesPython,Flask, andGemini AI to provide auser-friendlyinterfaceforAI-assistedcomputercontrolandautomation. Theprojectincludesfeatureslike real-tim escreenanalysis,elementdetection,chatinterface, andPythoncodeexecution. Two screenshots are included showingtheagent'sinterfaceanditsinteractionwiththeUI.

## 🧾 Paper Source  
No paper sourcementioned  

## 🔍 Method/ Approach  
The systemautomatescomputertasksbymimickinghumaninteractionwiththegraphicaluserinterface(GUI). Keycomponentsinclude:  

1. **TaskInitialization**: User-specifictasksareformulatedintoapreliminaryplan.  
2. **AutomationLoop**: DynamicallygeneratesandexecutesPythoncodetoperformactionsusingPyAutoGU I forkeyboardinput,mouseactions,fileoperations,terminalcommandexecution,etc.  
3. **ActionVerification&DecisionMaking**: Aftereachaction,screenshotsareprocessedandsenttoGemini foranalysis,verification,anddecisionmaking.  
4. **GUIInteractionEnhancement**: Usesimageprocessing(edge detection)todetectUIelements,annotateboundingboxes, andpasscoordinatesviaPyAutoGUIToenablepreciseinteractions.  

Architecture includes:  
- Frontend: Web-basedchatinterfacebuiltwithHTML,CSS,JavaScript  
- Backend: FlaskserverwithSocketIOforreal-timecommunication  
- ElementDetection:Computervisionsystem  
- AgentFunctions:Corefunctionalityforscreeninteraction,codexecution,etc.

## 💡 How toUse  
### Installation  
1. Clonerepository:  
```powershell  
git clone https:/ /github.com/p iyush-su teri/Auto nomous-AI -Agent.git  
cd ai_agent  
```  
2.Installdependencies:  
```
pip install - r requirements.txt  
```  

3.CreateaGoogleAPIkeyforGeminiat[GoogleAIStudio](https:/ /aistudi o.google.com),setitasanenvironmentvariablenamed`GEMINI_ API_KEY`.  

4.Runapplication:  
`python main.py`  

### Usage  
1.Starttheapplication.  
TheAI Agentwindowwillappearonthelftsideofyourscreen.  
Typeinstructionsinthechatinterface.  
Agentanalyzescreenshottointerpretcommandsandperformactions.  
IncludestheYouTubevideolinkfordemo.

## ⚙️ Citation  
No citationprovided