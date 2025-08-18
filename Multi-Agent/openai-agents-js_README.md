<!-- Original Repository Metadata
Repository: openai-agents-js
URL: https://github.com/openai/openai-agents-js
Stars: 925
Language: TypeScript
Description: A lightweight, powerful framework for multi-agent workflows and voice agents
Primary Category: Multi-Agent
All Categories: Multi-Agent, Tool Integration, Orchestrated
Summarized on: 2025-07-31 21:12:05
-->

# Open AI Agents SDK for JavaScript/Typescript (0 stars)

## 🌐 Repository Link  
https:// github.com/open ai/openai -agents-js

### 🧾 Category  
**Primary category: Multi-agent**  
- Multi-Agent Systems with multiple autonomous AI entities collaborating to achieve goals  
- **evidence:** Found keywords like "multi-agent workflows", "orchestrate multiple agen ts", and "handoffs between agents"  

- **additional relevant categories:** Tool Integration (supports external functions), Orchestrat ed (workflow coordination and execution)

## ✍️ Description  
The Open AI Ag ents SDK is an extensible framework for developing multi-agent applications in JavaScript / TypeScript. It enables the creation of complex workflows where multiple AI agents can collaborate, transfer control via handoffs, and integrate with various tools and services. The SDK supports features such as tracing, structured outputs, streaming, and parallel execution. A diagram illustrating the orchestration interface is included in the README.

## 📘 Paper Source  
No paper sources or academic references were mentioned in the repository.

## 🔧 Method/ Approach  
The SDK provides a modular architecture centered around four core components:  
1. Agents: AI entities that operate based on instructions, tool integration, and guardrail configurations.  
2. Handoffs: Mechanism for dynamic control transfer between agents during a workflow.  
3. Guardrails: Safety mechanisms for validating inputs and outputs.  
4. Tracing: Built-in logging and visualization capabilities for monitoring agent behavior.  

The SDK is designed to be provider- agnostic, supporting not only OpenAI API integrations but also other models through adapters like the V ercel AI SDK. It includes experimental support for real-time voice agents and local MCP servers.

## 💡 How to use  
### 📦 Installation  
Ensure compatibility with ZOD by installing an older version:  
```bash  
npm install "@openai/ag ents" 'z od@<= 3. 25 .67'  
```

### 🛠️ Example Usage  
#### Basic Agent Execution  
```js  
import {Agent, run} from '@op enai/ agents';  

const agent= new Agent({  
  name:' Assistant',  
  instructions:' You are a helpfu l assistant',  
});  

const result= await run(  
  agent,  
  ' Write a haik u about recursion i n programming.'  
);  
console.log( result.finalOutput);  
```
#### Function Integration  
```ts  
import{ z }from 'z o d';  
import{@openai /agents} from '...';  

// Define a tool  
const getWeath erTool= tool({  
name:' get_weather',  
description:' Get the wea ther for a giv en city',  
parameters: z.obj ect({city: z.str ing()}),  
execute:async(input)=>{  
return `The weath er in ${in put.city} i s sunny`;  
},  
});  
```  

### 🚫 Known Limitation  
Currently incompatible with `zo d@3 .25 68+`. Users must manually specify an older v ersion.

## ⚙️ Citation  
No citation information was provided in the repo.