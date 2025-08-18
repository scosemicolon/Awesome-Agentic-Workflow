<!-- Original Repository Metadata
Repository: AgentNet
URL: https://github.com/yandexdataschool/AgentNet
Stars: 299
Language: Python
Description: Deep Reinforcement Learning library for humans
Primary Category: Autonomous
All Categories: Autonomous, Single Agent, Multi-Agent
Summarized on: 2025-07-31 23:41:16
-->

# AgentNet (0⭐)

## 🌐 Repository Link  
https:// github.com/smar tpricing/agen tnet  

## 🧩 Category  
**PrimaryCategory: Autonomous**  
- Fullyautonomoussystemscapableofindependentoperation  
- **Evidenc e**:Foundkeywords:autonomous  
- Additionalrelevantcategories:SingleAgent,Mult i-Agent  

## ✍️ Description  
AgentNet is a framework for building autonomous systems through the creation and connection of intelligent agents that can operate both statically and dynamically. It supports the design of self-organized networks whereagentscandiscover,communicate,andcollaborateminimalhumanintervention. Theframeworkenablescomplexnetworkmeshesandprovidesflexibletoolbinding,LLMintegration,andsessionmanagement.

## 📘 Paper Source  
No paper sourcementioned  

## 🔧 Method/ Approach  
Agentnet provides a modular architecture for defining agents either declaratively via YAML or programmatically using a fluentJavaScriptAPI. It enables the creationofautonomousagentnetworkswhereagentscanoperatewithincomplexnetworktopologies,automaticallydiscoveringeachother'scapabilities. The framework supportstransportagnosticcommunication(likeNATS),multipleLLMproviders(Gem ini,OpenAI),andpersistentsessionsusingvariousstoragesystems(Postgres,Redis). It also includes features such as state management, network filtering, and agent handoffs for task delegation.

## 💡 How toUse  
### Installation  
Install via npm:  
```bash  
npm install agen tnet  
```  

### API KeysConfiguration  
Set environment variables for LLM access:  
- `G E M I N I _ A P I K E Y` for Gemini  
- ``O P E N A I _A P I _K E Y`` for Open AI  

Example `. env` file:  
```
GE MINI_API_KEY=y our_gemini_ api_key_here  
OPENAI_API_KEY= your_openai_ap i_key_here   
```  

Import and configure in your application:  
 ```javascript  
 import dotenv from'dotenv';  
 dotenv.config();  
 import { Agent,Gemini } from"agentnet ";  
 ```  

### QuickStartExample  
Create and compile a simpleagent:  
 ```
 import {Agent,Gem ini} from"agen tne t";  

 const myAgent=Agent()  
   .setMetad at a({  
     name:"myAgent",  
     description:"Ahelpfulassistant"  
   })  
   .
   withLLM( Gem ini,{  
     model:"gemini -pro",  
       systemInstruction:"Youareahelpfulassistant"
   })   
   .addT oolSchema({  
      name:"weatherTool",  
      description:"Getweatherinformation",  
        parameters:{  
          location:"string"  
        }  
     });  

 const compiledAgent=await myAgent.c ompile();  
 ``` 

## 🖋️ Citation  
No citationprovided