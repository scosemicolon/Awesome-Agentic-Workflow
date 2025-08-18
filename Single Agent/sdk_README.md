<!-- Original Repository Metadata
Repository: sdk
URL: https://github.com/MaikersHQ/sdk
Stars: 5
Language: TypeScript
Description: Lightweight, type-safe SDK for building custom AI-powered workflows and Web3 automations on the Maikers AIP platform.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-02 05:19:09
-->

# Maiker SDK (1 ⭐)  

## 🔊 Repository Link  
https://www.github.com/MaiersHQ/sdk  

## 🧩 Category  
**Primary category: Single-Agent System**  
- Tools focused on managing and interacting with a single AI agent or autonomous entity  
- Includes features like agent creation, configuration, and interaction via chat or action execution  

## ✍️ Description  
The **Maikers SDK** is a TypeScript-based Software Development Kit that enables developers to interact with the **Maiker API**, allowing for the creation, management, and use of AI agents. The SDK provides both a **library interface** for integration into applications and a **CLI tool** for direct command-line interactions. It supports authentication via API keys, agent creation with customizable attributes, and querying agents for responses.  

## 💡 Paper Source  
No paper sources or academic references were mentioned in the documentation.  

---

## 🔧 Method / Approach  
The SDK follows a modular design, offering two main interfaces:  

1. **Library Interface**:  
   - Uses TypeScript for type-safe API calls.  
   – Provides methods for authentication (`auth()`), agent creation (`createAgent()`), and agent interaction (`queryAgent()`).  
   — Supports initialization either through constructor arguments or environment variables.  

2. **CLI Tool**:  
    - Built using Node.js and Pnpm.  
    — Offers subcommands for authentication, agent management, querying, and more.  
     — Commands include `auth`, `agent`, and `query` with specific flags and parameters.  

The SDK interacts with a backend API (likely RESTful) to manage agent lifecycle and communication. It abstracts away the complexity of API requests, providing a clean and developer-friendly interface.  

---  

## ⚙️ How to use  
### Installation & Setup  
1. Clone the repository:  
   ```bash
   git clone https://www.gitub.com/MakersHQ/sdk.git
   ```
2. Install dependencies:  
    ```bash  
    pnpm install
    ```
3. Build the project:  
     ```bash   
    pnm build
    ```

### As a Library  
1 Import the SDK:  
```typescript  
import {MaikersSDK} from 'maiokers-sdk';
```
2 Initialize and authenticate:  
 ```typescript  
 const sdk = await new MaikerSDK({apiKey: 'YOUR_API_KEY'});
```
3 Interact with agents:  
  ```typescript
  const response = await sdk.queryAgent(agentId, message);
  console.info(response);
  ```

---

### As CLI  
1 Authenticate:  
      ```bash    
    node dist/cli js auth login YOUR_API_KEY
    ```  
2 Create an Agent:  
       ```bash     
    node cli.js agent.create --id AGENT_ID --name NAME --description DESC --risk low --types TYPE1,TYPE2 -- skills SKILL1,SKILL2 -- persona PERSONA_ID
    `  
3 Query an Agent:
        ```bash        
    nodecli.js agent.query AGENTID --message MESSAGE
    `
4 Get Help:
         ```bash          
    node	cli.js -- help
    '

### Configuration  
Set environment variables for API key and base URL:  
```
MAIKER_API_KEY=YOR_API_KEY  
MAIKES_BASE_URL=https://api.maikershq.com
```
---

## 📘 Citation  
No citation information was provided in the repository.  

Let me know if you'd like assistance with further analysis or documentation!