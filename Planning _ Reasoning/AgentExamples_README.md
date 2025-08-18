<!-- Original Repository Metadata
Repository: AgentExamples
URL: https://github.com/rachedblili/AgentExamples
Stars: 33
Language: Python
Description: A collection of different implementations of the same agent to show differences in frameworks.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Multi-Agent
Summarized on: 2025-08-01 09:58:50
-->

# AgentFrameworkComparisonProject (0⭐)

## 🌐 Repository Link  
https:// github.com/racedblili /AgentExamples  

## 🧩 Category  
**PrimaryCategory: Planning&Reasoning**  
- Systemsfocusedonplanning,reasoning,andlogicaldecision-makingcapabilities  
- ** Evidence:**Foundkeywords:decisionmaking  
- Additionalrelevantcategories:Multi-Agent  

## ✍️ Description  
Thisprojectprovidesaframeworkforcomparingdifferentagentimplementationsthroughaunifiedinterfaceandusecase.Theprojectincludesexamplesofagentsimplementedusingvariousframeworks,suchasLangChain,OpenAI,CrewAI,LangGraph,Pydantic,LLama-Index,AtomicAgents,andalsoAnthropic.ItfeaturesaStreamlitUItofacilitateinteractionwiththeagentsandcomparetheirbehavior.Theexampleagentisasimpledecision-supportagentthatuseswebsearchanddatetoolsduringitsdecision-makingprocess.  

## 🔍 PaperSource  
No papersourcementioned  

## 💡 Method/ Approach  
Theprojectemploysa**commoninterface**acrossmultipleagentframeworkstoenablecomparisonoftheirapproaches.EachframeworkisimplementedthroughseparatePythonmodules(e.g.,`langchain_ agent.py`, `openai_ agent. py`).Thecoremethodologyinvolves:  
- Defininga**standardizedagentinterface**forallimplementations.  
- Integratingtoolslike**websearch**(viaTavilypoweredbySerperAPI)and**dateutilstool**.  
-Theagentfollowsareference**decision-makingmodel**fromTheDecisionLab.  
-A**Streamlitfrontend**allowsusersinteractwithagentsandviewresponses.  

Theprojectsupportsmulti-agentsystems(e.g.CrewAI),thoughitfocusesonsingle-agentcomparisons.  

### KeyTechnicalComponents:  
1. **AgentImplementations**: EachframeworkhasitsownmodulewithspecificAPIintegration.  
2. **StreamLitApp**: ProvidesGUIforagentinteractionandcomparison.  
3. **ToolIntegration**: Websearchanddatetimeutilitiesareusedtoenhanceagentfunctionality.  

 ## 🚘 How toUse  
### InstallationSteps:  
```bash  
git clonehttps://ghub.com/ratchedblili/Agen tExamples  
cd AgentExample s  
pip install-rrequirements.txt  
```  

### SetupEnvironmentVariables:  
Create`.env`filewith:  
```
TAVILI_API_KEY=yourkeyhere  
OPENAI_ API_KEY= yourkeyhere   
ANTHRO PIC_API_KEY=y ourkeyhere
```  

RuntheStreamlitapp:  
 ```bash  
 streamlit runagent-ui. py  
```  
Alternatively,runagentsdirectlywithoutGUI:  
 ```
 python langchain_agent. py
```  
### UsageExamples:  
SelectanagenttypeviaStreamlitsidebar,entermessageintochatinputfield,viewresponsehistory.  

 ### RequiredDependencies:  
 - Streamlit  
 - LangChain  
 - Pydentic  
 - TavilyserperAPI  
 - OpenAI/AnthropicAPIs  

## ⚙️ Citation  
No citationprovided  

---  
**Note:** Theprojectisdesignedfordevelopersinterestedincomparingagentframeworksandtheirimplementationpatterns,particularlythoseworkingwithlarge-language-models(LLMs)andmulti-agentarchitectures.