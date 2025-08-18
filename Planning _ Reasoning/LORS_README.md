<!-- Original Repository Metadata
Repository: LORS
URL: https://github.com/AIAfterDark/LORS
Stars: 5
Language: Python
Description: LORS (Local O1 Reasoning System) - A distributed reasoning framework using local LLMs for advanced prompt analysis and response generation through parallel processing pipelines. Implements multi-agent architecture with dynamic scaling for complex query processing.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Multi-Agent, Reflection & Adaptation
Summarized on: 2025-08-02 03:49:53
-->

# Local陈 O1Reasoning System(LORS)(0 ⌛)

## 🌐 Repository Link  
https:// github.com/AIAfterDark/L ORS

## ✅ Category  
**PrimaryCategory: Planning&Reasoning**  
- Systemsfocusedonplanning,reasoning,andlogicaldecision-makingcapabilities  
- ** Evidence:**Foundkeywords:reasoning,cognitive  
- Additionalrelevantcategories:Multi-Agent,Reflection&Adaptation  

## 📘 Description  
TheLocalO1Reasoningsystem(LORS)isadistributedreasoningframeworkthatimplementsanovelapproachtopromptanalysisandresponseresolutionusinglocalLargeLanguageModels(LLMs).InspiredbyOpenAI'so1architecture,LORSutilizesamulti-agentsystemwithdynamicscalingcapabilities,toprocesscomplexqueriesthroughparallelprocessingpipelinesofvaryingcomputationaldepths.Theprojectfocusesonanalyzingpromptsforcomplexity,domain-specificcontent,andleveragingdifferentagenttypesforfastanddeepreasoning.

## 🧾 Paper Source  
No papersourcementioned  

## 🔍 Method/ Approach  
LORSemploysastructuredmulti-agentsystemsarchitecturewiththefollowingcorecomponents:  

### ①PromptAnalysisEngine  
- Evaluateslinguisticcomplexitymetrics(suchassentencestructuredepth,namedentityrecognition,etc.)  
- Performsdomain-specificanalysisbasedonpredefinedcategories(technical,scientific,mathematicalandbusiness)  
- Usesaweightedscoresystemtoquantifyoverallcomplexity(C=Σ(wi*fi))  

###②DynamicAgentScaling  
- Adjuststhenumberoffastagents(llama3\.2)anddeepagents(llam3\.1)basedonthecomplexityscore  
- Example:Highcomplexityscores(80–10)triggermoredeepagentsforcomplextaskssuchasalgorithmicanalysis  

###3.AgentTypes  
- FastReasoningAgents(llama2):Optimizedforquickinitialanalysis,lowertokenlimits,response<2s  
- DeepReasoningAgens(llama1):Designedforin-depthanalysis,higheertokenlimits,response <5s  

###4.ProcessingPipeline  
- Asynchronouspipelineusing`asyncio`forparallelprocessing  
- Three-stagereasoningprocess:FastAnalysisAggregation→ContextEnhancement→DeepAnalysisIntegration  

###5.ResponseSynthesis  
- Combinesoutputfromfastanddeeprationalesthroughthoughtaggregationandcontextenrichment  
- StoresresponsesinJSONformatwithtimestamp,complexityanalysis,andastructuredresult  

## 💡 How toUse  
### PrerequisiteInstallation  
```bash  
pip installollama asyncio-rich textblobspacy nltk  
python -mspacy downloaden_core_web-sm  
```  

### BasicUsageCommand  
``` bash  
python local- o1-reasons.py - p "Yourcomplexqueryhere"  
```  
### ResponseStorageFormat  
``` json  
{  
    " prompt": " original_prompt",  
    “timestamp”: "ISO86-1 timestamp",  
     "complexit y_analysis": {  
         "score”: 76.5,  
         “features”: { ... }  
     },  
     “result”: {  
          "fast_analy sis": [...],  
          “deep_analysis”: [...],   
          "final_synth esis": "..."  
     }  
}  
``` 

## 🖋️ Citation  
No citationprovided  

---  
ThissummaryprovidesacomprehensiveoverviewoftheLORSproject,highlightingitsinnovativeapproachtodistributedreasoningsystemswithmulti-agentcollaborationanddynamicadaptability.