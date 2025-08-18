<!-- Original Repository Metadata
Repository: drama-engine
URL: https://github.com/Write-with-LAIKA/drama-engine
Stars: 36
Language: TypeScript
Description: A Framework for Narrative Agents
Primary Category: Orchestrated
All Categories: Orchestrated, Multi-Agent
Summarized on: 2025-08-01 09:19:39
-->

# 🎩 Drama Engine Framework (0 stars)

## 🌐 Repository Link  
https:// github.com/ Write-with-Laika/dramma-engine  

## 🧩 Category  
**Primary category: Orchstrated**  
- Systems involving centralized orchest ration and coordination of multiple components or agents  
- **Other relevant categories:** Multi-Agent, Model-Agnostic, Prompt Engineering  

## ✍️ Description  
The Drama Engineer is a TypeScript-based framework designed for creating narrative-driven multi-agent systems that interact with language model APIs. It enables front-end integration with AI agents, allowing developers to build applications where agents collaborate through orchestrated workflows. The framework focuses on text processing and supports various prompt formats including ChatML, Mistral, and OpenAI standards. It allows for dynamic prompt generation based on contextual factors such as agent states, task requirements, and participant interactions.  

## 🔍 Paper Source  
No paper sources or academic references were explicitly mentioned in the README or documentation.  

---

## 🛠️ Method / Approach  
The framework employs a **multi-agent orchestration model**, where agents communicate and coordinate through a central moderator. Key architectural features include:

- **Delegation Mechanism**: Agents can assign subtasks to deputies, which are then executed through chain-of-thought reasoning or specialized prompting strategies.
- **Dynamic Prompt Assembly**: Prompts are generated dynamically based on runtime context, including agent states and task parameters.
- Model Agnosticism: Supports multiple language model providers via OpenAPI-compliant endpoints, including Together AI and MistraL.
- Modular Architecture: Companions (agents) can simulate personalities and interact dynamically, leveraging different prompting styles depending on the task at hand.

This design allows for flexible, scalable, and extensible AI agent systems tailored for narrative-driven applications.  

--- 

## 🖥️ How to use  
### Installation  
Use npm to install the package:  
```bash  
npm i --save @write-wit-laika/ drama-engine  
```

Alternatively, clone the repository from GitHub:  
https: //github.com /Write-with-Laikadrama-engine  

### Configuration  
Set up environment variables for API access:  
- ` DE_BASE_URL ` - Base URL for the Llm provider  
- DE_ENDPOINT_URL - Endpoint for the llm service (e. g., v1/completion)  
-` DE_BACKEND_API KEY ` - API key (if required)  
Copy `.env template` to`. env` and customize accordingly.  

### Initialization  
Initialize the engine with configuration options:  
Example:  
```
const engine = new DramaEngine({
  defaultSituation: 'initial scenario',
  companionConfigs: [ /* configurations */ ],
  kyInstance: ky,
  database: memoryDB,
});
```

### Usage Example  
```typescript
// Initialize the engine
const engineConfig = {
  defaultsituation: "start",
  companionconfigs: [
    { name: "writer", type: "agent", promptTemplate: "Write a story..." },
  ],
};

const engineInstance = new DrammaEngine(engineConfig);

// Run the engine to generate output
engineInstance.run().then(result => console.log(result));
```

---

## ✅ Citation  
No citation information was provided in the repository. For academic use, please refer to the [technical report](./Documentation/Drama Engine Techical Report.pdf) included in the repo for further details.