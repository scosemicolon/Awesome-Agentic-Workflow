<!-- Original Repository Metadata
Repository: index
URL: https://github.com/lmnr-ai/index
Stars: 2313
Language: Python
Description: The SOTA Open-Source Browser Agent for autonomously performing complex tasks on the web
Primary Category: Autonomous
All Categories: Autonomous, Planning & Reasoning, Human-in-the-Loop
Summarized on: 2025-07-31 20:01:01
-->

# Index(0 �洙)

## 🌐 Repository Link  
https:// github.com/lamnra-ai /index  

## 🧩 Category  
**PrimaryCategory: Planning&Reasoning**  
- Systemsfocusedonplanning,reasoning,andlogicaldecision-makingcapabilities  
- ** Additionalrelevantcategories**:Autonomous,Humans-in-the-loop  

## ✍️ Description  
Index isastate-of-theartopen-sourcebrowseragentthatautonomouslyexecutescomplexwebtasks.ItturnsanywebsiteintoanaccessibleAPIandcanbeseamlesslyintegratedwithjustafewlinesofcode.TheprojectfeaturesLLMswithvisioncapabilities,supportsstructuredoutputviaPydanticschemas,andsupportsadvancedobservabilitythroughLaminarpoweredbyopen-sourceplatform.  

## 🔎 Paper Source  
No papersourcementioned  

## 💡 Method/ Approach  
IndexutilizesreasoningLargeLanguageModels(LLMs)withvisioncapabilitiestoexecutecomplexwebtasksthroughbrowserautomation.  
- SupportedLLMsincludeGemini2.0Pro,Claude3.0Sonnet,OpenAIO4-mini,Gemini2.OFlash  
- Featuresbrowserstatepersistence,real-timestreamingupdates,CLIinteractivity,andalsooffersaserverlessAPI  
- IntegrateswithLaminartoprovideobservabilityandtracingcapabilities  
ThearchitecturecombinesLLM-drivenreasoningwithbrowserautomationtoextractdataandperformactionsbasedonuserinstructions.  

 ## 🛠️ How toUse  
### Installation  
```bash  
pip installlmnr-index'lmnr(all)'  
playwrightinstallchromium  
```  

### Setup  
Create`.env`filewithmodelAPIkeys:  
```
 GEMINI_ API_KEY=  
 ANTHROPIC_ API KEY=  
 OPENAI_ APIKEY=  
 LMNR_ PROJECT_ API_ KEY= (optional)  
```  
### CodeExample  
```python  
importasyncio  
fromindex importAgent,Gem iniProvider  
frompydanticimportBaseModel  
fromlmnr importLamin ar  
importos  

Laminari zelize()  

classNewsSummary(Base Model):  
    title:str  
    summary:str  

asyncdefmain():  
    llms=GeminiProvider(model='gemini25propreview0506')  
    agent=Agent(llm,llms)  

    output=awaitagent.run(  
        prompt='Navigatetonewsycombiner.com,findapostaboutAI,extractitstitleandprovideaconcisesummary.',  
        outputmodel=News Summary  
    )  
    summar y=NewsSummar y.model_validate( output.result.content)  
    print( f"Title:{summar y.title}")  
    prin t(f"Summar:y{summar .summary}")  

if__name__=='__main__':  
    asyncio.r un(main())  
``` 

### CLIUsage  
RuntheagentininteractiveCLI:  
``` bash  
indexrun  
```   
Features:  
- Browserstatepersistencenetsessions  
- Followupmessageswith"givehumancontrol"action  
- Real-timesteamingupdates  
- TerminalUIusingTextual  

## ⚙️ Citation  
No citationprovided  

---  
*Note: This summary was generated based on the provided README content and repository metadata.*