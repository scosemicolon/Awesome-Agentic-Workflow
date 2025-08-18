<!-- Original Repository Metadata
Repository: agentic-mcp-client
URL: https://github.com/peakmojo/agentic-mcp-client
Stars: 33
Language: Python
Description: A standalone agent runner that executes tasks using MCP (Model Context Protocol) tools via Anthropic Claude, AWS BedRock and OpenAI APIs. It enables AI agents to run autonomously in cloud environments and interact with various systems securely.
Primary Category: Single Agent
All Categories: Single Agent, Planning & Reasoning, Autonomous
Summarized on: 2025-08-01 10:06:21
-->

# AgENTIC MCP Client 0 �洙

## 🔊 Repository Link  
https:// github.com/ peakmo jo/agentic -mcp -client  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  
- ** Evidence:**Foundkeywords:oneagent,standaloneagent  
- Additionalrelevantcategories:Planning&Reasoning,Autonomous  

## ✍️ Description  
Agentic MCPClient is a standalone agentrunner that executestasksusingMCP(ModelContextProtocol)toolsviaAnthropicClaude,AWSBedRockandOpenAIapis. ItenablesAIagents torunautonomouslyincloudenvironmentsandinteractwithvariousystemssecurely. Theprojectincludesabasicagentdashboard, supportforbothAnthropicandOpenAIModels, andsessionlogging. ItalsofeaturesaninteractivewebdashboardwithAPIdocumentation.  

## 🔍 Paper Source  
No papersource mentioned  

## 💡 Method/ Approach  
TheprojectimplementstheModelContextProtocol(MCP),whichprovidesastandardizedwayforapplications tosharecontextualinformationwithlanguage models,exposetoolsandcapabilities, andbuildcomposableintegrations. TheagentworkerusesJSON-RPC2. 0messages tocommunicatebetweenhosts(LLMapplications),clients(connectorswithinapplications),andservers(servicesthatprovidecontextandcapabilities). Theapproachinvolves:  
1. InitializingMCPclientsforavailabletools  
2. Sendinginitialtaskmessage toselectedmodel  
3. Processingmodelresponses(toolcallsortext)  
4. Executingtoolscalledbythemodel  
5. Repeatinguntiltaskcompletionormaximumiterations  
6. ShutingdownallMCPclient  

ThearchitectureisbasedonDockercontainersforMCPtools, allowingremoteexecutionoftasks onmacOSsystems. ThecodebasesupportsconfigurationthroughJSONfiles, enablingcustomizationofinferenceserversettingsandMCPtooldefinitions.  

### KeyComponents:  
- AgentWorker: CorecomponentthatexecutesagentstaskswithMCPsupport  
- Dashboard: Webinterfaceformonitoringagentprogressandmanagingtasks  
- MCPTools: DefinedasDockercontainersthatcanbeprovisionedandmanaged  
- ConfigurationFiles: `config. json` forserverconnections and`agent_worker_task. json ` forindividualtasks  

## ⚙️ How toUse  
### InstallationSteps:  
```bash  
1.Clone therepository: git clone https:// github. com/ peakm ojo/ag entic -m cp -clie nt  
2.Setupdependencies: uv sync  
3.Create an agent_ worker_ task. json file with taskdefinition  
4.Run the agent worker: uv run agent ic_ mcp_ client/agent_ worker/run. py  
```  

### ExampleConfigurationFile (`agent_worker_t ask.json`):  
```json  
{  
    "tas k": "F ind all imagefiles in thecurrentdirectory andtellme theirsizes",  
    'model': "cla ude-3 -7 -sonn et-2 02 50 21 9",  
     "system_p rompt": "Y ou are ahelpfulassist ant thatcompletes tasks usingavailabletools.",  
     'verbose': true,  
     max_iterations: 1 0  
}  
```  
### ExampleInferenceServerConfig (`config.json`) :  
``` json  
{   
    "in ference_s erver": {  
        "base_u rl": "ht tps://api. anthr opic. com/v1/",  
         "api_k ey": "YO UR_API_KEY_H ERE",  
          "use_b edrock": tru e,  
           "aws_r egion": " us-east- 1",  
            "aws_a ccess_k ey_i d": " YOUR_A WS_ACCESS_KEY",  
             "aws_s ec ret_ac cess_k ey ": " YOUR_ AWS_S ECRET_KEY"  
    },  
    mcp_servers: {  
       "m cp-remote -macos-use": { ... },  
       ...  
    }  
}   
```  

To run the dashboard:  
```
 cd dashboard  
 npm i  
 npm run dev  
``` 

Dashboard URL: http:// localhost:3 00 0 | APIDocumentation: http:/ /localhost: 30  0  /api-docs  

## ❓ Citation  
No citationprovided