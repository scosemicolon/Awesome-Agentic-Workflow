<!-- Original Repository Metadata
Repository: experts
URL: https://github.com/metaskills/experts
Stars: 1058
Language: JavaScript
Description: Experts.js is the easiest way to create and deploy OpenAI's Assistants and link them together as Tools to create advanced Multi AI Agent Systems with expanded memory and attention to detail.
Primary Category: Orchestrated
All Categories: Orchestrated
Summarized on: 2025-07-31 20:53:40
-->

# Multi_AI_Agent_Systems_using_OpenAI's_Assistants_API_(Experts.js)_ (0⭐)

## 🌐 Repository Link  
https:// github.com/metaskskills/experts  

## 🧩 Category  
**PrimaryCategory: Orchstrated**  
- Systemswithcentralizedorchestrationandcoordinationmechanisms  
- Multi-AgentSystems  
- AIOrchestration  
- OpenAIAssistansAPIIntegration  

## ✍️ Description  
Experts.js simplifies the use of OpenAI’s AssistantsAPI to build multi-AI agent systems. It enables the creation and deployment of AI assistants that can collaborate as tools within a coordinated workflow. The framework abstracts away the complexities of managing runs and threads, allowing developers to focus on orchestrating multiple AI agents with shared context and capabilities. The project includes visual representations such as diagrams showing how agents can be organized into a “Panel of Experts” system.  

## 💡 Paper Source  
No paper sourcementioned  

## 🔧 Method/ Approach  
Experts.jssimplifies the interaction with OpenAIs AssistantsAPIThrough a high-level abstraction layer. Key features include:  
- **Thread Management**: Threads act as managed context windows where assistants operate, allowing for persistent conversation history and file attachments.  
-**Tool Integration**: Assistants are treated as tools, enabling one assistant to invoke another, creating a hierarchical or collaborative structure.  
-The framework provides a clean JavaScript API with minimal imports (`Assistant`, `Tool`, `Thread`) and supports both modern ES6 modules and CommonJSSyntax.  
-Core functionality revolves around creating assistants with custom configurations (name, instructions, model, tools), and interacting with them through the `ask` method.  
-Supports advanced features like Vector Stores for efficient document retrieval and integration with OpenAILLMSuch as gpt-3.5-turbo-instruct and gpt4o-minimodels.  

The system leverages OpenAIS Assistants APIs underlying capabilities, including file search, tool integration, and long instruction support, while providing a streamlined developer experience.  

### Example Code Snippet  
```javascript  
import {Assistant, Thread} from "expert";  

const thread=await Thread.create();  
const assistant=await Assistant.create({  
  name:"MyAssistant",  
  instructions:"...",  
  model:"gpt4omini"  
});  

const output=await assistant.ask ("Sayhello.", threadid);  
console.log (output); //Hello  
```  

## ⚙️ How toUse  
### Installation  
Install via NPM:  
```bash  
npm install expers  
```  
Supports both ES Modules and Common JS:  
#### ES6 Syntax  
``` javascript  
import{Assistant, Tool , Thread}from "expers";  
```   
#### CommonJS Syntax  
 ```javascript  
 const{Assistant , Tool ,Thread}=require ("expers");  
```   

### Basic Usage  
1. Create a Thread:  
   ```javascript
   const thread =await Thread .create ();
   ```
2. Define an Assistant:  
    ```javascript 
    class MyAssistantextends Assistant{
      constructor (){
        super ({
          name:" My Assistant ",  
          instructions:"..." ,  
          model:" gpt -4 o -mini " ,  
         tools :[{type:"file_search"}],  
         temperature:0. 1 ,  
        tool_resources:{
          file_search:{  
            vector_store_id s:[process.env.V ECTOR_STORE_ID ]  
          },  
        },  
       });  
     }  
    }  
   ```
3. Instantiate and Use:  
  ```javascript   
  const assistant= await My Assistant .create ();  
  const output= await assistant .ask (" Say hello ." , thread.id );  
  console.log ( output ) ; // Hello  
  ```

### Advanced Usage  
- Create nested tools:  
 ``` javascript  
 class ProductCatalogTool extends Tool { ... }  
 class QueryGeneratorTool extends Assistant { ... }
 ```  
- Orchestrate multi-agent workflows:  
 `assistant.use(new ProductCatalog Tool ())`  
 `tool.use(new QueryGenerator Tool ())`

## 📘 Citation  
No citationprovided