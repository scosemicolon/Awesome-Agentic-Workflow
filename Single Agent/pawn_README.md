<!-- Original Repository Metadata
Repository: pawn
URL: https://github.com/Logarithm-Labs/pawn
Stars: 9
Language: Python
Description: Precompiled Agents Workflows Network (P.A.W.N.) for building AI crypto multi agents systems.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 23:11:51
-->

# Precomputed Agents Workloads Network (PAWN) (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/ Logarithms-Labs/ pawn  

## 🧩 Category  
**PrimaryCategory: Single-Agent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
PAWN (PrecompiledAgentsWorkflowsNetwork) is amultipackageprojectthatprovidesprebuiltagentworkflowsforblockchainandcryptocryptocurrenciesagents.PAWNworkflowsareimplementedusing[LanggraphSupervisor](https://${github.com}/langchain_ai/langgraph_supervisor_py),ensuringmaximumcomposabilityforagentsystems.PAWNalsoallowsseamlessintegrationwithvariousagentframeworks,suchas[GOAT](${github.com}/${goat-sdk}/${goathree}#${supportedtoolsandframeworks}).  

TheprojectincludesdiagramsandschematicsillustratinghowtointegratePAWNworkflowsintoexistingagentbasedsystems,includinga"Supervisor-BasedSystem"diagram,a"WorkflowasaTool"diagrams,andan"IndependentService"diagrameachshowingdifferentwaysPAWNcanbeused.  

## 💡 Paper Source  
No paper sourcementioned  

## ⚙️ Method/ Approach  
PAWNgivesusersmultiplewaystoincorporateprecompiledagentworkflowsintheirprojects:  

1. **Integration withExistingSupervisorBasedSystems**: UserscanattachPAWN'sprecompiledworkflowstotheirownsupervisor-basedagentarchitecturebyusingtheprovidedcodeexamples.  

2. **UsingWorkflowasATool(AgentasAToolsPattern)**: PAWNworkflownamespacecanbeutilizedastoolswithinotheragentframeworkssuchasOpenAI'sagentsdk.  

3. **RunningWorkflowasStandaloneFastAPIServer**: UserscandeplomentirePAWNworkflowasRESTfulAPIviaFastAPIorfastMCP.  

ThecoremethodologyreliesonLanggraph'sSupervisorpattern,whichenablesmodular,composableagentworkflowns.  

 ## 🛠️ How toUse  
### Installation  
Installthebasepackagealongwithonlythedependenciesthatyouneed:  

- **Basicalinstallation:**  
```bash  
pip installpawn- ai  
```  

- *Installationwithspecificsubmodule(e.g.,llamafeeworflow)*:  
``` bash  
pipinstall'pawn- aillamafeed_worf low'  
```  
- *Installationswithmultiplesubmodules*:  
``` Bash  
pipinstal'pawn-aigoat_evworflow,goatsolana_workflow]'  
``` 

### Usage Examples  
#### 1.IntegratingwithExistingSupervisorbasedSystem  
``` python  
from pawn. llamafeed_workflow importLlamaFeedWorkflo w  

team1=...  
team2=LlamaFeedWorflow()  

custom_workflo w=create_supervisor(  
    agents= [team1.team2.workflow],  
    model= model,  
    prompt=(  
        "Yousareateamsupervisormanagingthree teams:"  
        ...  
    )  
)  
```   

#### 2.WorkflowasATooldemo  
```python  
importasyncio  

from agentsimportAgent,Runner,function_tool  
from pawngoat_evmmworflow importEVMAgneticWorkflow  

@function_to ol  
def get_pr ice(symbol:str)->float:  
    workflow:Hyp erliquidWorkflow=HyperliquidWorkflow()  
    response=workflow.invoke(f"Whatisthepriceof{symbol}?")  
    ...  
returnresult  

agent=Agent(  
   name="Pr iceFetcher",  
   instructions="Yousharehelpfulagentthatcanfetchpriceofcrypto.",  
   tools=[ get_price ],  
)  

async defmain():  
   result=awaitRunner.run(agent,input="Whatis thepriceofbitcoin?")  
   print(result.fina l_output)  

if __ name__ =="__main__":  
   asyncio.run(m ain())  
```    

#### 3.StandaloneFastAPIServerExample  
``` Python  
from fastap i importFastAPI  
from pa wn.goat_evmmwor flow importEV MAgnet icWorkflow  

app=FastAPI()  
workflow=EVMAgneticWorkflow()  

@app.post("/")  
def invoke_workf low(payload:dict):  
   return workflow.invok e(payload)  
 ```  

## 👨‍💻 Citation  
No citationprovided  

---  
*Note: The repository has no stars, indicating limited community engagement at this time.*