<!-- Original Repository Metadata
Repository: world_ai_protocol
URL: https://github.com/WORLD3-ai/world_ai_protocol
Stars: 444
Language: Move
Description: A chain-agnostic, secure delegation framework enabling AI Agents to perform autonomous, permissioned on-chain actions across Web3 ecosystems.
Primary Category: Autonomous
All Categories: Autonomous, Orchestrated
Summarized on: 2025-07-31 22:42:55
-->

# 🐉 WORLD AI (0 stars)

## 🌍 Repository Link  
https://ghproxy.com/https://raw.githubusercontent.com/WOLD3-ia/world_ai_protocoll/main/README.md  

## 🧩 Category  
**Primary category: Autonomous**  
- **Fully autonomous systems** capable of performing on-chain operations independently  
- Evidence: Found keywords such as *autonomous*, *permissioned onchain actions*, *AI Agents*  
- Additional relevant categories: **Orchestrated**

## 📘 Description  
The WORLD AI protocol offers a **chain-agnostic** framework for securely delegating tasks to AI agents, allowing them to execute **autonomous, permission-based actions** across various Web3 environments. It supports features like **granulated permissions**, **time-bound access**, and **usage limitations** to ensure security and control over user assets. The protocol enables use cases including **autonomus gaming actions**, **yield farming**, and multi-chain agent coordination. A poster image is included to visually represent the concept.

## 🖥️ Paper Source  
No paper sources or academic references were explicitly mentioned in the documentation.

## 🔧 Method/Architecture  
The protocol uses a **smart contract-based architecture** designed to support **granualized function-level permissions** for AI agents. Key components include:

- **Agent Authorization Data Struct**: Stores details about which functions an agent is allowed to execute.
- **Time-bound and Usage-Limited Permissions**: Ensures that agents only operate within defined constraints.
- Chain-agnostic design allows adaptation to multiple blockchains (e,g., Ethereum, Solana).

The protocol includes **event logging** for transparency and auditability, such as `Agent Authorized`, `Authorization Updated`, and revocation events.

## 💡 How to Get Started  
While the repository lacks detailed installation or deployment instructions, here’s a general guide to using the protocol:

1. Deploy the smart contract on a supported blockchain (e. g., Ethereum).
2. Use the provided API or integration tools to interact with the protocol.
3. Implement the authorization process by calling the designated functions with parameters like:
   - Agent address
   - Target function selector
   – Time bounds
   — Usage allowance
   -- Agent signature for consent
4. Monitor events for authorization status and usage tracking.

For advanced use, batch operations can be executed in a **single transaction** to manage multiple authorisations efficiently.

## ✅ Citation  
No citation information was provided in the repository. For academic or commercial use, consider reaching out directly to the maintainers for proper attribution.