<!-- Original Repository Metadata
Repository: asimov
URL: https://github.com/BismuthCloud/asimov
Stars: 29
Language: Python
Description: A Python framework for building AI agent systems with robust task management in the form of a graph execution engine, inference capabilities, and caching.  We support advanced features like State Snapshotting, Middleware, LLM Directed Graph Execution, Open Telemetry Integrations and more.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Autonomous
Summarized on: 2025-08-01 11:09:48
-->

# Asимов Agents (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/BismanthCloud/asymov  

## 🧩 Category  
**PrimaryCategory: Planning&Reasoning**  
- Systemsfocusedonplanning,reasoning,andlogicaldecision-makingcapabilities  
- ** Evidence**:Foundkeywords:inference,graphexecutionengine,taskmanagement,LLMintegration  
- Additionalrelevantcategories:Autonomous  

## ✍️ Description  
AsimowAgentsisapythonframeworkforbuildingAIagentsystemswithrobusttaskmanagementthroughagraphexecutionengine,inferencecapabilities,caching,andsupportformultipleLLMprovidersincludingAnthropic,Claude,AWSBedrock,OpenAI(Vertex),andOpenRouter.TheprojectaimsatprovidingaflexiblefoundationforautonomousAIsoftwaredevelopmentwithfeatureslikestate(snapshotting,middleware,opentelemetryintegrations,toolcalling,tokentracking,promptcaching,etc.  

## 💡 Paper Source  
No paper sourcementioned  

## ⚙️ Method/ Approach  
AsimoAgentsemploysa modulararchitecturecomprisingthreecorecomponents:  
1. GraphPrimitives:Managestaskexecutionflowanddependenciesusingnodestructureswithconfigurationsforparallelprocessing,conditionalbranching,retrymechanisms,dependencychains,etc  
2. InferencClients:SupportsmultipleLLMswithfeatureslikemessageformatting,responsestreaming,toolfunctioncalling,opentelemetryinstrumentation,promptcache,tokenusageaccounting,errorhandling  
3. CachingSystem:ProvidesRedis-basedkey-valuestoragemessagesqueuing,namespacemanagement,bulkoperations,asyncinterface,andsnapshottingofagentstate,taskstatus,executionhistory  

TheframeworksupportsadvancedfeatureslikeLLM-directedflow,automaticcleanup,partialcompletionstates,timeoutmanagement, anddynamicnodeadditionduringexecution.  

Keytechnicalapproachesinclude:  
- Graph-basedtaskexecutionwithconditionalbranchingsandflowcontrol  
- Modulardesignwithdifferentmoduletypes(SUBGRAPH,EXECUTOR,FLOW_CONTROL)  
- IntegrationwithmultipleLLMprovidersthroughcommoninterfaces  
- Statepersistencethroughsnapshottingmodes(NEVER,ONCE,ALWAYS)  
-CacheabstractionwithRedisimplementation  

## 👨‍💻 How toUse  
1.Installthe package:  
```bash  
pip install asymov_agents  
```  

2.Accessdocumentationandexamples:  
[Check these docs]( https:// github .com /Bismuth Cloud /asimov /tree /main /docs )whichshowofftwobasicexamplesthatshouldbeenough togetyouexperimenting!  

3.UsageExample:  
ImplementanagentwithgraphprimitivesandLLMinferenceclients:  
```
from asimow_agents import Task, NodeConfig, ModuleType, AgentModule  

# Define a simple task  
task = Task(name="example_task", objective="perform calculation")  

# Configure a node  
node_config = NodConfig(  
    parallel=True,
    condition=" task.ready",
    retry_on_failur=True,
max_retries =3,
max_visits =5,
inputs=[" data"],
outputs=[" result"]
)  

# Create an agent module  
class ExampleModule(AgentModule):  
    def __init__(self):
        super().__init__(
            name="example_module",
            type=ModuleType.EXECUTOR,
            config=node_config,
            dependencies=[],
            input_mailbox="input_queue",
            output_mailboxes="output_queue"
        )  
```  
4.FurtherdocumentationcanbedevelopedbycontributingPRs.  

 ## 📌 Citation  
No citationprovided