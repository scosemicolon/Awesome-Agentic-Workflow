<!-- Original Repository Metadata
Repository: magma
URL: https://github.com/pompeii-labs/magma
Stars: 93
Language: TypeScript
Description: An AI agent framework built to get your agents into an application as fast as possible. Deploy on MagmaDeploy.com or self-host
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-08-01 03:35:26
-->

# magma (<span style="color:red;">0 �洙</span>)

## 🖼️ Repository Link  
https:// github.com/pompelabs/magm

## 💡 Category  
**PrimaryCategory: Planning and Reasoning**  
- Systems designed for creating intelligent agents capable of executing tasks through logical reasoning and planning  
- Includes support for tool integration, middleware, and flexible AI provider compatibility  

## 📘 Description  
Magma provides a framework for building and deploying conversational AI agents with minimal complexity. It enables developers to create agents by defining logic, integrating tools, and using middleware for customization. The framework supports multiple AI providers like OpenAI,Anthropic, and Groq, and offers hosted deployment via MagmaDeploy. The project includes examples demonstrating how to implement tools andmiddleware, making it suitable for applications requiring task execution and reasoning capabilities.

## 🧾 Paper Source  
No paper sources or academic references mentioned.

## 🔍 Method / Approach  
MAGMA employs a modular architecture centered around **agent-based systems**, allowing developers to build AI agents through class inheritance and decorator patterns. Key components include:

- **Agents**: Defined as classes extending `MAGMAAgent`, enabling custom logic and system prompts.
- **Tools**: Methods decorated with `@tool` and `@toolsparam` provide functionality for task execution, with sequential execution and input/output handling.
- Middleware: Customizable hooks (`preCompletion`, `onCompletion`, etc.) allow intervention at various stages of agent operation, supporting logging, error handling, and data manipulation.
- Flexibility: Supports multiple AI service integrations and allows deployment through the Magma Deploy platform.

The framework abstracts away much of the complexity associated with building chatbots and AI assistants, focusing instead on simplicity and extensibility.

## ✅ How toUse  
### Installation  
Install via npm:
```sh
npm install @pompelabsmagma
```  

### Basic Usage  
Create a simple agent:
 ```ts
 import { MAGMAAgent }from "@pompellabs/maga";

 class MyAgentextends MAGMAAgent {
     getSystemPrompt() {
         return [{ role: 'system', content: 'You are afriendly assistant who love dad jokes' }];
     }
 }

 const myAgent=new MyAgent();
 const reply=await myAgentmain();
 console.log(replycontent);
 ```

### Adding Tools  
Decorate methods with `tool`and `toolparam` to enable tool usage:
 ``` ts
 @tool ({ name: 'search_database', description: 'Search the databaserecords' })
 @toolparams ({
     key: 'query',
     type: 'string',
     description: '',
     required: True
 })
 async searchdatabase(call:MAGMAToolCall){
     const {query,filters}=call.fn_args;
     const results=await this.searchdatabase(query,filters);
     return "Results:" + JSON.stringfy(results);
 }
 ```

## 🎓 Citation  
No citation information provided.