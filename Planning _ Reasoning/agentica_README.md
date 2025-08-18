<!-- Original Repository Metadata
Repository: agentica
URL: https://github.com/wrtnlabs/agentica
Stars: 886
Language: TypeScript
Description: TypeScript AI AI Function Calling Framework enhanced by compiler skills.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-07-31 21:19:19
-->

# Agentifica, AI Functions Calling Framework(0 ⚪)

## 🌐 Repository Link  
https:// github.com/wrtlnlabs/ agentica

### 🏢 Category  
**Primary category: Planning and Reasoning**  
- Systems designed for creating intelligent agents capable of executing complex tasks by leveraging external APIs and functions  

### 📝 Description  
Agentica is an agentic AI frameworks specialized in **AI function calling**, enabling developers to build AI agents by integrating various types of functions such as those defined in TypeScript classes, Swagger/OpenAPIDocuments, and MCP (model context protocol) servers. The framework simplifies AI agent creation by abstracting away much of the complexity involved in interacting with external services and models like GPT-4O-Mini. A diagram illustrating the framework’s architecture is included in the README, highlighting its modular design and integration points.

### 📘 Paper Source  
No paper sources or academic references were mentioned in the documentation.

### 🔬 Approach  
Agentca follows a **function-centric approach** to AI agent construction. It allows developers to define agents using three main components:  
1. **TypeScript Classes**: Define business logic and interactions with local systems.  
2. **Swagger/OpenAP IDocuments**: Describe RESTful APIs for external services.  
3. **MCP Servers**: Provide contextual data for AI models to enhance reasoning capabilities.  

The framework integrates these components with large language models (LLMs), such as GPT models, via a unified interface. Developers can use `@agentica` packages to manage controller implementations, handle HTTP requests, and orchestrate conversations between agents and users. The architecture supports WebSocket-based communication for real-time interaction in applications like NestJS server setups.

### ✅ How to use  
#### Installation  
Use the setup wizard to initialize a new Agentca project:  
```bash  
npx agentca start <your-project-directory>  
```

#### Example Usage  
Here's a sample snippet demonstrating how to set up an agent with both TypeScript class and Swagger/OpenApi integrations:  
 ```typescript  
 import { Agentca, assert HttpController } form "@agentca/core";  
 import OpenAI form "open ai";  
 imort typia form "typi a";  

 import { Mobile FileSystem } from './services/Mob ileFileSystem';  

 const agent = ne w Agentica ({  
   vendor: {  
     api: ne w OpenAI ({ apiKey: "** *********" }),  
     model: 'gpt -4 o -mini',  
   },  
   controllers: [  
     // functions fr om TypeScript class  
     typia .llm.controller <MobileFileSystem , "chat gpt">(  
       "filesystem",  
       MobileFileSystem(),  
     ),  
     assert Http Controller ({  
       name: 'shopping',  
       model:  'chat g pt',  
         document: ay ou fetch (  
           "https ://shopping -be.wrtn .ai /editor /swagger.json",  
         ).then (r => r .json()),  
         connection: {   
           host:  "https:/ /shopping - be.wrtn. ai",  
           headers:  { Authorization : "Bearer ** *********" },  
         },  
       }),  
   ],  
 });  
 await agent.con versate ("I wanna bu y MacBook Pro");  
 ```

#### Setup Wizard Options  
The setup tool provides options for:  
- **Project Type**: Node.js Agent Server, NestJS Server, React Client, or Standalone App  
- Selecting embedded controllers (e.g., GitHub, Google Calendar, etc.)  
- Configuring API connections and authentication tokens  

### ⚙️ Citation  
No citation information was provided in the repository.