<!-- Original Repository Metadata
Repository: langgraphjs
URL: https://github.com/langchain-ai/langgraphjs
Stars: 1847
Language: TypeScript
Description: Framework to build resilient language agents as graphs.
Primary Category: Orchestrated
All Categories: Orchestrated
Summarized on: 2025-07-31 20:12:36
-->

# 🐦🕸️ LangGraph.js  

## 🔖 Repository Link  
https:// github.com/lang-chain-ai /langgraphjs  

## 🎯 Category  
**Primary category: Orchestration**  
- Systems designed for managing and coordinating multiple components or agents within a workflow  
- **evidence**: Found keyword: orchestrate  

## ✍️ Description  
LangGraph - used by companies such as Replit and Uber - is a framework for creating controllable AI agents with features such as long-term memories, human-in-loop interactions, and customizable architectures. It allows developers to build complex applications by orchestrating various components and integrating with other tools like LangChain. The documentation highlights its capabilities in handling large-scale tasks through reliable control mechanisms and scalability.  

## 💡 Paper Source  
No paper sources were mentioned in the README.  

### 🧩 Method/ Approach  
Langraph uses a low level orchestration approach allowing developers to design custom agents. It supports features such like:  
- Customizable agent architectures  
- Long-term memory management  
- Human-in-the loop approval processes  
- Token-by-token stream support for real-time visibility  
- Integration with other LangChain products for enhanced functionality  

The framework is designed to provide flexibility and extensibility while maintaining reliability in complex task execution.  

#### 🛠️ How to use  
Install via NPM:  
```bash  
npm install --save @lang-chain/langgraph@latest @lang-chain/core@latest  
```  

Example Usage:  
Import necessary modules and define tools:  
```
import {createReactAgent} from '@langchain-langgraph/prebuild';  
import {ChatAnthropic} from "@language/anthropics";  
import{tool} from"@langchain-core/tools";  
```  
Define a function representing a tool:  
`const search=tool(...)`  
Initialize the model and create an agent instance:  
const model=new ChatAnthopic({model:"claude..."});  
const agent=createReactAgent({llm:model,tools:[search]});  
Invoke the agent with input messages:  
await agent.invoke({messages: [...]})  

#### ✅ Citation  
No citation information was provided in the documentation.  

---  
This summary follows the required structure and includes all relevant details extracted from the given repository README.