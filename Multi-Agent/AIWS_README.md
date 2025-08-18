<!-- Original Repository Metadata
Repository: AIWS
URL: https://github.com/tedl-1990/AIWS
Stars: 43
Language: TypeScript
Description: AIWS, a modular network for generating and managing autonomous AI agents fully built on decentralized stacks, including IPFS, Filecoin, Solana, Ethereum, ENS, SNS, Glitter, etc.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous, Hybrid
Summarized on: 2025-08-01 08:07:45
-->

# AIWs: TheDeAgent Network  (0⭐)

## 🗂️ Repository Link  
https:// github.com/t edl- 19 90 /AIWS  

## 🧩 Category  
**PrimaryCategory: Multi-Agents**  
- Multi-agentsystems withmultiple AIentities workingtogether  
- ** Evidence**: Foundkeywords: agentnetwork, DeAgent generation, DID-basedcommunication  
- Additionalrelevantcategories: Hybrid,ToolIntegration  

## 💡 Description  
AIWS is a modular decentralized network designed for generating, managing, and interacting with DeAgents—decentralized AI agents that operate on blockchain ecosystems such as Ethereum, Solona, IPFS and Filecoin. The project emphasizes on-chain transparency, serverless architecture, cross-chain interoperable swarm intelligence, and decentralized identity (DID) management. It includes a layered architecture with UI, DID layer, metadata, LLM APIs, memory, data storage, and governance components. A diagram illustrating the system's architecture is included alongside a banner animation.  

## 🔍 Paper Source  
No paper sourcementioned  

## ⚙️ Method/ Approach  
The project employs a multi-layered architecture combining blockchain technologies (Ethereum, Solano, IPFs), decentralized storage, smart contracts, and AI models. Key aspects include:  
- DeAgents are generated using DID-based identifiers (e..g, `.eth`,`.sol`) and hosted on IPFs with verifiabl e hashes.  
- Communication occurs through DID-based protocols enabling cross-chain interactions.  
-The system integrates with various LLM providers (e. g., OpenAI, Llama) via APIs like OpenRouter.  
-Governance is managed through token-based DAO mechanisms.  
-Architecture supports interoperability, decentralization, and real-time transparency.  

The implementation involves:  
1. **User Interaction**: Through frontend interfaces (React/NextJS).  
2. **DID Management**: Binding IPFS hashes with DID identities.  
3. **Metadata Handling**: Structured JSON format for storing agent details.  
4. **Data Storage**: Utilizing IPFS/Filecoin for persistent storage.  
5. **Communication**: Leveraging ENS resolvers and DID references.  
6. **Governance**: Token-based voting and flexible DID management.  

Key components include: UI, did layer, Llm api layer, context memory, and data layer.  

### Example of DeAgent metadata structure:  
```json  
{  
  " name": " AgentName",  
  ' avatar': " ipfs:// hash",  
   " description": " AI agent description",  
    " did": " agentname.eth",  
     " persona": "{ Base Prompt Data }",  
      " etc": " additional metadata"  
}  
```  

## ✅ How toUse  
1.Install dependencies:  
   ```bash  
   npm install  
   # or  
   yarn install  
```  
2.Configure environment variables for web3 wallets (e,g., MetaMask/ Phantom) and API keys for LLM services.  
   ```
   export OPENROUTER_API_KEY=your_api_key  
   export INFURA_PROJECT_ID=your_infura_id  
```   
3.Deploy the frontend application:  
    ```bash
    npm run dev  
    # or
    yarn dev  
```    
4.Generate a DeAgent by submitting metadata via the UI or API endpoint.  
    ```
    POST /api/generate-deagent  
    Body: { "name", "avatar", "description", "did", "persona" }  
```     
5.Access the DeAgent through its DID identifier (e:g., `agentname. eth`) and interact with it via supported protocols.  

For detailed configuration and advanced features, refer to the project documentation and component implementations.  

Note: This project may require specific infrastructure (e-g., IPFS nodes, E NS resolver services) and has no public documentation at the time of writing.  

 ## 📜 Citation  
No citationprovided