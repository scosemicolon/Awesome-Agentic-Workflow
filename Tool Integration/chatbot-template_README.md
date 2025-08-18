<!-- Original Repository Metadata
Repository: chatbot-template
URL: https://github.com/minhbtrc/chatbot-template
Stars: 25
Language: Python
Description: A modular backend framework for building AI chat applications powered by large language models (LLMs)
Primary Category: Tool Integration
All Categories: Tool Integration, Autonomous, Human-in-the-Loop
Summarized on: 2025-08-01 12:38:36
-->

# LLLM ChatbotBackend Framework (1 ⭐)  

## 🔕 Repository Link  
https:// github.com/minhbt rc/chatbot-temp late  

## 🧩 Category  
**PrimaryCategory: ToolIntegration**  
- Projectsthatintegratewithexternaltools,APIs,orthird-partyservices  
- **Additionalsignificantcategories**:Autonomous,Human-in-the-loop  

## ✍️ Description  
Thisprojectprovidesamodular,production-readybackendframeworkforbuildingAIchatapplicationspoweredbylarge languagemodels(LLLMS).ItusesFastAPIanddependencyinjectiontoenableflexibleintegrationwithmultipleLLMproviders,supportsmultipleexperttypes,andsupportsadvancedfeatureslikeRetrieval-AugmentGeneration(RAG),websearchcapabilities,andsynchronousoperationsthroughServer-SentEvents(SSE).  

## ❓PaperSource  
No paper sourcementioned  

## ⚙️ Method/ Approach  
Theframeworkemploysa modulararchitecturebasedonFastAPI,whichenablesasynchronousoperationandautomatedOpenAPIdocumentation.Thecoremethodologyincludes:  
- IntegrationwithmultipleLLLMProviders(OpenAI,AzureOpenAI,LlamaCpp(VertexAI))  
- Implementationofdifferentexpertmodes(QNA,RAG,DeepResearch)  
- SupportforpersistentmemorymanagementusingMongoDB,SQL,orin-memorystorage  
- StreamingresponsesviaSSE  
- Extensibletoolsystemforcustomtoolintegration(websearch,PDFprocessing,vectorstorage)  
Thearchitectureisdesignedforscalability,reliability,andmaintainabilitythroughdependencyinversionpatternandcleancomponentdesign.  

## 💡 How toUse  
### Prerequisite  
- Python3. 12+  
- MongoDB(optional)  
-[uv]( https:// github. com/astral- sh/uv ) - FastPythonpackageinstaller  

### Installation  
1. Clonerepository:  
   ``` bash  
   gitclone<repository-url>  
   cdbackend  
   ```
2. Installdependencies:  
    ``` bash
    uv v env  
    source . ven v / bin / activate (Unix/macOS)  
    or  
    . venv \ Scripts \ activate (Windows)  
   
    uv pipinstall-rrequirements.txt  
    ```
3. Setupenvironmentvariables:  
     ``` bash    
    MODEL_TYPE = OPENAI  
    OPENAI _ API_KEY = your_openai_ key  
    BASE_MODEL NAME = gpt- 3 . 5 - turbo  
    MONGO URI = mongodb://localhost : 27 01 7 / chatbot  
    PORT = 80 8 0  
    LOG LEVEL = INFO  
    ```

## 🔄 UsageExamples  
### RunAPI Server  
``` bash  
pythonapp.py  
```  
AccessAPIathttp://localhost:/80/80withdocumentationathttp:/localhost:/ 8 / docs  

### CLIUsage  
**QNABot**  
```bash  
pythoncli.py--modeqna  
```  

**RABot**(Document-AwareChat)  
``` Bash  
python cli. py --moderag--documentpath/todocument. pdf  
``` 

**Deep ResearchBot**(WebSearchCapable)  
```
python cli .py --modedeepresearch  
```