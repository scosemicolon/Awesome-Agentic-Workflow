<!-- Original Repository Metadata
Repository: sdk
URL: https://github.com/openserv-labs/sdk
Stars: 100
Language: TypeScript
Description: A powerful TypeScript framework for building non-deterministic AI agents with advanced cognitive capabilities like reasoning, decision-making, and inter-agent collaboration within the OpenServ platform. Built with strong typing, extensible architecture, and a fully autonomous agent runtime.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Autonomous
Summarized on: 2025-08-01 03:15:00
-->

# Maiker SDK (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/Mai ker sHQ/sdk  

## 🧩 Category  
**Primary Cate gory: Single Ag ent**  
- Systems desig ned around a sing le autonomou s agen t or AI en tity  

## ✍️ Description  
The Maikers S DK is a TypeSc ript SDK that enables interac tion with the M aikers API. It provides tools for authenticating with an AP I key, creating and configuring AI agents, and interacting with them via chat and actions. The SDK supports both library-based integration and command-line interface (CLI) usage, making it versatile for different application scenarios.  

## 💡 Paper Source  
No paper sour ce men tioned  

## ⚙️ Method / Approach  
The SDK follows a modular design, allowing developers to interact with the API through either a programmatic interface or a CLI. Key components include:  
- **Authentication**: Supports API key-based authentication, which can be configured at initialization or via environment variables.  
- AI Agent Management: Enables creation, configuration, and querying of AI agents with parameters such as name, description, risk level, job types, skills, and persona ID.  
The architecture is built with TypeScript, leveraging modern JavaScript features while maintaining compatibility with existing projects.  

The CLI component uses Node.js and pnpm for dependency management and builds, providing a straightforward way to interact without writing code.  

This SDK abstracts the complexity of API interactions, offering a clean and intuitive interface for developers and end-users alike.  

---

## 🛠️ How to U se  
### Installation  
To use the SDK as a library:  
```bash  
npm install maikers-sdk  
```  
Or with pnpm:  
 ```bash  
 pnpm add maikers -sdk  
 ```

### Setup  
For CLI usage:  
1. Clone the repo:  
   ```bash
   git clone https:// github .com/Maiker sHQ/sd k
   ```
2. Install dependencies:  
    ```bash 
    pnpm i
    ```
3. Build the cli:  
     ```bash   
     pnpm build
     ```

---

### Usage as Library  
Initialize and authenticate:  
```
import {MaikersSDK} from 'mai kers-sdk';
const sdk  = new Mai kersSDK({apiKey: 'y our-api-key'});
await sdk .auth();
```

Check authentication status:  
 ```
 if (sdk.isAuthenticat ed()) {
   console.log("Authentic ated!");
 }
 ```

Use the SDK to interact:  
 `await sdk.queryAgent(agentId, message);`  

---

### CLI Commands  
Authenticate:  
`node dist/cl i.js auth logi n your-api-k ey`  

Check status:   
`node dis t/cli.js au th statu s`  

Create agent:  
 `
 node dist/cli.j s agent crea te --id agen tid --na me "Ag ent Nam e" --des cription "Agent Descr iptio n" --ri sk-le vel low --j ob-typ es job-type 1, job-type2  --skil ls skill1,s kill2 --per sona-id per sona id
 `

Query agent:   
 `node dist/c li.js age nt qu ery <ag ent-id>  --messa ge "Hello , how can y ou help m e today?"`  

Get help:  
`
 node dist/c l i.js --hel p
 `  

---

##

## 📘 Citation  
No citation provid ed