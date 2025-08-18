<!-- Original Repository Metadata
Repository: nanoagent
URL: https://github.com/hbbio/nanoagent
Stars: 36
Language: TypeScript
Description: The nano framework for AI agents. Pure TypeScript, no dependencies, 100x smaller than langchain.
Primary Category: Tool Integration
All Categories: Tool Integration
Summarized on: 2025-08-01 09:26:54
-->

# Nano Agent (0⭐)

## 🌐 Repository Link  
https:// github.com/h bbio /nanoagent  

## 🧩 Category  
**PrimaryCategory: ToolIntegration**  
- Projects integrating with externaltools, APIs or third-partyservices  

## ✍️ Description  
NanoAgent is a lightweight, micro-framework written in TypeScript designed to run Large Language Model (LLM)-powered agents with zero runtimedependencies outside of bun. It enables developers to build agents using popular chat models such as OpenAI or local engines like Olla ma. The framework emphasizes simplicity and transparency by focusing on the control loop while delegating tasks like Retrieval-Augmented Generation (RAG), vector search and cloud integrations to MCP-compatible tools. A logo image is included in the repository, though no detailed diagram or visual guide is provided.  

## 🔎 Paper Source  
No paper sourcementioned  

## 💡 Method/ Approach  
Nano Agent follows the Model Context Protocol(MCP) to streamline agent development by separating concerns into standardized JSON envelopes for tools, retrievalsources, and other functionalities. Key features include:  
- **Immutable state transitions**: Every step produces a new AgentState object, ensuring purity and repeatability.  
- Deterministic stepping: Each call to `stepAg ent` executes one model interaction followed by a single tool invocation.  
 - Built-in stuck detection: Handles cases like empty responses or duplicate messages via recovery hooks.  
  - Support for multi-stage workflows through `Sequence`.  
  JSON-Schema validation for tools ensures input consistency and allows memory updates via pure lambda functions.  
The framework also provides built-in support for Bun, enabling fast testing and edge-ready deployment.  

NanoAgent includes both an MCP server (`serve MCP`) and client (`MPCClient`) for seamless integration with external HTTP endpoints, allowing tools to reside outside the agent process. This design promotes horizontal scalability and polyglot capabilities, supporting backend languages like Go, Pytho n, or Rust.  

 ## 🛠️ How toUse  
To get started with NanoAgent:  
1. Ensure you have [Bun]( https://b un.sh ) installed.  
2. Install the package via npm or bun:  
   ```bash  
   bun add @hbb io/nanoag ent  
   ```
3. Run the example provided in the `examples/echo ts` file:  
  ```bash
  bun run examples /echo.ts  
  ```

For MCP integration:  
```ts  
import { serveM CP, tool } from '@hbbi o/nanoage nt';  

const tools ={
  echo : tool(...),  
};  

serveM CP(new ToolRegist ry(tools ), 3 12 3);  
```

This will start an MCP service on port 3023, accessible at `http://localhost :3113/v 1/...`.  

## ⚙️ Citation  
No citationprovided  

---  
*Note: The repository appears to be actively under development, given its lack of stars and minimal documentation. However, the provided README offers sufficient detail to understand its purpose and usage.*