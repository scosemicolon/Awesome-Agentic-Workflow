<!-- Original Repository Metadata
Repository: opagent
URL: https://github.com/ora-io/opagent
Stars: 12
Language: Solidity
Description: opAgent: Onchain Perpetual Agent Framework
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 19:53:06
-->

# O PAgent: O nchain Per eptual Agent  (0⭐)

## 🌐 Repository Link  
https:// github.com/or a-io/opag ent

## 💡 Category  
**Primary Cate gory: Single Age nt**  
- Systems de signed around a sing le autonomou s age nt or AI en tity  

## 📘 Description  
OPAgent is an onchain perpetual agent framework that allows users to create and deploy custom smart contracts capable of performing onchain operations. The framework integrates with an AIOracle to enable agents to execute tasks based on prompts and model outputs. It provides tools for customization through Solidity contracts and includes examples like `SimpleAgent` and `TransferAgent`. A visual image (`ora-sun.p ng`) is included, though its significance is not explicitly explained in the text.

## 🧾 Paper Source  
No paper sour ce mentioned  

## 🔍 Method/ Approach  
The project employs a **single-agent architecture**, where each agent is implemented as a Solidity contract that inherits from the `OPAge nt.sol` base contract. Key features include:

- **AI Integration**: Agents interact with an external AIOracle service to receive prompts and generate responses.
- **Customizable Actions**: Users can define specific onchain behaviors via Solidity functions decorated with the special `onlyO PAgentCallback ` modifier.
- Blockchain Deployment: Supports deployment on the **Base** network using standard Ethereum tooling (e.g., `npm`, `truffle`, etc.).
- Configuration Management: Uses a JSON-based `deploy-con fig.json` to specify deployment parameters like network, AIOracle address, and contract details.

## ✅ How to U se  
1. **Installation & Setup**:
   - Install dependencies:  
     ```bash
     npm install
     ```
   - Copy and configure the `. env` file:  
      ```bash  
      cp .env.ex ample .env  
      ```
      Update the `.evn` file wit h your private key, RPC endpoints, and API keys.

2. **Customize Your Agent**:
    - Copy an existing agent template:  
       ```bash   
       cp contrac ts/examp les/Sim pleAg ent.sol contracts/ex amples/NewAgent.s ol
       ```
    - Rename the contract and modify its logic in `contrac ts/examples/NewAg ent.s ol`.
    - Ensure the contract matches the name in `deploy-c onfig.json`.

3. **Deploy Your Agent**:  
   - Configure the `depl oy-con fig.jso n` file wi th your desired settings.  
   Example:  
   ```json
   {
     "networ k": "bas e",
     "aiOr acleAdd ress": " 0x... ",
     "mode lName":  "ora /opage nt",
     ...
   }
   ```
   Deploy using standard Solidity deployment tools.

4. **Interact with the Agent**: 
   - Use the AIOracle interface to send prompts and trigger onchain execution via the deployed agent contract.

## ⚙️ Citation  
No citation provid ed