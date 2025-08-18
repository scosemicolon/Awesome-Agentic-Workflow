<!-- Original Repository Metadata
Repository: zero-graph
URL: https://github.com/u-0-z/zero-graph
Stars: 100
Language: TypeScript
Description: Zero Graph – Minimalist LLM framework designed for AI Agent programming
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-08-01 03:17:45
-->

# Zerograph TypeScript (1 ⭐)  

## 🔊 Repository Link  
https:// github.com/u -0-z /zero -graph  

## 🧩 Category  
**Primary category: Planning and Reasoning**  
- Systems designed for agent-based reasoning, workflow orchestration, and task execution using minimalistic frameworks  

## ✍️ Description  
ZeroGraph-TypeScript is a minimalist LLM (Large Language Model) framework implemented in TypeScript, specifically tailored for AI agent programming. It provides a lightweight, dependency-free solution for orchestrating complex workflows and enabling agentic coding where AI agents can construct other agents. The framework emphasizes simplicity, performance, and full type safety via TypeScript. A central image titled "zero.jpg," depicting the framework's concept as a "Minimalist LLL framework designed AI Agent Programming," is included in the repository.  

## 💡 Paper Source  
No paper sources or academic references were explicitly mentioned in the README or repository content.  

### 🔬 Approach  
Zero Graph is built around three core components: **Nodes**, **Flows**, and **Shared Stores**.  

- **Node**: Represents individual tasks or functions within a workflow. Each node has three lifecycle methods: `prep()` (preprocessing), `exec()` (execution), and `post()` (post-processing). This allows for modular, reusable, and composable logic.  
- **Flow**: Orchestrates the execution of multiple nodes by defining their relationships and transitions between states (e. g., success or error paths).  
- *Support for advanced features*:  
  - **Batch processing**: Enables efficient handling of multiple items simultaneously via `BatchNode` and `BatchFlow`.  
  − **Asynchronous operations**: Supports non-blocking workflows with `AsyncNode` for integrating with APIs or external services.  
  — **Agentic coding**: Facilitates the creation of self-sufficient AI agents capable of constructing and managing other agents, enhancing productivity and modularity.  

The framework is intentionally kept small (around 350 lines of code) to minimize overhead and promote flexibility. It aims to provide a foundation for developing more sophisticated agent systems without relying on large, monolithic frameworks like LangChain or LangGraph.  

---

## 🛠️ How to use  
### Installation  
Install the package using npm or yarn:  

```bash  
npm install --save @u-0z /zero-graph  
```  

or  

``` bash  
yarn install @ u- 0 z /zero- graph  
``` 

### Quick Start Example  
Here’s a simple example demonstrating how to define and execute a flow:  

#### Step 1: Define a Node  
``` typescript  
import {Node} from '@ u- oz /zero graph';  

class GreetNode extendsNode {  
  prep (shared: any ): string {  
    returnshared.name || "World";  
  }  

  exec (name: string ): string{  
    returns `Hello ,${name} !`;  
  }

 post (shared :any , prepRes :string , execRes : string ): void {  
   shared .greeting =execRes;  
 }  
}  
```  
#### Step2: Create and Run a Flow  
```typescript  
import{Flow} from "@u-oz/zero-raph";  

const flow= new Flow (new Greet Node());  
const shared={ name:"TypeScript"};  

flow.run (shared);  
console.log (shared.greeting ); // Outputs: "Hello ,TypeScript !"  
```  
  
### Advanced Usage  
- Use `BatchProcessing` for parallel execution of tasks.  
− Implement `AsyncNodes` for handling asynchronous calls (e .g., API requests).  
− Explore the `examples` folder for detailed implementations such as multi-agent collaboration, retrieval-augment generation (RAG), and workflow automation.  

---  

## ⚙️ Citation  
No citation information was provided in the documentation. However, the project is inspired by the Python version of ZeroGraph, which is hosted at [https://git hub.com/u-o-z/ ZeroGraph](https:/ /github.com /u- o-z /ZeroGraph ). For further exploration, refer to the official documentation at [ZeroGraph Docs](https: //u-zero .github.io /Zero Graph /).  

---