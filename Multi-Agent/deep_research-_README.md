<!-- Original Repository Metadata
Repository: deep_research-
URL: https://github.com/omni-georgio/deep_research-
Stars: 167
Language: Python
Description: A multi-agent AI research system designed to know what it knows (and doesn't know) when conducting research and creating content.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Planning & Reasoning, Reflection & Adaptation
Summarized on: 2025-08-01 01:14:25
-->

# Welcome إلى Deep Research 0 ⌛

## 🔖 Repository Link  
https:// github.com/ omni -georg io /deep_research -

## 🧩 Category  
**PrimaryCategory: Multi -Agent**  
- Multi -agent systems withmultiple AI entitiesworkingtogether  
- ** Evidence**:Foundkeywords:multi-agent  
- Additionalrelevantcategories:Planning&Reasoning,Reflection&Adaptation  

## 📘 Description  
DeepResearch is a multi -agent AI researchsystemdesigned to enableagents to understandwhattheyknow(anddon'tknow)whenconductingresearch. Theprojectaims to enhance theprocessofagentsacquiringinformationbyallowingthemtoreasonabouttheirknowledgegaps, similar tohumanreasoning. The system includesa series of specializedagents suchasResearchIntelligencePlanningAgent,DeepSearchAgent,ReportCreatorAgent,andJudgeAgent, all workingtogetherwithin acoordinatedworkforcearchitecture. A diagramillustratingthe system architectureis included, alongwith a YouTube demovideo.

## 🖋️ Paper Source  
- ["TickingAlltheBoxes:GeneratedChecklistsImproveLLMEvaluationandGeneration"](https:/ /arxiv .org /abs /24 10 .03 60 8)byJonathanCook  
- [NVIDIAsNemotron -4  3 40 BRewardModel](https:/ build .nvidia .com /nvidia /nemotron  -4 -34 0 b -reward )

## 🔍 Method / Approach  
The system is built upon[CAMEL -AI'sWorkforce system ](https:/ docs .camel -ai .org/ key_modules /workforce .html ),whichprovides arobustframeworkforcoordinatingmultipleAIagents. Theapproachinvolves fivekeycomponents:  

1. **Recipes**: Detailedinstructionsfortheresearchprocess, specifyingrequiredinformation,outputformat,exampleoutputs,researchparameters.  
2. **ResearchIntelli gencePlanningAgent**:Analyzesinputcontentagainstreciperequirements,mapsknownvsunknowninformation,createsstructuredresearchplans,identifiesgapstobefilledthroughresearch.  
3. **DeepSearch Agent**:Executesresearchplans,strategicallyusesGooglesearch,verifiesinformationfrommultiple sources,documentsfindingsandconfidencelevels.  
4. **ReportCreator Agent**:Combinesoriginalcontentwithresearchfindings,followsrecipeformatrequirements,maintainsclearsourcing,highlightsanycurrentuncertainties.  
5. **TheJudgeAgent**:Evaluatesoutputcompleteness,checksadherence tore cipe,validatesinformationaccuracy,providesspecifiedqualitymetrics.  

The system relies onexternalAPIs suchasOpenAI,GPT- 4,Claude,GoogleCustomSearch, andemploys a modular architecture for flexibility and scalability.

## 💡 How toUse  
### Installation  
1. Clonerepository:  
```bash  
git clonehttps:// git@github.com /your -username /deep -research .git  
cd deep -research  
```  
2.Installdependencies:  
 ```bash  
 pip install - r requirements .txt  
 ```  
3.Create`.env`filewithAPIkeys:  
 ```
 # Required APIKeys  
 OPENAI_API KEY = sk -...  ## YourOpenAI APIkey  
 ANTHROPIC APIKEY = sk- ant -...   ## YourAnthropic APIkey  

 # GoogleSearchConfiguration  
 GOOGLE APIKEY=AI za ...  ## Y ourGoogle APIkey   
 GOOGLE CX ID=...   ### YourCustomSearchEngineID  

 # OptionalConfiguration  
 MODEL NAME =gpt -4   ## Defaultmodel tou se  
 TEMPERATURE=0 .7   ##Defaulttemperaturesetting  
 MAX TOKENS= 4 500   ##Maximumresponselength  
 ```

### Usage  
The toolacceptstwomaininputs:  
```
 {
     "content ": "", #Contenttoberesearched / analyzed  
     "recipe _id ": "2 36 33 87 93 97 24 " #OptionalrecipeIDfromdatabase  
 }
 ```

## 🗂 Citation  
No citationprovided