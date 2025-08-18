<!-- Original Repository Metadata
Repository: daydreams
URL: https://github.com/daydreamsai/daydreams
Stars: 484
Language: TypeScript
Description: Daydreams is a generative agent framework for executing anything onchain
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-07-31 22:25:19
-->

# 0 ⚡

## �ink Repository Link  
https:// github.com/day dreamsai /daydream s

## 💫 Category  
**PrimaryCategory: Autonomous**  
- Fullyautonomous systems capableof independentoperation  

## 📘 Description  
Daydreamsis a lightweight TypeScript framework for buildingautonomous AI agents withpersistentstate andmulti-contextcapabilities. It enables the creation of stateful agents that can manage multiple conversations and contexts simultaneously, supporting long-running workflows. The framework is designed to run in both Node.js andbrowserenvironments, and it offers compatibility with various AI providers and platforms. A central image titled "Daydream s.png" is included, likely representing the framework's logo or conceptual overview.

## 🔍 Paper Source  
No paper sourcementioned

## ⚙️ Method/ Approach  
Day dreamsis built around a **multi-context system**, allowing agents to manage multiple statefu lconversations and contexts at once. Its core features include **long-running state persistence**, which enables agents to retain memory andcontext across sessions. The framewor kis **framework agnostic**, integrating seamlessly with popular AI toolkits like LangChain and Verc el AI SDK. It supports **universal compatibility** across Node.js,browsers,Deno,Bun, and edgeruntimes. The lightweight design ensures minimal dependencies and tree-shakability, while its modular structure allows developers to use only what they need. The system also provides **streaming support** and **event-driven architecture**, making it suitable for real-time applications and complex task management.

## ⛵ How toUse  
### Prerequisit es  
- Node.js 1 8+  
- TypeScript 4 .5+  
-LLM API key from anysupported provider  

### Installation  
```bash  
npm install@daydreamsa i/core  
# or  
yarnadd@dayd ream sa i/core   
# or   
pnpmadd@da ydreams ai/core  
```  

### Example Usage  
```typescript  
import {createDreams , context} from"@daydream sa i/cor e";  
import{anthropic}from"@ai-sdk/an thropic";  
impor t*z* from"zod /v4";  

// Define statefulcontext  
const chatContex t=context({  
  type:"chat",  
  schema :z.objec t({  
    userId :z.st ring(),  
  }),  
  create () {  
    return{  
      messages :[],  
      metadata :{},  
    };  
  },  
});  

// Create agentwith persistentstate  
const agent=await createDream s({  
model:anthropic("cla ude-3 -5- sonn et-latest"),  
context:chatContext,  
actions:[  
  // Definecustom actions  
],  
}).start ({userId :"user- 12 3"});  

// Send message - state maintainedacross calls  
await agent.s end({  
context :chatContext ,  
args:{userId :"us er-1 23"},  
input:{  
type:"text",  
data:"RememberthatIpreferPythonfor dataanalysis",  
},  
});  
``` 

### Integration withOtherFrameworks  
```typescr ipt  
// WorkswithLangChain  
importChatOpenAI from"@langchain /openai";  
constagent=awaitcreateDream s( {  
model:newChatOpenA I({modelName:"gpt -4"}),  
// ...  
}); 
``` 

## 🧾 Citation  
No citationprovided