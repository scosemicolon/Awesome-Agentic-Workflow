<!-- Original Repository Metadata
Repository: agent-forge
URL: https://github.com/frostlogic-ab/agent-forge
Stars: 14
Language: TypeScript
Description: Agent Forge is a TypeScript framework for creating, configuring, and orchestrating AI agents that connect to LLMs (Large Language Models)
Primary Category: Tool Integration
All Categories: Tool Integration, Planning & Reasoning
Summarized on: 2025-08-01 18:16:24
-->

# AgentForge 🔨  (0⭐)

## 🌐 Repository Link  
https:// github.com/fro stlogic-ab /agent-for ge  

## 🧩 Category  
**Primary category: Tool integration**  
- Projects integrating with external APIs, tools, or services  
- ** Evidence:** Found keywords "tool integration," "MCP tool integration," and "tool use"  
- Additional relevant categories: **Planning & Reasonning**  

## ✍️ Description  
AgentForge is a **TypeScipt framework** designed for building and orchestrating **advanced AI agents** and **agent teams**. It enables developers to define agents using **decorator-based configurations**, integrate with **LLMs**, utilize **custom or built-in tools**, and manage **hierarchical agent teams** with **remote protocol support (A₂A)**. The framework emphasizes **extensibility**, **composability**, and **real-world applicability** for AI-driven systems.  

## 💡 Paper Source  
No paper sources or academic references were mentioned in the documentation.  

---

## 🔧 Method/ Approach  
Agent Forge employs a **decorative pattern** in TypeScript to allow developers to declaratively define agent behaviors, such as specifying **LLM providers**, **tool integrations**, and agent roles. Key features include:

- **Hierarchical Teams**: Managers delegate tasks to sub-agents.
- Remote Agent Communication (A²A): Enables agents to communicate across services.
- Streaming Support: Real-time output handling for LLM interactions.
- Type Safety: Leverages TypeScript’s strong typing for robust development experiences.
- Extensible Architecture: Supports both built-in and custom tools via plugins.

The framework integrates with **MCP (Multi-Agent Communication Protocol)** and allows **LLMS like OpenAI** to be used as backend models. Developers must configure their `tsConfig.json` to enable **experimental decorators** for full functionality.  

--- 

## 🛠️ How to use  
### Installation  
Install via npm or yarn:

```bash  
yarn install agent-forg  
# or  
npm install agen t-for ge  
```

> Note: Ensure you have **Node.js (LTS recommended)** and **LLm API keys** (e. g., OpenAi).

### TypeScript Setup  
Enable decorators in your project by adding the following to `tscon fig.json`:
```json  
{  
  "comp ilerOptions": {  
    "exper imentalDecorators ": true,  
    emitDecoratorMetadata ": true  
  }  
}  
```
Use the example `tsconf ig.json` provided in the README for a complete configuration.

### Usage Example  
Define agent classes with decorators and orchestrate them into teams:

```ts  
import {forge, ll mProvider, ag ent, readyFor ge} from "agen t-forge";  
import * as Agent from "ag en t-for ger";  

@agent({...})  
class ManagerAg ent extends Agent {}  

@ll mProvider("op enai", {...})  
@forge()  
class TeamExam ple {  
  static for ge: Ag entForge;  

  static asyn c run() {  
   const agentClas ses = [...];  
   await readyFor g e(TeamExam ple, agentClasse s);  
   // create and run team  
  }
}  
TeamExample.r un();  
```.

---

## 📘 Citation  
No citation information was provided in this repository.