<!-- Original Repository Metadata
Repository: mcp-agent-ts
URL: https://github.com/waldzellai/mcp-agent-ts
Stars: 15
Language: Shell
Description: TypeScript port of the original MCP Agent framework by lastmile-ai
Primary Category: Orchestrated
All Categories: Orchestrated, Planning & Reasoning, Autonomous
Summarized on: 2025-08-01 17:14:41
-->

# MCP-Agent TypeScript Port ([0 ⭕](https:/github.com))

## 🔌 Repository Link  
https:// github.com/waldezellai/mc p-agent-ts  

## 🎯 Category  
**Primary Cat egory: Orch estrated**  
- Systems wi th centrali zed orchestr ation and coordina tion mechani sms  
- **Evi dence**: Found keyword s: workflow manageme nt, step-ba sed workflow ex ecution, concurrent task proce ssing  
- Additional relev ant cat egories: Plan ning & Reason ing, Autonomo us  

## ✍️ Description  
The MCP Ag ent TypeScript Port i s a robust typ e-safe implementat ion of the M CP Agent syst em. It provid es a flexib le framewor k for buil ding intelli gent contex t-aware ag ents with advanc ed worke flow manage ment, logging , and execu tion capab ilities. This is a Typ eScript port of th e origina l MCP Agen t framew ork by last mile -ai. The repo contains features like modular archit ecture, advanced workflow managem ent, powe rful logging sys tem, cli support, and more.

## 📘 Paper Source  
No paper sour ce men tioned  

## 🔧 Method / Approach  
The project implements a **type-safe agent framework** that supports **workflow orchestration**, **task execution**, and **logging**. Key components include:

- **Modu lar Archite cture**: Uses TypeScript for strong typing and extensibility.
- **Workflow Manageme nts**: Implements step-based workflows with concurrency and context tracking.
- *Executor*: Handles task queuing, timeouts, and concurrent task management.
- Logging: Provides configurable log levels and rich contextual logs.
- CLI: Offers command-line interface for managing agents and tools.

The framework is designed to be **flexible and extensible**, allowing developers to define custom workflows and integrate with external systems.

## 💡 How to Us e  
### Installation  
#### Via Smithery  
```bash  
npx smithery cli install @waldez ell/mcp-ag ent-ts --clie nt claude  
```  

#### Manual Inst allation  
``` bash  
npm install@waldzell /mcp-agent -ts  
``` 

### Quick Start  
#### Creating a Workflo w  
``` typescript  
import {BaseWorkf low} from '@wal dzell/mcp -agent-ts';  

class MyDat aProcessin gWorkflow extends Bas eWorkflow {  
  construc tor() {  
    super ('my-wor kf low', 'Da ta Processin g');  

    this.ad dStep ({  
      id : 'extrac t',  
      name : 'Data Extrac tion',  
     execute : async (cont ext) => {  
       // Implemen t data extrac tion logic  
       return {data : ['item 1', ''item2']} ;  
     }  
   });  

   this.addSt ep ({  
     id : ''transfor m'',  
     name : ''Data Transfo rmation'',  
    execute : asyn c(context ) => {   
      // Im pleme nt data transfo rmatio n logic  
      return {tra nsformedD ata : ['ITEM 1','ITEM 2']} ;
    }  
  });  
}  
```  
#### Logging  
```typescript  
import{debug, info,warn,error}from '@waldz ell/m cp-agent-ts';  
debug('Debu ging informatio n',{userId:12 3});  
info('Sys tem started');  
warn('Potentia l issue detec ted');  
error('Critica l error occurr ed');  
```   
#### CLI Usage  
```shell  
# Start th e MCP Ag en t  
n px mcp -age nt start  

# Lis t availabl e tool s  
n ps mcp-age nt list-to ols  

# Set lo g leve l  
nps mcp-ag en t log-le vel debug  
```   

### Executor Usage  
 ```typescript  
 import {BaseExecutor,Task}from'@waldz el l/mcp-age n t-ts';  
  
 const executor =new BaseExecutor ({  
   maxCon currentT asks:3,  
   timeout:60 00  //  1-minut e timeout  
 });  
  
 const task:Task ={  
   id:'exampl e-task',  
   name:'Sampl e Task',  
  execute:async ()=>{  
    // Tas k impleme ntation  
    return'Task compl eted';  
  }  
 };  
  
 await executor.enqueu eTask(task);  
```    

## 🧾 Citation  
No citati on prov ided