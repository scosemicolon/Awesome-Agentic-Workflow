<!-- Original Repository Metadata
Repository: dynamiq
URL: https://github.com/dynamiq-ai/dynamiq
Stars: 915
Language: Python
Description: Dynamiq is an orchestration framework for agentic AI and LLM applications
Primary Category: Orchestrated
All Categories: Orchestrated
Summarized on: 2025-07-31 21:14:24
-->

# DynamiQ (0 stars)

## 📘 Repository Link  
https:// github.com/dynam iq-ai /dynam iq  

## 🧩 Category  
**PrimaryCategory: Orch estrated**  
- Systemswithcentralizedorchestrationandcoordinationmechanisms  
- ** Evidence**:Foundkeywords:orchest ration  

## 💡 Description  
DynamiQ is an **orchestra tion framework foragenticAI andLLMapplications**, designed to streamlinethe developmentofAI-poweredapplications. It specializesin orchestratingretrieval-augmen tedgeneration(RAG)andlarge languagemodel(LLM)agents. The repository includes a logo, documentation links, and examples demonstrating its capabilities in handling both simple and complex workflows involving LLMs and external tools like E2BCodeInterpreter.  

## ✍️ Paper Source  
No paper sourcementioned  

## 🔧 Method/ Approach  
Dynam iQ provides a modular framework for building and managing AI workflows by allowing users to define nodes (such as LLM calls, agents, and tools), connect them through prompts and connections, and execute them sequentially or in parallel. Key features include:  
- Support for **LLM-based agents** (like `ReActAgent`) that can interact with external tools (e.g., E2BSandbox).  
- Integration with popular models such as GPT-4 via OpenAI connections.  
- Asynchronous execution support for complex tasks.  
The architecture emphasizes **modular design**, enabling users to compose workflows dynamically while maintaining control over inputs, outputs, and execution flow.  

### Core Components:  
1. **Nodes**: Represent individual operations (e,g., LLM call, tool invocation).  
2. **Connections**: Handle authentication and model-specific configurations.  
3. **Agents**: Enable task-solving through reasoning and interaction with tools.  
4. **Workflows**: Allow composition of multiple nodes and agents for parallel or sequential execution.  

This makes it suitable for applications requiring **complex AI orchestration**, such as RAG pipelines, multi-step reasoning, and interactive coding environments.  

---

## 🛠️ How toUse  
### Installation  
Install via pip:  
```bash
pipinstall dynami q
```  
Or build from source:  
 ```bash
 gitclone https:// github .com /d ynami q - ai /d ynam iq .git  
 cd dynami c  
 poetry install  
 ```

### Usage Example: Simple L LM Flow  
```python  
from dynam iq.nodes.llm s.openaiimport OpenAI  
from dynam iq.connections import Op enAI as Op enA ICon nection  
from d ynamiq.p rompts import Prom pt, M es sage  

# Define prompt template  
prompt_template =" Translate the followingtext intoEnglish: {{text}}"  
prompt =Prompt(messages=[Mes sage(content=prom pt_temp late, role= "user")])  

# Setup LLM  
llm=Open AI(  
    id= "openai ",  
    connection =Op enAIConn ection(api_key= "OPENAI _API_KEY "),  
    model= "gpt -4o ",  
     temperature= 0. 3,  
    max_token s=1 00 0,  
   prompt=prom p t  
)  

# Run LLM nod e  
result=ll m.run(  
   input_data={  
       "text ": "Hola Mund o!"  
   }  
)  
print(result.out put)  
```  

### Example: Async ReAct Ag ent with E2 B Tool  
```pyth on  
from dy nam iq.nodes.l lms.opena i import Open AI  
from din amiq.conne ctions import O penAI as O penA IConn ections, E 2B a s E2 BC onn ection  
fr om dynami qu.nod es.ag ents.reac t import ReAc tAg ent  
from dn am iq.nodes.to ols.e2 b_san dbox import E  2BI nterpreterTool  

e2bt ool = E 8BInterpre terTool(connection=E2BC onnection(api_key = "E2 B_API_KEY "))  
ll m = Open AI(...)  
agent =ReActAg ent(..., tools=[ e2b_to ol ])  

async def ru n_async_agent():  
    resu lt = await agen t.run(input_data={"input": "..."})  
    print(res ult.output.get ("conten t"))  

if __na me__ == "_ main _":  
    asyncio.r un(run_async_agent())  
``` 

---

## ✅ Citation  
No citationprovided