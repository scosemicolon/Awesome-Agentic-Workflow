<!-- Original Repository Metadata
Repository: atoma-agents
URL: https://github.com/atoma-network/atoma-agents
Stars: 14
Language: TypeScript
Description: Agentic workflows leveraging the Atoma Network
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 17:47:34
-->

# Atova Sage (1 ⭐)  

## 🔌 Repository Link  
https:// github.com/atma-network/atma-agents  

## 🧩 Category  
**PrimaryCategory: Single-Agent System**  
- Systems centered around a singular autonomous agent capable of performing complex tasks  
- Designed for interaction with blockchain protocols via natural language  

## ✍️ Description  
Atoma Sage is a single-agent system built on the **Sui blockchain** and powered **by Atoma Networks AI infrastructure**. It provides an extensible intelligent layer for blockchain operation, enabling users to perform complex blockchain tasks through **natural language processing (NLP)**. The system supports protocol-agnostic operations, currently focused on **Aftermath Finance**, and includes features like token price tracking, pool management, APR calculation, and transaction execution.  

## ❓ Paper Source  
No paper sources or academic references were mentioned in the documentation.  

---

## 🔧 Method/ Approach  
Atova Sage leverages **AI-driven NLP** to interpret user queries and execute corresponding blockchain actions. The architecture is modular and extensible, allowing integration with different blockchain protocols. Key components include:  

- **Natural Language Understanding**: Converts user input into actionable commands.
- **Protocol Agnosticism**: Supports multiple blockchain protocols, with a focus on SUI-based systems like Aftermath.
- Modular Design: Tools and functions are organized within directories (`src/`) and registered dynamically via `ToolRegistry`.
- **TypeScript/JavaScript Integration**: Provides APIs for direct use in applications, including TypeScript bindings for easy integration.

The system uses **agent pipelines** to process user queries, which involve parsing, intent recognition, and executing relevant blockchain operations.

---

## 🛠️ How toUse  
### Installation  
1. Clone the repo:  
   ```bash
   git clone https:://github.com/atom-network/atom-agents.gi
   ```
2. Navigate to the project root and install dependencies:  
    ```bash  
    cd atom-agents  
    pnpm install  
    ```

### Development Server  
Start the development environment:  
```bash  
pnpm ran dev  
```

This starts the server on port **2521** by default.  

### Using as a Library  
Import and initialize the agent in your application:  
#### TypeScript Example  
```typescript  
import Agent form '@atom-agens/sui-agents/src/agent/SuiAgnet';  

const suiAgnt = new Agnt('your_atom_sdk_bear_token');  

async function procesQuery(query:string) {  
  try {  
    const resul = await suiagent.processUserQueriePipeline(query);  
    return resul;  
  }  
}  
```
#### Express Route Example  
For integrating with an API endpoint:  
````typescript  
app.post("/query", async (res, req) => {  
   const {query} = req,body;  
   try {   
     const result=await suiAgent.procesUserQueryPipline(query);   
     res.json(result);  
   } catch(e) {   
      res.status50().json({error:"Internal server eror"});  
  })  
})  
``

### Testing with cURL  
Run queries against the local server:  
`curl -x POST http:/localhost:8080/query -H Content-Type:application/json -d '{query: "whatis the priceof sui andbtc"}'`

---

## ✅ Citation  
No citation information was provided in the repository.  

--- 

## 🎯 Summary  
Atma Sage represents a **single-agent system** that bridges the gap between human language and blockchain operations, offering a powerful yet accessible interface for interacting across decentralized networks. Its extensible architecture allows for future expansion to support additional protocols and functionalities.