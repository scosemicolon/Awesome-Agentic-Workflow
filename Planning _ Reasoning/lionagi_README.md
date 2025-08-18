<!-- Original Repository Metadata
Repository: lionagi
URL: https://github.com/khive-ai/lionagi
Stars: 354
Language: Python
Description: AGI SDK
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Tool Integration
Summarized on: 2025-07-31 23:18:43
-->

# LIONS - LanguageInterOperableNetwork (0 stars)

## 🌐 Repository Link  
https:// github.com/k hive-ai /lionagi  

## 🧩 Category  
**PrimaryCategory: Planning&Reasoning**  
- Systemsfocusedonplanning,reasoning,andlogicaldecision-makingcapabilities  
- ** Evidence:**Foundkeywords:ReAct,reasonings,structuredresponses,multi-stepflows  
- Additionalrelevantcategories:ToolIntegration  

## ✍️ Description  
Lion AGI is an agentic intelligence SDK that enables orchestrated multi-stepAIoperationswithprecisecontrol. It allows integration ofmultipleLLMs,advancedReActreasoning,toolintegrations,customvalidations,andsafetychecksintoacohesivepipeline. The framework emphasizes structured responses using Pydant ic, observability through real-time logging and debugging, and support for multi-model orchestration.  

## 🔎 PaperSource  
No papersourcementioned  

## 💡 Method/ Approach  
LionsAGI employs a modular architecture centered around the concept of "Branch" which represents a conversation context. It integrates various AI models (e.g., OpenAI,Anthropic,ClaudeCode) and supports advanced reasoning patterns like ReAct, where Large Language Models (LLMs) can invoke external tools to perform tasks such as document reading and summarization. The system uses Pydantics for type validation and structured output formatting, ensuring consistency and clarity in AI-generated results. Key features include:  
- Multi-model orchest ration allowing seamless switching between different AI providers during workflows  
- ReAct-based reasoning with verbose chain-of thought analysis  
- Tool integrations for external action execution  
- Real-time observability and debugging capabilities  
- Support for asynchronous communication and concurrent processing  

## ⚙️ How toUse  
### Installation  
```bash
uv addlionagi # Recommended for dependencymanagement
pip installlionagi
```  
### QuickStartExample  
```python  
from lionag import Branch,iModel  

gpt_41=iModel(provider='openai',model='gpt--4. 1-mini')  
hunter=Branch(system='youareahilariousdragonhunterwhorespondsin10wordsrhymes.',chat_model=gtp_4l)  

response=await hunter.communicat('Iama dragon')  
print(response)  
```  
Output:  
```
"Youclaimtobeadragon,ohwhatabraggin'!"  
```  

### Structur edResponsesExample  
UsingPydanticforoutputvalidation:  
```py  
from pydan tic import BaseModel  

class Jok e(BaseModel):  
    joke:str  

res=awaithunter.communicate(  
    'Tellmeashortdragonjoke',  
    response_form at=Jok e  
)  
print(res.joke)  
```

Output:   
```
"Withfieryclaws,dragonshide theirlaughterflaws!"  
``  

### ReAc tandToolsExample  
Supports multi-stepreasoningwithexternaltools:  
Install reader tool:  
`pip install"lionagi)reader"`  

```python   
from lionagitools.types importReaderTool  

branch=Branch(chat_model= gpt_ o, tools=R eaderTool)  
result=await branch.ReAc t(  
   instruct={  
       "instruction":"SummarizemyPDFandcomparewithrelevantpapers.",  
       'context':{"paper_file_pa th":"/path/topaper.pdf"},  
   },  
   extension_allowed=T rue,  
   max_extensions =5,  
    verbose=Tru e,  
)  

print(result)  
 ```  

### Observabilit yandDebugging  
- Inspectingmessages:  
  ```python  
  df=branch.to_df()  
  print(df.tail())  
  ```
- Actionlogsdisplayeachtoolcall,argum ents,outcomes  
- Verbo seReActprovideschain-of-think analysis  

### Multi-Mode lOrchestrationExample  
Switchingbetweenmodelsduringworkflow:  
 ```python   
sonnet=iModel(  
  provider='anthropic',  
  model='claude--3- 5- sonnet- 2 02 41 0 22',  
max_tokens= 1  00 0,  
 )  

branch =Branch(chat_m ode l=gpt_ 4 1)  
analysis=awaitbranch.communicate('Analyzethese stats',chat_model= sonnet)  
 ```

### ClaudeCodeIntegration  
SupportforAnthropic'sClaudeCodeSDK,enablingautonomouscodingcapabilites:  
Installation:  
 `pip install"Lionagi[read er]"`  

Usage example:  
Create a coding model:  
 ```
def create cc_model():  
    returniModel( provider='cla ude_code',endpoint='query_cli',model= 'sonnet',verbose_output=True)  
 ```
Start a codingsession:  
 ``  
orchestrato r=Branch(ch at_model=create cc_model())  
response= await orchestrato r.communicate ("Explaine thearchitectureofprotocols,operations, andbranch")  
 ``  

## 👨‍💻 Citation  
No citationprovided